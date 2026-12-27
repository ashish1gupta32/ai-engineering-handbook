# AI Engineering Handbook

An in-depth, production-grade technical reference covering modern AI and LLM systems — from data ingestion, embeddings, and retrieval architectures to cloud vector databases, evaluation, agents, and deployment patterns — alongside targeted senior interview preparation.

This repository is organized into standalone modules designed for deep understanding rather than high-level overviews: math formulas, system architectures, schemas, tuning parameters, failure modes, and real-world trade-offs.

---

## Modules

| Module | Topic | Status |
| :--- | :--- | :--- |
| [`modules/rag/`](modules/rag/) | **RAG, Retrieval, Ingestion & Google Cloud Vertex AI Vector Search** — end-to-end architecture, parsing, chunking strategies, dense/sparse/multi-vector embeddings, quantization, ANN indexing (IVF, HNSW, ScaNN, DiskANN), query transforms, hybrid fusion (RRF), reranking, security, evaluation metrics, advanced RAG (Agentic, CRAG, Self-RAG, GraphRAG, Multimodal), and Vertex AI Vector Search internals. | Available |
| [`modules/dsa-interview-prep/`](modules/dsa-interview-prep/) | **SDE-2 / SDE-3 100-Question Interview Prep Plan** — 2025–2026 trend analysis across top tech companies, profile gap audit, 49 Medium / 51 Hard curated master list (with follow-ups & company signals), 6-week ramp-up plan, and C++ → Java interview gotchas. | Available |

### Planned Modules
- **Agents & Tool Use** — planning loops, memory architectures, MCP, multi-agent orchestration, sandboxing
- **LLM Inference & Serving** — KV cache, PagedAttention, speculative decoding, quantization, batching
- **Evaluation & Observability** — golden datasets, LLM-as-a-judge, tracing, regression testing, guardrails
- **Fine-Tuning & Post-Training** — LoRA/QLoRA, DPO, RLHF/GRPO, dataset curation, distillation

---

## Repository Structure

```text
ai-engineering-handbook/
├── README.md
└── modules/
    ├── rag/
    │   └── README.md
    └── dsa-interview-prep/
        └── README.md
```
