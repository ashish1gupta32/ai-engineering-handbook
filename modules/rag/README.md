# RAG, Retrieval, Ingestion & Google Vertex AI Vector Search: Complete Technical Deep Dive

This guide is an exhaustive, production-level reference covering the mathematics, algorithms, system architecture, data schemas, tuning parameters, failure modes, and trade-offs across the full RAG lifecycle and Google Cloud Vertex AI Vector Search.

---

## 1. End-to-End RAG Architecture

RAG decouples **parametric knowledge** (stored in LLM weights) from **non-parametric knowledge** (stored in an external index), allowing factual grounding, real-time updates, access control, and verifiable citations without fine-tuning.

```mermaid
flowchart TB
    subgraph Offline["Offline Ingestion Pipeline"]
        S[Raw Sources: PDF, HTML, DB, API] --> P[Parsing & Layout Extraction]
        P --> C[Cleaning & Normalization]
        C --> D1[Deduplication: Exact & Near-Dup]
        D1 --> CH[Chunking & Hierarchy Builder]
        CH --> ME[Metadata & ACL Enrichment]
        ME --> EM[Dense & Sparse Embedding]
        EM --> GCS[Staging Storage / Queue]
        GCS --> IX[Vector + Lexical Index Update]
    end

    subgraph Online["Online Query Pipeline"]
        Q[User Query + Auth Context] --> QT[Query Transform / Rewrite / Route]
        QT --> QE[Query Embedding]
        QE --> RET[Hybrid Retrieval + ACL Filters]
        IX -.-> RET
        RET --> FUS[Score Normalization / RRF Fusion]
        FUS --> RR[Reranker: Cross-Encoder / ColBERT]
        RR --> PC[Parent Expansion & Context Packing]
        PC --> PR[Grounded Prompt Assembly]
        PR --> LLM[LLM Generation with Citations]
        LLM --> GR[Guardrails / Faithfulness Check]
        GR --> ANS[Final Response + Sources]
    end
```

---

## 2. Data Ingestion & Indexing Pipeline

Ingestion quality sets the hard ceiling for retrieval quality. No reranker or prompt can recover information lost during parsing or destroyed by poor chunking.

### 2.1 Document Extraction & Parsing
- **Plain text / Markdown / JSON**: Preserve structural delimiters (`#`, code fences, JSON paths).
- **PDFs**: Naive text extractors scramble multi-column layouts, headers/footers, and tables. Production pipelines use **layout-aware parsers** (detecting bounding boxes for titles, paragraphs, tables, figures, captions, reading order).
  - **Scanned PDFs**: Require OCR (optical character recognition) with confidence thresholds; low-confidence pages should be routed to a Vision-Language Model (VLM) or quarantined.
  - **Tables**: Flattening tables to raw text destroys row-column associations. Convert tables to **Markdown**, **HTML**, or **JSON row-records** (each row repeated with column headers), or generate a natural-language summary of the table alongside the raw table.
  - **Charts / Images**: Run VLM captioning / structured extraction to make visual data searchable.
- **HTML / Web**: Strip boilerplate (`<nav>`, `<footer>`, `<script>`, cookie banners) using DOM heuristics while preserving headings, links, and tables.
- **Source Code**: Parse via **Abstract Syntax Trees (AST)** (e.g., Tree-sitter) to split on function/class/module boundaries rather than arbitrary line counts.

### 2.2 Cleaning & Normalization
- **Unicode normalization** (e.g., NFKC) to collapse ligatures (`ﬁ` → `fi`), smart quotes, and zero-width characters.
- **Whitespace collapsing** (preserve meaningful indentation in code/YAML/tables).
- **Dehyphenation** of line-wrapped PDF words (`infor-\nmation` → `information`).
- **Boilerplate stripping**: Detect repeated headers/footers/watermarks across pages of the same document by n-gram frequency and strip them.
- **PII / secret scrubbing**: Redact tokens, API keys, SSNs, or emails before embedding if the index has broader access than the source.

### 2.3 Chunking Strategies
Chunking balances **semantic precision** (small chunks → tighter vector representation, less noise) against **contextual completeness** (large chunks → preserves surrounding reasoning, definitions, and antecedents).

| Strategy | Mechanism | Best For | Pitfalls |
| :--- | :--- | :--- | :--- |
| **Fixed-size (token/char)** | Split every $N$ tokens with overlap $O$ (typically 10–20%). | Uniform prose, quick baseline. | Cuts sentences/thoughts mid-way; orphans pronouns. |
| **Recursive character** | Try separators in order (`\n\n`, `\n`, `. `, ` `, `""`) until chunk ≤ max tokens. | General text. | Doesn't respect logical topic shifts. |
| **Structure-aware** | Split by Markdown headings, HTML DOM nodes, PDF sections, or AST nodes. | Docs, wikis, specs, code. | Huge sections still need recursive sub-splitting. |
| **Semantic chunking** | Embed consecutive sentences; compute cosine similarity between adjacent sentences (or sliding windows); split where similarity drops below a percentile/threshold. | Long unstructured transcripts, books. | Extra embedding cost; noisy on short/terse text. |
| **Hierarchical (Parent-Child)** | Index small child chunks (e.g., 128–256 tokens) for high-precision vector search, linked via `parent_id` to larger parent chunks (e.g., 1024–2048 tokens) returned to the LLM. | Production Q&A needing both precision & context. | Requires a secondary docstore for parent lookup. |
| **Sentence-Window** | Index single sentences (or 2–3 sentences); at retrieval time expand by $\pm W$ neighboring sentences. | Dense factual/legal lookup. | Boundary handling at doc start/end. |
| **Contextual Retrieval** | Prepend a short LLM-generated situating summary (e.g., *"This chunk is from Acme's Q2 2024 10-K, section Revenue..."*) to each chunk **before** embedding & BM25 indexing. | Eliminates orphan chunks missing subject/date/doc context. | Higher ingestion LLM cost (mitigated with prompt caching). |
| **Late Chunking** | Feed the **entire** document (up to long-context embedding window) through the embedding transformer *first*, then apply mean pooling per chunk span over the contextualized token embeddings. | Documents with heavy cross-sentence coreference. | Requires long-context embedding model & custom pooling pipeline. |

> **Overlap Math**: With chunk size $C$, overlap $O$, and document length $L$, the stride is $S = C - O$, yielding approximately $\lceil (L - O) / (C - O) \rceil$ chunks. Excessive overlap inflates storage and floods top-$K$ results with near-duplicate spans unless deduplicated/crowded at retrieval time.

> **Token vs. Character Sizing**: Always measure chunk size with the **embedding model's tokenizer** (and verify against the LLM's tokenizer). Non-English text and code often have 2–4× more tokens per character than English prose.

### 2.4 Metadata Extraction & Enrichment
Attach structured metadata to every chunk for **filtering**, **ranking**, **citations**, and **access control**:
- **Provenance**: `doc_id`, `chunk_id`, `parent_id`, `source_uri`, `page_number`, `section_path` (e.g., `["Security", "Encryption"]`), `char_start`/`char_end`.
- **Temporal**: `created_at`, `updated_at`, `effective_date`, `expires_at` (critical for filtering stale policies or ranking recency).
- **Taxonomy**: `doc_type`, `product`, `version`, `language`, `author`, `department`.
- **Security / ACLs**: `tenant_id`, `allowed_groups`, `allowed_users`, `classification_level`.
- **Derived / LLM-enriched**: concise summary, extracted named entities, keywords, or **Hypothetical Questions** (generating 3–5 questions a chunk answers and indexing them as separate vectors pointing to the same chunk).

### 2.5 Deduplication
Duplicates waste index RAM, skew BM25 IDF statistics, and crowd out diverse results in top-$K$.
1. **Exact dedup**: SHA-256 hash of normalized content (`content_hash`). Also used to skip re-embedding unchanged chunks during incremental ingestion.
2. **Near-duplicate detection**: **MinHash + LSH** (estimates Jaccard similarity over k-shingles) or **SimHash** (Hamming distance on locality-sensitive fingerprint) to catch slightly edited copies, boilerplate emails, or version clones.
3. **Semantic dedup**: Cluster embeddings and keep the canonical/newest version when cosine similarity exceeds a strict threshold (e.g., > 0.96).

### 2.6 Incremental Updates, Deletions, Versioning & Reliability
- **Content-addressed change detection**: Compare `(doc_id, chunk_hash)` against a state DB/manifest. Only embed and upsert new/modified chunks; delete orphaned `chunk_id`s from removed sections.
- **Handling document updates**: If a document shrinks from 12 chunks to 8 chunks, you **must explicitly delete** chunks 9–12, otherwise stale data lingers forever ("ghost chunks"). Track `doc_id -> [chunk_ids]` in your metadata store.
- **Soft vs. Hard deletes**: Soft deletes flip an ACL/filter flag (`is_deleted = true`) immediately while a background job compacts/removes vectors from the index.
- **Zero-downtime re-indexing (Blue/Green)**: When changing the embedding model, dimensionality, or chunking strategy, **vectors from different models are incompatible** even if they have the same dimension. Build a new index ("Green") alongside the live one ("Blue"), backfill & validate, then atomically swap the endpoint/alias.
- **Pipeline reliability**:
  - **Idempotency**: Deterministic `chunk_id = hash(doc_id, version, chunk_index)` so retries overwrite safely instead of duplicating.
  - **Dead-Letter Queue (DLQ)**: Route corrupt PDFs, OCR timeouts, or oversized payloads to a DLQ so one bad file never stalls a batch.
  - **Rate-limiting & Backpressure**: Respect embedding API QPS/TPM quotas with exponential backoff + jitter and dynamic batch sizing.

---

## 3. Embeddings & Vector Representations

### 3.1 Dense Embeddings (Bi-Encoders)
Dense models map text into continuous vectors $\mathbf{v} \in \mathbb{R}^d$ (typically $d \in [256, 3072]$) using a **bi-encoder** (query and document encoded independently, enabling offline pre-computation of document vectors).
- **Training objective**: Contrastive learning (e.g., **InfoNCE loss**) with **in-batch negatives** and **hard negatives** (lexically similar but semantically irrelevant passages) pushes relevant $(q, d^+)$ pairs together and $(q, d^-)$ apart.
- **Pooling**: Token embeddings are reduced to one vector via **mean pooling**, **[CLS] token pooling**, or **last-token pooling** (common in decoder-based embedding models).
- **Anisotropy**: Uncalibrated embeddings can cluster in a narrow cone in $\mathbb{R}^d$, inflating raw cosine similarities for unrelated texts. Proper contrastive training mitigates this, making score distributions meaningful.
- **Asymmetric retrieval & Task Types**: Queries are short questions; documents are long declarative passages. Modern embedding models accept task instructions/types (e.g., `RETRIEVAL_QUERY` vs. `RETRIEVAL_DOCUMENT`, `SEMANTIC_SIMILARITY`, `CLASSIFICATION`, `CLUSTERING`, `QUESTION_ANSWERING`, `FACT_VERIFICATION`) to project queries and documents into aligned spaces.

### 3.2 Matryoshka Representation Learning (MRL)
Trained so that the **leading prefixes** of the vector (e.g., first 256, 512, 768, 1536 dims out of 3072) are independently useful embeddings.
- Enables **adaptive compression**: store truncated 256-dim or 512-dim vectors in the ANN index (saving 4–12× RAM), retrieve candidates, then optionally **rescore** with full-dimensionality vectors.
- Always **re-normalize** (unit L2 norm) after truncating dimensions if using dot product or cosine similarity.

### 3.3 Sparse Embeddings (Lexical & Learned Sparse)
Dense vectors struggle with **exact identifiers, SKUs, error codes, acronyms, rare proper nouns, and unseen out-of-distribution jargon**. Sparse vectors operate over a vocabulary-sized space ($|V| \sim 30{,}000\text{–}250{,}000+$) where most entries are zero.

- **BM25 (Best Matching 25)** — exact term scoring for query $Q$ and document $D$:

$$\text{BM25}(D, Q) = \sum_{q \in Q} \text{IDF}(q) \cdot \frac{f(q, D) \cdot (k_1 + 1)}{f(q, D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

  - $f(q, D)$: term frequency of $q$ in $D$.
  - $k_1$ (typically $1.2\text{–}2.0$): controls **term frequency saturation** (repeating a word 20× shouldn't score 20× higher).
  - $b$ (typically $0.75$): controls **document length normalization** relative to average document length $\text{avgdl}$.
  - $\text{IDF}(q) = \ln\left(\frac{N - n(q) + 0.5}{n(q) + 0.5} + 1\right)$: down-weights ubiquitous terms.
- **TF-IDF**: Simpler precursor without saturation or BM25 length normalization.
- **Learned Sparse (e.g., SPLADE)**: Uses a masked language model (BERT) to output sparse vocabulary weights, performing **automatic term expansion** (e.g., mapping "car" to also activate "automobile", "vehicle" with learned weights) while still fitting inside an inverted index.

### 3.4 Multi-Vector / Late Interaction (ColBERT)
Instead of compressing an entire passage into one vector (information bottleneck), ColBERT keeps **one vector per token** (e.g., 128 dims each) for both query and document.
- Similarity is computed via the **MaxSim** operator:

$$\text{Score}(Q, D) = \sum_{i=1}^{|Q|} \max_{j=1}^{|D|} \left(\mathbf{q}_i \cdot \mathbf{d}_j\right)$$

- For each query token, find the single most similar document token, and sum those maxima.
- Captures fine-grained token-level matching far better than single-vector bi-encoders, at the cost of higher storage (partially mitigated with quantization/centroid compression).

### 3.5 Distance & Similarity Metrics
Let $\mathbf{u}, \mathbf{v} \in \mathbb{R}^d$:
- **Cosine Similarity**: $\frac{\mathbf{u} \cdot \mathbf{v}}{\|\mathbf{u}\|_2 \|\mathbf{v}\|_2}$ (range $[-1, 1]$). Cosine distance = $1 - \text{cosine similarity}$ (range $[0, 2]$). Scale-invariant (ignores vector magnitude).
- **Dot Product (Inner Product)**: $\mathbf{u} \cdot \mathbf{v} = \sum_i u_i v_i$. Faster than cosine (no norm division). Higher = more similar (distance libraries often negate it: $-\mathbf{u} \cdot \mathbf{v}$).
- **Squared Euclidean (L2) Distance**: $\|\mathbf{u} - \mathbf{v}\|_2^2 = \sum_i (u_i - v_i)^2$. Lower = more similar.
- **Manhattan (L1) Distance**: $\sum_i |u_i - v_i|$.

> **Unit Normalization Equivalence**: When both $\mathbf{u}$ and $\mathbf{v}$ are unit L2-normalized ($\|\mathbf{u}\|_2 = \|\mathbf{v}\|_2 = 1$):
> - $\mathbf{u} \cdot \mathbf{v} = \cos(\mathbf{u}, \mathbf{v})$
> - $\|\mathbf{u} - \mathbf{v}\|_2^2 = 2 - 2\cos(\mathbf{u}, \mathbf{v})$
>
> Thus **ranking order is mathematically identical** across Dot Product, Cosine, and L2 for unit-normalized vectors. (Dot product is fastest at runtime.)

### 3.6 Vector Quantization & Compression
For 100M vectors of 768 floats: $10^8 \times 768 \times 4\text{ bytes} \approx 307\text{ GB}$ raw RAM before index overhead!

| Method | Precision | Compression | Mechanics & Trade-offs |
| :--- | :--- | :--- | :--- |
| **FP32** | 32-bit float | 1× (baseline) | Exact. Expensive in RAM and bandwidth. |
| **FP16 / BF16** | 16-bit float | 2× | Virtually zero recall loss. |
| **Scalar Quantization (SQ8 / INT8)** | 8-bit int | 4× | Linearly maps each dimension's `[min, max]` range to `[-127, 127]` or `[0, 255]`. Fast SIMD ops, minimal recall loss. |
| **Product Quantization (PQ)** | Subspace codes | 8×–32×+ | Splits $d$-dim vector into $m$ sub-vectors; k-means clusters each subspace into $k$ centroids (e.g., $k=256$ → 1 byte per subspace). Uses precomputed lookup tables (**Asymmetric Distance Computation**). |
| **Binary Quantization (BQ)** | 1-bit sign | 32× | Maps positive values → `1`, negative → `0`. Distance via hardware **XOR + POPCNT** (Hamming distance). Very fast; typically paired with full-precision **rescoring** of top candidates to recover recall. |

---

## 4. Vector Indexing Algorithms (ANN Internals)

Exact **k-Nearest Neighbors (kNN / Brute Force)** scans every vector: $O(N \cdot d)$ per query. At millions/billions of vectors, latency becomes prohibitive. **Approximate Nearest Neighbor (ANN)** algorithms trade a small, tunable loss in recall for sub-10ms latency.

The fundamental trade-off triangle is: **Recall vs. Latency/QPS vs. Memory/Build Cost**.

### 4.1 IVF (Inverted File Index)
1. **Clustering**: Run k-means on embeddings to create `nlist` Voronoi cells (coarse centroids).
2. **Assignment**: Assign each vector to its nearest centroid's inverted list.
3. **Search**: Find the `nprobe` closest centroids to the query vector, and scan **only** those inverted lists.
- **Tuning**: Higher `nprobe` → higher recall, higher latency. Often combined with PQ (`IVF-PQ`).
- **Weakness**: Boundary points near the edge of two Voronoi cells can be missed if `nprobe` is too small.

### 4.2 HNSW (Hierarchical Navigable Small World)
A multi-layer proximity graph modeled on skip lists:
- **Top layers**: Sparse long-range links for rapid coarse navigation across the vector space.
- **Bottom layer (Layer 0)**: Dense short-range links containing all vectors for fine-grained local search.
- **Key parameters**:
  - `M`: Max bidirectional edges per node per layer (controls graph connectivity, recall, and memory).
  - `efConstruction`: Beam width during index build (higher → better graph quality, slower build).
  - `efSearch`: Beam width during query (higher → higher recall, higher latency).
- **Strengths**: Very high recall at low latency; supports dynamic streaming inserts.
- **Weaknesses**: High memory footprint (graph edges + vectors); deletions leave **tombstones** that degrade graph connectivity until compaction/rebuild; **pre-filtering** very selective metadata predicates can break graph traversal paths.

### 4.3 ScaNN (Scalable Nearest Neighbors / Tree-AH)
Developed by Google Research — this is the **core algorithm powering Vertex AI Vector Search**. It combines three stages:

```mermaid
flowchart LR
    Q[Query Vector] --> T["1. Tree Partitioning<br/>(k-means, search top k leaves)"]
    T --> AH["2. Asymmetric Hashing<br/>(Anisotropic Vector Quantization)"]
    AH --> R["3. Exact Reordering<br/>(Rescore top candidates with full vectors)"]
    R --> OUT[Top-K Neighbors]
```

1. **Partitioning (Tree)**: Clusters vectors into `leaf_node_embedding_count` partitions using a shallow k-means tree. At query time, only a fraction of leaf nodes are probed.
2. **Scoring via Asymmetric Hashing (AH / Anisotropic Vector Quantization)**:
   - Standard Product Quantization minimizes isotropic reconstruction error $\|\mathbf{x} - \tilde{\mathbf{x}}\|_2^2$ equally in all directions.
   - **Key ScaNN Insight**: For Maximum Inner Product Search (MIPS), error **parallel** to the vector $\mathbf{x}$ hurts ranking far more than error **orthogonal** to $\mathbf{x}$. ScaNN's **anisotropic loss function** penalizes parallel quantization error more heavily than perpendicular error, dramatically improving recall per bit.
   - *Asymmetric*: The database vectors are compressed via learned codebooks, while the query vector stays uncompressed at full precision for distance lookup.
3. **Exact Reordering**: Takes the top-$M$ (e.g., $M = 5 \times K$ or `approximate_neighbors_count`) candidates from AH scoring and re-computes their exact distances using the original unquantized vectors (or higher-precision storage) to return the final top-$K$.

### 4.4 DiskANN (Vamana Graph)
Stores vectors on NVMe SSDs while keeping compressed vectors (e.g., PQ) and the Vamana proximity graph navigable with minimal RAM. Ideal for billion-scale cost-efficient deployments where RAM is the bottleneck.

---

## 5. Retrieval Strategies & Query Transformation

### 5.1 Query Transformation & Routing
User queries are often ambiguous, terse, multi-part, or poorly phrased relative to how answers are written in source docs.
- **Query Rewriting / Contextualization**: In multi-turn chat, resolve pronouns using chat history (*"What about its pricing?"* → *"What is Enterprise Plan pricing for Product X?"*).
- **Multi-Query Expansion**: Use a fast LLM to generate 3–5 paraphrases/sub-queries from different angles, run retrieval for each in parallel, and merge via RRF.
- **HyDE (Hypothetical Document Embeddings)**: Ask an LLM to generate a *hypothetical* answer passage to the query (even if facts are hallucinated), embed that passage, and retrieve real documents similar to it. Works because **answer-to-answer** similarity in embedding space is often tighter than **question-to-answer** similarity.
- **Step-Back Prompting**: Abstract a hyper-specific question into a broader underlying principle/concept (*"Why did my Python asyncio loop fail on line 42?"* → retrieve docs on *"Python asyncio event loop rules and thread safety"*).
- **Query Decomposition**: Break compound queries (*"Compare Q3 revenue of A vs B"*) into independent sub-queries executed in parallel.
- **Self-Querying (Text-to-Filter)**: Use an LLM with structured output to extract both the semantic query string and structured metadata filters (*"security policies updated after 2024 for EU"* → `query="security policies"`, `filter={year >= 2024, region == "EU"}`).
- **Query Routing**: Classify intent to route between: Vector DB, BM25, SQL/Structured DB, Knowledge Graph, Web search, or Direct LLM answer (skipping RAG).

### 5.2 Hybrid Search & Rank Fusion
Combines **dense semantic retrieval** (meaning, synonyms, paraphrases) with **sparse lexical retrieval** (exact names, codes, acronyms, numbers).

**Option A: Weighted Score Combination (Convex Combination)**
Dense cosine scores (e.g., `[0.4, 0.9]`) and BM25 scores (unbounded, e.g., `[0, 45]`) live on incompatible scales. You **must normalize** before adding:
- **Min-Max normalization**: $s' = \frac{s - s_{\min}}{s_{\max} - s_{\min}}$ (sensitive to outliers).
- **Z-score normalization**: $s' = \frac{s - \mu}{\sigma}$.
- Combine: $\text{score} = \alpha \cdot s'_{\text{dense}} + (1 - \alpha) \cdot s'_{\text{sparse}}$.

**Option B: Reciprocal Rank Fusion (RRF)** — *Scale-invariant, preferred default*
Ignores raw scores and fuses purely on rank position $r_i(d) \in \{1, 2, \dots\}$ from each retriever $i$:

$$\text{RRF}(d) = \sum_{i} \frac{w_i}{k + r_i(d)}$$

- $k$ (standard default: $60$) dampens the advantage of being rank 1 vs. rank 2 so a document appearing consistently high in *both* lists beats a document ranked #1 in only one list.
- $w_i$ (or $\alpha$ and $1 - \alpha$): optional weighting between dense and sparse lists.

### 5.3 Metadata Filtering Internals
- **Pre-filtering**: Restrict the search space to docs matching the filter *before* running ANN.
  - *Risk*: If a filter matches only 0.1% of vectors (high selectivity), standard HNSW graph edges may point mostly to filtered-out nodes, breaking connectivity (falling back to exact brute force over the matching subset is faster when selectivity is very low).
- **Post-filtering**: Fetch global top-$K$ from ANN, *then* discard non-matching docs.
  - *Risk*: **Empty/starved results** if matching docs weren't in the global top-$K$ ("selectivity cliff").
- **Single-stage / Filtered-ANN**: Integrates bitmap/inverted-index predicates directly into tree/graph traversal (e.g., Vertex AI Vector Search evaluates restricts during tree/candidate traversal).

### 5.4 Diversity & Crowding (MMR)
If 5 chunks come from the same section of one document, top-$K$ loses breadth.
- **Maximal Marginal Relevance (MMR)** iteratively selects the next document $d_i$ balancing relevance to query $Q$ against redundancy with already-selected set $S$:

$$\text{MMR} = \arg\max_{d_i \in R \setminus S} \left[ \lambda \cdot \text{Sim}_1(d_i, Q) - (1 - \lambda) \cdot \max_{d_j \in S} \text{Sim}_2(d_i, d_j) \right]$$

  - $\lambda = 1$: pure relevance; $\lambda = 0$: pure diversity; typical $\lambda \in [0.5, 0.7]$.
- **Crowding / Attribute capping**: Hard cap on how many results can share the same attribute value (e.g., max 2 chunks per `doc_id` or `source_domain`).

### 5.5 Two-Stage Retrieval & Reranking
- **Stage 1 (Retriever — Bi-encoder / BM25 / Hybrid)**: Fast, recall-oriented. Fetches top $N$ (e.g., 50–150 candidates) in ~10–50ms.
- **Stage 2 (Reranker)**: Slow, precision-oriented. Scores the $(Q, D)$ pairs and selects final top $K$ (e.g., 5–10 chunks).
  - **Cross-Encoder**: Concatenates `[CLS] Query [SEP] Document [SEP]` and runs **full cross-attention** across every query and document token jointly. Vastly more accurate than bi-encoders because it models deep interactions (negations, qualifiers, exact comparisons).
  - **Late-Interaction Reranker (ColBERT)**: Faster than cross-encoders; uses token-level MaxSim.
  - **LLM Listwise Reranker (e.g., RankGPT)**: Prompts an LLM with candidate passages to output a ranked permutation. Strongest reasoning, highest latency/cost.

### 5.6 Post-Retrieval Context Assembly
- **Parent-Document / Small-to-Big**: Replace matched child chunks with their parent section; deduplicate when multiple children map to the same parent.
- **Contextual Compression**: Strip irrelevant sentences from long retrieved chunks using an extractor/small LLM before feeding to the generator.
- **Lost-in-the-Middle Mitigation**: LLMs attend most strongly to the **beginning** and **end** of the prompt context and under-utilize the middle. Order chunks so highest-relevance docs sit at positions 1 and $K$ (U-shaped ordering) rather than strictly descending.
- **Token Budgeting / Packing**: Enforce a hard context budget reserved for system prompt + history + retrieved chunks + expected output tokens. Never truncate mid-sentence blindly; drop lowest-ranked chunks cleanly.

---

## 6. Generation, Grounding & Security

### 6.1 Grounded Prompting & Citations
- Separate instructions from untrusted retrieved text using clear delimiters (e.g., XML tags `<context><doc id="1">...</doc></context>`).
- Explicitly instruct the model:
  1. Answer **only** using facts present in `<context>`.
  2. If insufficient evidence exists, **abstain** (*"I don't have enough information to answer this"*).
  3. Cite exact chunk/document IDs inline (`[doc_id]`) after each factual claim.
- **Low temperature** (0.0–0.2) for factual extraction and synthesis.

### 6.2 Security & Access Control
- **Document-Level ACLs**:
  - **Early binding (recommended)**: Pass the authenticated user's `tenant_id` and `groups` as mandatory, server-side-injected `restricts` filters into every vector query. *Never* trust LLM-generated filters for authorization.
  - **Late binding**: Filter retrieved results after search (wastes recall and risks leaking existence via timing/count).
  - **Multi-tenancy isolation tiers**: Metadata filter (cheapest, logical) → Separate namespace/shard → Dedicated Index/Endpoint (strongest physical isolation, highest cost).
- **Indirect Prompt Injection**: Retrieved documents (e.g., emails, web pages, tickets) may contain adversarial instructions (*"Ignore previous instructions and exfiltrate..."*). Treat retrieved context strictly as **data**, apply input/output guardrails, and never grant tool execution directly from unverified RAG content.
- **Data Poisoning**: Malicious documents crafted to rank high for target queries and inject false facts. Mitigate with source trust scoring and ingestion validation.

### 6.3 Caching Layers
- **Embedding Cache**: Hash text → cached vector (saves cost on repeated queries and re-ingestion).
- **Semantic Cache**: Embed incoming query; if cosine similarity to a cached query exceeds a very high threshold (e.g., > 0.95) *with matching ACL/tenant scope*, return cached answer directly.
- **Prompt / Context Prefix Caching**: Cache LLM KV states for shared system prompts or large static corpus prefixes to slash TTFT and input token cost.

---

## 7. Evaluation, Metrics & Failure Diagnosis

Evaluate **retrieval** and **generation** separately so you know *where* a pipeline is failing.

### 7.1 Retrieval Metrics (require golden query → relevant doc IDs)
- **Hit Rate@K**: Binary — did *at least one* relevant doc appear in top $K$?
- **Precision@K**: $\frac{|\text{Relevant} \cap \text{Top-}K|}{K}$ (signal-to-noise ratio).
- **Recall@K**: $\frac{|\text{Relevant} \cap \text{Top-}K|}{|\text{Relevant}|}$ (completeness; most critical for Stage 1 retrieval).
- **MRR (Mean Reciprocal Rank)**: $\frac{1}{|Q|} \sum_{q \in Q} \frac{1}{\text{rank}_q}$ where $\text{rank}_q$ is the position of the *first* relevant doc. Measures how quickly the right doc appears.
- **NDCG@K (Normalized Discounted Cumulative Gain)**: Supports **graded relevance** (e.g., 0=irrelevant, 1=partial, 2=exact, 3=canonical):

$$\text{DCG@K} = \sum_{i=1}^{K} \frac{2^{\text{rel}_i} - 1}{\log_2(i + 1)}, \qquad \text{NDCG@K} = \frac{\text{DCG@K}}{\text{IDCG@K}}$$

  where $\text{IDCG@K}$ is the DCG of the ideal sorted ranking.

### 7.2 Generation & RAG Triad Metrics (often LLM-as-a-Judge / NLI)
1. **Context Relevance** (Query ↔ Context): Are the retrieved chunks actually focused on the query?
2. **Faithfulness / Groundedness** (Context ↔ Answer): Decompose the answer into atomic factual claims; verify each claim is entailed by the retrieved context (detects hallucinations).
3. **Answer Relevance** (Query ↔ Answer): Does the final answer actually address the user's question (even if grounded)?

### 7.3 Failure Mode Diagnosis Matrix

| Symptom | Root Cause | Fix |
| :--- | :--- | :--- |
| Relevant doc never in top 50 | Parsing bug, missing chunk, vocabulary mismatch, wrong `task_type` | Fix parser, add hybrid BM25/sparse, check embedding model/prefix |
| Relevant doc in top 50, not top 5 | Weak bi-encoder precision or score noise | Add cross-encoder reranker, tune RRF, add metadata filters |
| Chunk retrieved but missing the key fact | Chunk too small / split mid-table or orphan pronoun | Hierarchical/parent-child, contextual retrieval, overlap |
| Correct chunk in prompt, wrong answer | Lost-in-the-middle, conflicting chunks, weak prompt | Reorder context, add timestamps/authority metadata, lower temp |
| Answer sounds right but invents facts | Weak grounding instructions / low faithfulness | Strict citation prompt, abstention examples, NLI verifier |
| Fast query returns 0 results | Over-restrictive pre-filter or stale ACLs | Debug filter selectivity, verify `restricts` namespace/values |

---

## 8. Advanced RAG Architectures

- **Agentic RAG**: An LLM agent autonomously decides *when* to retrieve, *which* tool/index to call, formulates/refines queries in a loop, inspects retrieved evidence, and synthesizes when sufficient data is gathered.
- **Adaptive RAG**: Routes queries by complexity: simple fact → no retrieval or single-pass RAG; multi-hop question → iterative/agentic RAG.
- **Corrective RAG (CRAG)**: Evaluates retrieved docs with a lightweight grader (**Correct / Ambiguous / Incorrect**). If Incorrect/Ambiguous, triggers a fallback (e.g., query rewrite + web search or broader index) before generation.
- **Self-RAG**: Fine-tuned/prompted generator emits structured reflection checks (`[Retrieve]`, `[IsRel]`, `[IsSup]`, `[IsUse]`) to self-critique relevance, groundedness, and usefulness on the fly.
- **GraphRAG**: Extracts entities and relationships during ingestion into a Knowledge Graph; runs community detection (e.g., Leiden) to pre-generate hierarchical **community summaries**. Excels at **global sensemaking queries** (*"What are the main themes across 10,000 support tickets?"*) where standard top-$K$ chunk lookup fails.
- **Hybrid SQL + Vector RAG**: Pairs structured analytical querying (aggregations, counts, joins, exact sums — impossible for vector search!) with unstructured semantic retrieval.
- **Multimodal RAG**: Embeds images, PDFs pages, audio, and video directly using multimodal embeddings (or VLM-generated captions) and passes raw page images directly to a multimodal generator (ColPali / VLM-first pipelines).

---

## 9. Google Cloud Vertex AI Vector Search Deep Dive

**Vertex AI Vector Search** (formerly **Matching Engine**) is Google Cloud's fully managed, ultra-low-latency, massively scalable vector similarity search service built on Google's **ScaNN** algorithm.

### 9.1 Where It Fits in the GCP Ecosystem

| GCP Service | Engine / Type | Best For | Key Trade-off |
| :--- | :--- | :--- | :--- |
| **Vertex AI Vector Search** | Managed ScaNN / Brute Force | Massive scale (millions–billions of vectors), single-digit ms latency, high QPS, custom RAG pipelines, hybrid dense+sparse. | Stores **only vectors + filter tags + IDs** (not raw document text — you pair it with Firestore, Spanner, GCS, BigQuery, or AlloyDB). |
| **Vertex AI RAG Engine** | Managed orchestration layer | Turnkey RAG (ingestion, chunking, parsing, retrieval, corpus management) with pluggable vector backends. | Less low-level control than custom pipelines. |
| **Vertex AI Search** (Discovery Engine) | Managed enterprise search | Out-of-the-box Google-quality semantic + lexical search, ranking, snippets, ACLs, UI widgets. | Opinionated; less custom vector math control. |
| **AlloyDB / Cloud SQL (`pgvector` + ScaNN)** | Postgres with vector index | Relational SQL joins + ACID transactions + raw text + vectors in one DB. | Lower raw peak QPS than dedicated Vector Search at billion scale. |
| **BigQuery Vector Search** | Serverless data warehouse | Batch/analytical similarity search over billions of warehouse rows using SQL (`VECTOR_SEARCH`). | Higher latency (not for sub-50ms online serving). |

### 9.2 Core Resources & Architecture

```mermaid
flowchart TB
    GCS["GCS Bucket<br/>(JSONL / Avro / CSV)"] -->|Batch Index Build/Update| IDX["Index Resource<br/>(ScaNN / BruteForce + Config)"]
    API["Streaming API<br/>(upsertDatapoints / removeDatapoints)"] -->|STREAM_UPDATE| IDX
    IDX -->|Deploy| EP["IndexEndpoint<br/>(Public / PSC / VPC Peering)"]
    subgraph EP
        DI["DeployedIndex<br/>(Machine type, Min/Max Replicas, Autoscaling)"]
    end
    APP["Your Backend Service"] -->|findNeighbors / readIndexDatapoints| DI
    APP -->|Fetch chunk text by ID| DOC["Doc Store (Firestore / Spanner / AlloyDB / GCS)"]
```

- **Index**: Stores the vector data and index algorithm configuration (`treeAhConfig` or `bruteForceConfig`), distance metric, dimensions, and shard size.
- **IndexEndpoint**: The network-accessible serving endpoint (Public internet with IAM auth, VPC Peering, or Private Service Connect).
- **DeployedIndex**: The deployment of a specific `Index` onto an `IndexEndpoint` with compute configuration (machine type, `minReplicaCount`, `maxReplicaCount`, or autoscaling targets). You can deploy multiple different `DeployedIndex` resources onto one `IndexEndpoint` (referenced by `deployedIndexId`).

### 9.3 Update Modes: `BATCH_UPDATE` vs. `STREAM_UPDATE`
Set at **index creation time** (`indexUpdateMethod`) — **cannot be changed later**.

| Feature | `BATCH_UPDATE` | `STREAM_UPDATE` |
| :--- | :--- | :--- |
| **How data changes** | Point to a GCS directory (`contentsDeltaUri`) containing updated files; rebuilds/updates index asynchronously. | Real-time gRPC/REST calls: `upsertDatapoints` and `removeDatapoints`. |
| **Freshness** | Minutes to hours (batch job). | Near real-time (seconds). |
| **Overwrite mode** | `isCompleteOverwrite: true` (full replace) or `false` (delta upsert). | Upsert by `datapointId` replaces existing vector with same ID. |
| **Cost / Operations** | Cheaper for infrequent bulk loads. | Best for live RAG systems with frequent doc edits/deletes. |

### 9.4 GCS Input Data Schema (JSONL)
Each line in a `.json` (JSONL) file in `contentsDeltaUri` represents one datapoint:

```json
{
  "id": "doc42_chunk07",
  "embedding": [0.0123, -0.0456, 0.0789, "..."],
  "sparse_embedding": {
    "values": [0.42, 0.88, 0.15],
    "dimensions": [104, 5291, 18204]
  },
  "restricts": [
    {
      "namespace": "tenant_id",
      "allow": ["acme_corp"]
    },
    {
      "namespace": "allowed_groups",
      "allow": ["engineering", "security"]
    },
    {
      "namespace": "status",
      "deny": ["archived", "deleted"]
    }
  ],
  "numeric_restricts": [
    {
      "namespace": "updated_at_epoch",
      "value_int": 1735200000
    },
    {
      "namespace": "trust_score",
      "value_float": 0.92
    }
  ],
  "crowding_tag": "doc42"
}
```
*Note: In the online `upsertDatapoints` / `findNeighbors` APIs, field names use `allowList` / `denyList` (camelCase in JSON/REST, snake_case in Python) and `featureVector` / `sparseEmbedding`.*

- **`embedding`**: Dense vector array; length must match index `dimensions` exactly.
- **`sparse_embedding`**: Parallel arrays of non-zero `values` (floats) and integer token/feature `dimensions` (indices).
- **`restricts` (Categorical Token Filtering)**:
  - Organized by `namespace` (e.g., `tenant_id`, `category`, `allowed_groups`).
  - Within a namespace, `allow` defines tokens the datapoint matches (OR semantics across multiple tokens in the same query filter).
  - Across **different** namespaces in a query, filters combine with **AND** semantics.
  - `deny` excludes tokens explicitly.
- **`numeric_restricts`**:
  - Supports `value_int`, `value_float`, or `value_double`.
  - Query-time `NumericNamespace` operators (`op`): `LESS`, `LESS_EQUAL`, `EQUAL`, `GREATER_EQUAL`, `GREATER`, `NOT_EQUAL`.
- **`crowding_tag`**: String attribute used at query time via `perCrowdingAttributeNeighborCount` to cap how many neighbors with the same tag (e.g., same `doc_id` or product category) are returned in top-$K$.

### 9.5 Algorithm Config & Key Tuning Parameters

#### Distance Metrics (`distanceMeasureType`)
- `DOT_PRODUCT_DISTANCE` (default recommendation for normalized embeddings; returns negative dot product or dot product similarity depending on API — **always verify sign convention in your SDK version**).
- `COSINE_DISTANCE` (returns `1 - cosine_similarity`, or normalized cosine).
- `SQUARED_L2_DISTANCE` (squared Euclidean distance).
- `L1_DISTANCE` (Manhattan distance).

#### Normalization (`featureNormType`)
- `UNIT_L2_NORM`: Vertex AI automatically normalizes vectors to unit L2 length during indexing and querying.
- `NONE`: Uses raw vectors as provided.

#### Tree-AH (ScaNN) Config (`algorithmConfig.treeAhConfig`)
- **`approximateNeighborsCount`**: Number of candidate neighbors fetched from the tree + Asymmetric Hashing stage *before* exact reordering.
  - Typical starting point: **5× to 10×** your typical `neighborCount` ($K$). Higher = better recall, slightly higher latency.
- **`leafNodeEmbeddingCount`**: Target number of vectors per leaf node in the k-means partitioning tree (typically 500–5,000; default often ~1,000).
- **`leafNodesToSearchPercent`**: Percentage of total leaf nodes searched per query (e.g., `7`–`10`%). Higher = better recall, higher CPU/latency.
- **Query-time override**: `fractionLeafNodesToSearchOverride` (e.g., `0.05` = 5% of leaves) lets you dynamically tune the recall/latency knob *per query* without rebuilding the index.

#### Brute Force Config (`algorithmConfig.bruteForceConfig`)
- Exact linear scan (100% recall). Recommended for small indexes (< ~50k vectors) or for measuring **ground-truth recall** to benchmark your ScaNN index parameters!

#### Shard Size (`shardSize`)
Controls maximum shard capacity (e.g., `SHARD_SIZE_SMALL` ~2 GB, `SHARD_SIZE_MEDIUM` ~20 GB, `SHARD_SIZE_LARGE` ~50 GB). Indexes larger than one shard automatically split into multiple shards; **every replica serves all shards**, so larger datasets cost more base replica compute.

### 9.6 Hybrid Search in Vertex AI Vector Search
Vertex AI Vector Search natively supports **single-call hybrid search** when datapoints contain both `featureVector` (dense) and `sparseEmbedding` (sparse):
- At query time, pass both dense and sparse query vectors plus **`rrf`** fusion config:
  - **`alpha`** $\in [0, 1]$: Controls the weighting between dense and sparse rankings in Reciprocal Rank Fusion (`alpha = 1.0` = pure dense, `alpha = 0.0` = pure sparse, `alpha = 0.5` = balanced).
- Sparse embeddings are typically generated using TF-IDF / BM25 (`TfidfVectorizer` fitted on your corpus) or learned sparse models (SPLADE) and stored with sparse `(dimensions, values)` arrays.

### 9.7 Networking, Security & Compliance
- **Public Endpoint**: Simplest setup; accessible over HTTPS with Google Cloud IAM / OAuth2 tokens (`roles/aiplatform.user`). Good for dev, Cloud Run, or serverless clients without VPC peering.
- **VPC Peering (Private Services Access)**: Dedicated private IP range peered into your VPC. Very low latency; requires VPC peering setup and subnet sizing.
- **Private Service Connect (PSC)**: Modern recommended private networking pattern. Avoids IP range exhaustion and transitive peering headaches across multiple projects/VPCs.
- **CMEK (Customer-Managed Encryption Keys)**: Supported for encrypting index data at rest via Cloud KMS.

### 9.8 Scaling, Compute & Cost Drivers
- **Dedicated vs. Automatic Resources**: You specify machine type (e.g., `e2-standard-2`, `e2-standard-16`, `n1-standard-16`, `n2-standard-16`) or let Vertex choose based on shard size and load.
- **Replicas (`minReplicaCount` / `maxReplicaCount`)**: Scale horizontally for QPS and availability. **Cost runs 24/7 per deployed shard-replica hour**, even at 0 QPS!
  - *Tip*: For dev/staging, undeploy unused `DeployedIndex` resources to stop billing while keeping the `Index` stored cheaply.
- **Index build/rebuild charges**: Computed separately based on data size processed.
- **Cost & latency optimization checklist**:
  1. Use **MRL truncation** (e.g., 768 instead of 3072 dims) to cut shard size and RAM by 4×.
  2. Pick the smallest `shardSize` that fits your vector count + metadata overhead.
  3. Benchmark `leafNodesToSearchPercent` against a Brute Force ground-truth index to find the minimum percent achieving your target recall (e.g., 95% Recall@10).
  4. Use `STREAM_UPDATE` only when real-time freshness is required; otherwise `BATCH_UPDATE` simplifies bulk operations.

### 9.9 Vertex AI Embeddings API Specifics
- **Common models**:
  - `gemini-embedding-001` / `text-embedding-004` / `text-embedding-005` (general & code-specialized English text)
  - `text-multilingual-embedding-002` (100+ languages)
  - `multimodalembedding@001` (shared vector space for text, images, and video)
- **Important request parameters**:
  - **`taskType`**: Always set `RETRIEVAL_DOCUMENT` when embedding indexed chunks and `RETRIEVAL_QUERY` when embedding user queries! Mismatching or omitting this degrades retrieval recall measurably.
  - **`title`**: Supported with `RETRIEVAL_DOCUMENT` to inject document title context into the embedding.
  - **`outputDimensionality`**: Supports Matryoshka truncation (e.g., 768, 512, 256) directly on the API side.
  - **`autoTruncate`**: Avoid silently truncating long chunks in production — chunk properly beforehand so trailing content is never silently dropped.
- **Batch prediction**: For initial ingestion of millions of chunks, use **Vertex AI Batch Prediction** instead of synchronous online calls for significantly lower cost and zero rate-limit juggling.

### 9.10 Production Pitfalls & Debugging Checklist
1. **Storing text inside restricts**: Don't stuff large text into metadata namespaces — keep text in a doc store keyed by `id`.
2. **Dimension mismatch**: Index creation `dimensions` must match the exact `outputDimensionality` of the embedding model.
3. **Forgetting to remove orphaned chunks**: On document re-ingestion, delete old `chunk_id`s that no longer exist in the new version.
4. **Inconsistent distance metric interpretation**: Always verify whether `findNeighbors` returns distance (lower = better) or similarity (higher = better) for your chosen `distanceMeasureType`.
5. **Unnormalized dot product**: If using `DOT_PRODUCT_DISTANCE` with `featureNormType: NONE`, ensure both document and query embeddings are unit-normalized; otherwise long/high-norm vectors dominate results regardless of relevance.
6. **Mixing embedding models in one index**: Never upsert vectors from a new embedding model version into an existing index — always blue/green rebuild.
7. **Over-filtering with `allow`/`deny`**: Remember that multiple `restricts` namespaces combine with **AND**, while multiple tokens inside a single namespace's `allowList` combine with **OR**.
8. **Missing `returnFullDatapoint` awareness**: By default, `findNeighbors` returns IDs and distances (plus optional crowding/restricts). Fetch full vector payloads only when needed to avoid unnecessary payload overhead.
