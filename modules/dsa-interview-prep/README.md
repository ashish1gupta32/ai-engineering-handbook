# SDE-2 / SDE-3 100-Question Interview Prep Plan

> **Important Transparency Note on Solved Problems**
> LeetCode keeps the full checklist of your **903** solved problems private to your logged-in account. From your public profile, I extracted and cross-checked all **53 publicly visible solved problems** (15 `Recent AC` + 39 unique published `Solutions`, minus overlap).
> - Out of the 100 questions below, **99 are not among those 53 publicly visible solved problems**, and **1 (`146. LRU Cache`) is an intentional `🔁 Revisit`** because your published solution used Java's `LinkedHashMap` (interviewers explicitly require building it from scratch with a Doubly Linked List + HashMap).
> - If you encounter a problem below that is among your hidden ~850 solved problems, use the included **Bonus Swap** or solve the **SDE-3 Follow-Up** column cold in Java under a 25-minute timer.

---

## 1. Profile Analysis

### Overall Snapshot
| Metric | Value | Takeaway |
| :--- | :--- | :--- |
| **Total Solved** | **903 / 4,156** (Rank `#51,777`) | Senior-tier volume — you do **not** need beginner drills. |
| **Difficulty Split** | **49 Easy / 496 Medium / 358 Hard** | Exceptional Hard exposure (`39.6%` of solved are Hard!). |
| **Recent Activity (past year)** | `140` submissions, `25` active days | Coming back after a lull → focus on **speed, edge cases, and interview muscle memory**. |
| **Languages** | C++ (`768`), Java (`175`), Python (`5`), SQL (`5`) | **Language shift detected:** Your most recent AC submissions & solutions are predominantly **Java**. Prep notes below target Java. |

### Topic Gap Audit (Solved Count vs. SDE-2/3 Interview Weight)

| Tier | Topic (Your Count) | Assessment & Strategy |
| :--- | :--- | :--- |
| **Over-Indexed Strength** | DP (`259`), Array (`551`), String (`185`), Hash Table (`173`), Math (`144`) | Already elite. Include **only** the 7 highest-ROI DP patterns actually asked in loops (no filler DP). |
| **Solid Core** | DFS (`134`), BFS (`107`), Graph (`102`), Greedy (`109`), Binary Search (`99`), Backtracking (`61`) | Focus on **multi-stage hybrids** (Multi-source BFS + BS, Dijkstra bottleneck, 0-1 BFS, state-space BFS). |
| **High-ROI Gaps** | **Trie (`17`)**, **Topological Sort (`23`)**, **Linked List (`35`)**, **Monotonic Stack (`37`)**, **Union-Find (`45`)**, **Tree (`94`)** | Heavily weighted across 2025–2026 Google, Amazon, Meta, Uber, Stripe, and DoorDash loops. **Prioritized in this list.** |
| **Unranked Blind Spot** | **Stateful Design / LLD-in-Coding**, **Intervals / Sweep Line / Diff Array**, **String Parsing / Calculators** | **#1 differentiator for SDE-2/3** (5+ YOE) — interviewers reject candidates who write clever tricks but fumble custom O(1) data structures or clean extensible parsing. |

### Publicly Visible Solved Problems Excluded (53 Total)
`Move Zeroes`, `Minimum Time Difference`, `K-diff Pairs in an Array`, `Intersection of Two Arrays II`, `Summary Ranges`, `H-Index II`, `Longest String Chain`, `Exclusive Time of Functions`, `Profitable Schemes`, `Bulls and Cows`, `Minimum Deletions to Make Array Divisible`, `Lexicographical Numbers`, `Palindrome Partitioning`, `Minimum Number of Vertices to Reach All Nodes`, `Find Kth Bit in Nth Binary String`, `Minimum Number of Arrows to Burst Balloons`, `Path Existence Queries in a Graph II`, `Maximum Total Subarray Value II`, `Equal Sum Grid Partition II`, `Rotting Oranges`, `Find K Pairs with Smallest Sums`, `Number of 1 Bits`, `Game of Life`, `Predict the Winner`, `Sort Colors`, `Minimum Replacements to Sort the Array`, `Find Number of Coins to Place in Tree Nodes`, `Construct Binary Tree from Preorder and Inorder Traversal`, `Shortest Distance After Road Addition Queries II`, `Remove Methods From Project`, `Cat and Mouse`, `Car Fleet`, `Find Edges in Shortest Paths`, `Keys and Rooms`, `Top K Frequent Words`, `Maximum XOR With an Element From Array`, `Number of People Aware of a Secret`, `Maximum Strong Pair XOR II`, `Count the Number of Infection Sequences`, `Maximum Trailing Zeros in a Cornered Path`, `Gas Station`, `Additive Number`, `Kth Largest Sum in a Binary Tree`, `Minimum Time to Collect All Apples in a Tree`, `Build a Matrix With Conditions`, `Redundant Connection`, `Maximum Score of a Good Subarray`, `Asteroid Collision`, `Maximize Score After N Operations`, `Longest Valid Parentheses`, `Design Bitset`, `Kth Ancestor of a Tree Node` *(plus `LRU Cache`, intentionally kept as `🔁 Revisit` below)*.

---

## 2. 2025–2026 SDE-2 / SDE-3 Interview Trend Analysis

Synthesized from 2025–2026 candidate debriefs (LeetCode Discuss, company-tagged frequency repositories, and hiring loop reports):

1. **Google (L4/L5)** — Heavy focus on **state-space graphs**, **DP → Binary Search optimization arcs** (e.g., `410. Split Array Largest Sum` where an $O(N^2K)$ DP answer is pushed to $O(N \log S)$ BS+Greedy), **custom stream/rate-limiter constraints**, and **follow-up modifications mid-interview** (memory caps, dynamic updates, float precision).
2. **Amazon (L5/SDE-2 & L6/SDE-3)** — OAs & Bar Raisers heavily feature **Multi-source BFS + Binary Search on Answer** (e.g., `2812. Find the Safest Path in a Grid` variants), **Intervals/Difference Arrays** (`1094. Car Pooling` pushed from `TreeMap` $O(N \log N)$ to $O(N)$), **O(1) Data Structure Design** (`460. LFU Cache`), **N-ary LCA**, and **LLD/State Pattern** embedded directly in loops.
3. **Meta (E5/E6)** — Still demands **high speed + bug-free first pass** (2 Medium/Hard in 45 min): strings/parsing (`1249`, `71`, `227`/`772`), prefix sum (`560`, `523`), tree views/LCA (`236`, `987`, `124`), intervals (`986`, `253`), and Quickselect (`215`). Newer hybrid tracks also test **code reading/verification**.
4. **Microsoft** — Modified binary search, linked-list pointer discipline (`25`, `138`), matrix/grid simulation, trees/BST validation, and classic hard DS (`295`, `23`, `4`).
5. **Uber & DoorDash** — Domain-mirrored algorithms: **Graph modeling** (`815. Bus Routes`, `332. Reconstruct Itinerary`, `787`), **Scheduling & Intervals** (`759. Employee Free Time`, `2402. Meeting Rooms III`, `621`), **Topo Sort** (`210`, `2050`), and **LLD/machine coding**.
6. **Stripe, Atlassian & Databricks** — Multi-part practical engineering, **parsers/evaluators** (`224`, `772`, `65`), **O(1) & temporal DS** (`432`, `981`, `362`, `588`), **dependency resolution** (`210`, `399`), clean modular code, and **concurrency / crash-safety follow-ups** (especially Databricks).

> **Key 2025–2026 Shift for 5 YOE:** Companies are rotating exact LC clones and embedding **multi-pattern follow-ups** (*"Now what if the stream is infinite?"*, *"Make it thread-safe"*, *"Optimize from TreeMap to O(N)"*, *"Debug/extend existing code"*). Every problem below includes the **exact follow-up** to practice after solving.

---

## 3. The 100-Question Master List (49 Medium / 51 Hard / 0 Easy)

*`[Premium]` marks LeetCode Premium questions with a free equivalent noted inline.*

### Module 1: Stateful Data Structures & LLD-Adjacent Design (14)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `146. LRU Cache` 🔁 **Revisit** | Med | Custom Doubly Linked List + HashMap (**no `LinkedHashMap`!**); follow-up: TTL expiry & `ReentrantReadWriteLock` thread safety. | Amazon, Meta, Google, MSFT |
| 2 | `460. LFU Cache` | Hard | HashMap of key→node + HashMap of freq→DLL + `minFreq`. Strict O(1) for `get`/`put`. | Amazon L5 2026, Google |
| 3 | `432. All O'one Data Structure` | Hard | DLL of frequency buckets (`TreeSet`/`HashSet`) for O(1) `inc`/`dec`/`getMaxKey`/`getMinKey`. | Stripe, Databricks, Google |
| 4 | `588. Design In-Memory File System` `[Premium]` | Hard | Trie-like directory tree; follow-up: symlinks, permissions, concurrent writes. *(Free swap: `1166` concept / implement locally)* | Atlassian, Amazon, Databricks |
| 5 | `981. Time Based Key-Value Store` | Med | HashMap → sorted `(timestamp, val)` list + upper-bound binary search; follow-up: out-of-order inserts (`TreeMap`). | Databricks, Google, Stripe, Uber |
| 6 | `1146. Snapshot Array` | Med | Per-index version history list + binary search (avoid copying full array!). | Google, Meta, Amazon |
| 7 | `2034. Stock Price Fluctuation` | Med | HashMap + `TreeMap` freq map (or lazy-deletion min/max heaps — compare both!). | Google, Meta, Bloomberg |
| 8 | `355. Design Twitter` | Med | K-way merge via `PriorityQueue` over user followees' linked-list feeds. | Amazon, Uber, DoorDash |
| 9 | `1244. Design A Leaderboard` `[Premium]` | Med | HashMap + `TreeMap<score, count>` for `top(K)` & `reset`. *(Free practice: implement locally)* | Atlassian, Amazon, Bloomberg |
| 10 | `1472. Design Browser History` | Med | Two stacks vs dynamic array with logical `end` pointer (O(1) all ops!). | DoorDash, Meta, Amazon |
| 11 | `341. Flatten Nested List Iterator` | Med | Lazy iterator with explicit Stack (don't eagerly flatten into a list — interviewers reject eager!). | Meta, DoorDash, Google, Stripe |
| 12 | `895. Maximum Frequency Stack` | Hard | Map of `freq → Stack<val>` + `maxFreq` (cleanest O(1) interview design!). | Amazon, Google, Meta |
| 13 | `715. Range Module` | Hard | `TreeMap<start, end>` merging/splitting disjoint intervals (`floorEntry` / `subMap`). | Google, Stripe, Uber |
| 14 | `362. Design Hit Counter` `[Premium]` | Med | Fixed circular buffer of size 300; follow-up: high QPS concurrency & sharded buckets. *(Free swap: `933` w/ window follow-up)* | Google, Databricks, Uber |

### Module 2: Intervals, Sweep Line & Difference Array (9)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 15 | `1094. Car Pooling` | Med | Start with `TreeMap`, then optimize to **O(N) Difference Array**; follow-up: unbounded coordinates / distributed DB. | Amazon L5 Feb 2026 |
| 16 | `253. Meeting Rooms II` `[Premium]` | Med | Sweep line vs Min-Heap of end times. *(Free swap: `2406. Divide Intervals Into Minimum Number of Groups`)* | Atlassian, Amazon, Meta, Uber |
| 17 | `2402. Meeting Rooms III` | Hard | Two Min-Heaps (`available` rooms + `busy` rooms by `(endTime, id)`) + `long` overflow check! | Google, Meta, Amazon (surging!) |
| 18 | `759. Employee Free Time` `[Premium]` | Hard | K-way heap merge vs flatten-and-sort merge intervals. *(Free swap: `1229` concept / practice locally)* | DoorDash, Uber, Airbnb |
| 19 | `986. Interval List Intersections` | Med | Two pointers advancing whichever interval ends earlier. | Meta, DoorDash, Uber |
| 20 | `1851. Minimum Interval to Include Each Query` | Hard | Offline sorting of intervals + queries + Min-Heap keyed by interval length. | Google, Amazon, Uber |
| 21 | `218. The Skyline Problem` | Hard | Sweep-line event sorting with strict tie-breaking (`start` before `end`, taller first) + multiset/`TreeMap`. | Google, Meta, MSFT |
| 22 | `732. My Calendar III` | Hard | Online sweep line via `TreeMap` prefix sums; follow-up: Segment Tree with lazy propagation. | Google, Stripe |
| 23 | `2536. Increment Submatrices by One` | Med | **2D Difference Array** + 2D prefix sum reconstruction in $O(Q + N^2)$. | Amazon, Google OAs |

### Module 3: Binary Search on Answer & 2D/Modified Search (8)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 24 | `410. Split Array Largest Sum` | Hard | Solve conceptually as DP, then crush with **BS on Answer + Greedy** $O(N \log S)$. | Google classic arc |
| 25 | `1011. Capacity To Ship Packages Within D Days` | Med | Tight search bounds `[max(w), sum(w)]` & invariant proof. | Amazon, Google |
| 26 | `1482. Minimum Number of Days to Make m Bouquets` | Med | Feasibility predicate + overflow guard on `(long) m * k > n`. | Google, Amazon |
| 27 | `1552. Magnetic Force Between Two Balls` | Med | Maximize-the-minimum ("Aggressive Cows") predicate. | Amazon L5, Google |
| 28 | `4. Median of Two Sorted Arrays` | Hard | Partition binary search in $O(\log(\min(M, N)))$ — master edge sentinels `MIN_VALUE`/`MAX_VALUE`. | MSFT, Google, Meta |
| 29 | `1901. Find a Peak Element II` | Med | Binary search on columns while scanning max row in $O(M \log N)$ (follow-up: prove correctness!). | Google, Meta |
| 30 | `774. Minimize Max Distance to Gas Station` `[Premium]` | Hard | **Float-precision BS on Answer** (`hi - lo > 1e-6`). *(Free swap: `2226` / practice locally)* | Google |
| 31 | `2560. House Robber IV` | Med | BS on capability + greedy non-adjacent count (DP → BS surprise!). | Google, Amazon 2024–26 |

### Module 4: Monotonic Stack & Monotonic Deque (9)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 32 | `84. Largest Rectangle in Histogram` | Hard | Single-pass monotonic increasing stack (sentinel height `0` trick). | Google, Amazon, MSFT |
| 33 | `85. Maximal Rectangle` | Hard | Reduce each matrix row to a Histogram problem (`84`). | Google, Amazon |
| 34 | `42. Trapping Rain Water` | Hard | Master **both** Two Pointers ($O(1)$ space) **and** Monotonic Decreasing Stack (horizontal layer sum). | All FAANG+ |
| 35 | `239. Sliding Window Maximum` | Hard | Monotonic decreasing `ArrayDeque` storing indices. | Amazon, Google, Meta |
| 36 | `862. Shortest Subarray with Sum at Least K` | Hard | Prefix sums + **Monotonic increasing Deque** (why sliding window fails with negative numbers!). | Google, Amazon |
| 37 | `2104. Sum of Subarray Ranges` | Med | Contribution technique: `sumMax - sumMin` via monotonic stacks (handles duplicates with strict vs non-strict!). | Amazon OA #1 |
| 38 | `316. Remove Duplicate Letters` | Med | Greedy lexicographically smallest monotonic stack + `lastIndex` + `inStack`. | Google, Amazon |
| 39 | `1944. Number of Visible People in a Queue` | Hard | Reverse scan monotonic decreasing stack. | Meta, Google, DoorDash |
| 40 | `1438. Longest Continuous Subarray With Abs Diff <= Limit` | Med | Two monotonic deques (min + max) inside sliding window in $O(N)$. | Google, Uber |

### Module 5: String Parsing, Calculators & State Machines (8)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 41 | `224. Basic Calculator` | Hard | Sign stack handling nested parentheses & unary minus. | Stripe, Meta, Google |
| 42 | `227. Basic Calculator II` | Med | Operator precedence **in $O(1)$ space** using `lastNumber` (no stack!). | Meta, Stripe, Amazon |
| 43 | `772. Basic Calculator III` `[Premium]` | Hard | Unified recursive-descent/stack evaluator (`+ - * / ( )`). *(Practice locally — top Stripe/Meta prep!)* | Stripe, Meta, Google, DoorDash |
| 44 | `65. Valid Number` | Hard | Clean Finite State Machine / flag invariants (`seenDigit`, `seenExp`, `seenDot`). | Stripe, Meta, LinkedIn |
| 45 | `68. Text Justification` | Hard | Pure edge-case mastery: single-word lines, last line left-justify, uneven space distribution. | Google, Airbnb, LinkedIn |
| 46 | `394. Decode String` *(Rewind 2025)* | Med | Dual stack vs index-passing recursion; follow-up: huge nested multiplier streaming. | Google, Meta, Amazon |
| 47 | `71. Simplify Path` | Med | Deque canonicalization; follow-up: relative `cd` path resolution (Meta favorite!). | Meta, Databricks, Amazon |
| 48 | `1249. Minimum Remove to Make Valid Parentheses` | Med | Do it **without a stack** in two passes ($O(1)$ auxiliary tracking). | Meta top-5 |

### Module 6: Sliding Window, Prefix Sum & Counting Hard (7)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 49 | `76. Minimum Window Substring` | Hard | `need`/`formed` frequency tracking; follow-up: match when chars are sparse / `filtered_s`. | Meta, Google, Amazon |
| 50 | `992. Subarrays with K Different Integers` | Hard | `atMost(K) - atMost(K - 1)` exactness trick. | Google, Amazon |
| 51 | `560. Subarray Sum Equals K` | Med | Prefix sum frequency HashMap; follow-up: all positive numbers → $O(1)$ space two pointers! | Meta, Google, Amazon |
| 52 | `523. Continuous Subarray Sum` | Med | Prefix mod `k` earliest index map (watch `k=0` & negative remainder!). | Meta, Google |
| 53 | `30. Substring with Concatenation of All Words` | Hard | Word-length stride sliding window (avoid $O(N \cdot W)$ rescanning!). | Amazon, Google |
| 54 | `2444. Count Subarrays With Fixed Bounds` | Hard | Track `lastBad`, `lastMin`, `lastMax` in one $O(N)$ pass! | Meta, Google, Uber |
| 55 | `2302. Count Subarrays With Score Less Than K` | Hard | Monotonic window sum × length with `long` overflow safety. | Google, Amazon |

### Module 7: Graphs — Multi-Source BFS, Dijkstra, 0-1 BFS & State-Space (10)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 56 | `2812. Find the Safest Path in a Grid` | Med | **Multi-source BFS** (distance-to-thief grid) + **Max-Heap Dijkstra** (or BS on answer). | Amazon L5 Bar Raiser 2026 |
| 57 | `1631. Path With Minimum Effort` | Med | Minimax Dijkstra (edge relaxation = `max(currEffort, absDiff)`). | Google, Uber |
| 58 | `778. Swim in Rising Water` | Hard | Compare 3 solutions: Dijkstra, Union-Find (sorted cells), and BS + BFS. | Google, Amazon, Uber |
| 59 | `787. Cheapest Flights Within K Stops` | Med | State-space Dijkstra (`dist[node][stops]`) vs Bellman-Ford K iterations. | Uber, Amazon, Google |
| 60 | `815. Bus Routes` | Hard | Graph modeling trick: build **stop → routes[]** map, BFS over **routes** (not stops!). | Uber #1, Google, DoorDash |
| 61 | `127. Word Ladder` | Hard | **Bidirectional BFS** + wildcard bucket adjacency (`h*t`). | Google, Amazon, Meta |
| 62 | `1293. Shortest Path in a Grid with Obstacles Elimination` | Hard | 3D state `(r, c, k_left)` BFS + Manhattan-distance pruning shortcut. | Google, Meta, DoorDash |
| 63 | `2290. Minimum Obstacle Removal to Reach Corner` | Hard | **0-1 BFS using `ArrayDeque`** ($O(V + E)$, beats Dijkstra log factor!). | Google, Amazon |
| 64 | `934. Shortest Bridge` | Med | DFS to mark island 1 → Multi-source BFS expansion to island 2. | Meta, Uber, Google |
| 65 | `332. Reconstruct Itinerary` | Hard | **Hierholzer's Algorithm** for Eulerian path with `PriorityQueue` adjacency. | Uber, Google, Meta |

### Module 8: Topological Sort, Union-Find, MST & Bridges (8)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 66 | `210. Course Schedule II` | Med | Kahn's BFS + DFS 3-color cycle detection; print topological order. | Amazon, DoorDash, Stripe, MSFT |
| 67 | `269. Alien Dictionary` `[Premium]` | Hard | Pairwise diff edge building + **prefix trap** (`"abc"` before `"ab"` is invalid!). *(Free swap: `1203` for group topo sort)* | Google, Meta, Airbnb, Amazon |
| 68 | `721. Accounts Merge` | Med | Union-Find connecting email indices + sorted output grouping. | Meta, Google, Amazon |
| 69 | `827. Making A Large Island` | Hard | Component labeling + neighbor deduplication set when flipping a `0`. | Meta, Google, Amazon |
| 70 | `399. Evaluate Division` | Med | Weighted directed graph DFS/BFS **and** weighted Union-Find variant. | Google, Uber, Stripe |
| 71 | `1584. Min Cost to Connect All Points` | Med | Prim's (dense graph $O(N^2)$ without heap!) vs Kruskal's MST. | Google, Amazon |
| 72 | `1192. Critical Connections in a Network` | Hard | **Tarjan's Algorithm** (`disc[]` & `low[]`) for finding bridges in $O(V + E)$. | Amazon, Google (SDE-3!) |
| 73 | `2050. Parallel Courses III` | Hard | **Topo Sort + DAG DP** computing critical-path completion time. | Google, Uber, Amazon |

### Module 9: Trees, LCA, Serialization & BST (8)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 74 | `124. Binary Tree Maximum Path Sum` | Hard | Global max vs returned single-branch gain (clamp negative gains to `0`). | Meta, Google, Amazon, MSFT |
| 75 | `297. Serialize and Deserialize Binary Tree` | Hard | Preorder DFS with `#` sentinel **and** BFS level-order; follow-up: **N-ary Tree (`428`)**. | Google, Amazon, Meta, Uber |
| 76 | `236. Lowest Common Ancestor of a Binary Tree` | Med | Post-order LCA; follow-ups: **nodes may not exist (`1644`), parent pointers (`1650`), N-ary tree**. | Amazon L5 2026, Meta, MSFT |
| 77 | `863. All Nodes Distance K in Binary Tree` | Med | Parent-map annotation + BFS outward from target (or pure recursive distance return!). | Meta, Amazon, Google |
| 78 | `662. Maximum Width of Binary Tree` | Med | Level-order BFS with **per-level offset normalization** (`idx - firstIdx`) to avoid overflow! | Meta, Amazon, Google |
| 79 | `987. Vertical Order Traversal of a Binary Tree` | Hard | Track `(col, row, val)` with exact multi-key tie-breaking sort. | Meta, Google, Amazon |
| 80 | `968. Binary Tree Cameras` | Hard | Greedy 3-state post-order (`UNCOVERED`, `HAS_CAM`, `COVERED`). | Google, Amazon |
| 81 | `173. Binary Search Tree Iterator` | Med | Controlled inorder stack ($O(H)$ space, amortized $O(1)$ `next()`). | Meta, Google, Amazon |

### Module 10: Trie & Prefix Search (5)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 82 | `208. Implement Trie (Prefix Tree)` *(Rewind 2025)* | Med | Clean reusable Java Trie template (array[26] vs Map tradeoff for Unicode). | Google, Amazon, Stripe |
| 83 | `211. Design Add and Search Words Data Structure` | Med | Trie + wildcard `.` DFS branching. | Meta, Google, Amazon |
| 84 | `212. Word Search II` | Hard | Trie + backtracking + **leaf pruning & removing matched words** (crucial to avoid TLE!). | Google, Amazon, Uber, MSFT |
| 85 | `642. Design Search Autocomplete System` `[Premium]` | Hard | Trie nodes caching hot counts / top-3 list; follow-up: scale across distributed shards. *(Free swap: `745. Prefix and Suffix Search`)* | Google, Amazon, Databricks |
| 86 | `1268. Search Suggestions System` | Med | Compare Trie + DFS vs Sort + Binary Search prefix matching. | Amazon OA staple |

### Module 11: Heaps, Scheduling & Linked Lists (7)
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 87 | `295. Find Median from Data Stream` | Hard | Balanced Max-Heap + Min-Heap; **follow-ups:** all nums in `[0,100]` (bucket array!) or 99% in `[0,100]`. | Google, Amazon, MSFT |
| 88 | `23. Merge k Sorted Lists` | Hard | Min-Heap $O(N \log K)$ vs pairwise Divide & Conquer ($O(1)$ extra space!). | Meta, Google, Amazon, MSFT |
| 89 | `215. Kth Largest Element in an Array` | Med | **Randomized Quickselect / 3-way partition** (handles duplicate-heavy test cases!) vs Min-Heap. | Meta, Amazon, Uber |
| 90 | `621. Task Scheduler` | Med | Max-Heap + cooldown queue simulation **and** closed-form formula. | Meta, Amazon, DoorDash, Uber |
| 91 | `25. Reverse Nodes in k-Group` | Hard | Clean dummy-head pointer reversal without recursion (O(1) space). | MSFT, Amazon, Meta |
| 92 | `138. Copy List with Random Pointer` | Med | Interleaved clone nodes ($O(1)$ extra space — beyond the HashMap solution!). | MSFT, Amazon, Meta |
| 93 | `430. Flatten a Multilevel Doubly Linked List` | Med | Iterative DFS splicing child chains into main DLL maintaining `prev` & `next`. | Meta, Amazon, Bloomberg |

### Module 12: High-ROI Dynamic Programming — Only Interview-Grade Patterns (7)
*(Since you already have 259 DP solved, treat these strictly as speed + space-optimization checks.)*
| # | Problem | Diff | Core Pattern & SDE-2/3 Follow-Up | 2025–26 Signal |
| :--- | :--- | :--- | :--- | :--- |
| 94 | `1235. Maximum Profit in Job Scheduling` | Hard | Sort by end time + **DP + Binary Search** (`lastNonOverlapping`) — compare with `TreeMap` DP. | Google, DoorDash, Uber |
| 95 | `300. Longest Increasing Subsequence` | Med | **O(N log N) patience sorting tails array** (and explain why `tails` isn't necessarily the actual LIS!). | Google, Amazon |
| 96 | `354. Russian Doll Envelopes` | Hard | Sort `w` asc, **`h` desc on ties** → 1D $O(N \log N)$ LIS! | Google, Amazon |
| 97 | `72. Edit Distance` | Med | 2D DP → **compress to 1D row**; follow-up: reconstruct edit operations. | Google, Amazon, Stripe |
| 98 | `139. Word Break` | Med | Bottom-up DP (and Trie optimization); **follow-up: solve `140. Word Break II`** if rusty on memoized path reconstruction. | Meta, Amazon, Google |
| 99 | `312. Burst Balloons` | Hard | **Interval DP** — think of the *last* balloon burst in `(l, r)`, not the first! | Google, Amazon |
| 100 | `10. Regular Expression Matching` *(Rewind 2025)* | Hard | 2D DP with `*` zero-vs-multiple match transitions (and clean top-down memoization). | Google, Meta, MSFT, Stripe |

---

## 4. 6-Week Ramp-Up Schedule (Tailored for ~5 YOE & Java Fluency)

Goal: ~2–3 problems/day (16–18/week), **strictly timed** (25 min Med / 35 min Hard), talking aloud as you code.

| Week | Modules | Focus & Drill |
| :--- | :--- | :--- |
| **Week 1** | Module 1 (14) + Module 11 Linked Lists (3) | Rebuild **Java muscle memory** on O(1) data structures (`DLL`, `TreeMap`, `ArrayDeque`). Always write thread-safety notes. |
| **Week 2** | Module 2 (9) + Module 3 (8) | Intervals, Sweep Line, 1D/2D Diff Arrays, and **Binary Search on Answer** predicates without off-by-one bugs. |
| **Week 3** | Module 4 (9) + Module 5 (8) | Monotonic Stack/Deque mastery + bug-free parsing/calculators (Stripe/Meta speed target: <20 min/Med). |
| **Week 4** | Module 6 (7) + Module 7 (10) | Sliding window counting + **Dijkstra / 0-1 BFS / Multi-source BFS / Eulerian Path**. |
| **Week 5** | Module 8 (8) + Module 9 (8) | **Topo Sort, Union-Find, Tarjan's Bridges, Tree LCA/Serialization** (follow-up: N-ary variations!). |
| **Week 6** | Module 10 (5) + Module 11 Heaps (4) + Module 12 DP (7) + **Mocks** | Close Trie gap + high-ROI DP speed pass + **3 full 45-min mixed blind mocks** (pick 1 random Med + 1 Hard from earlier weeks). |

---

## 5. C++ → Java Interview Gotchas Checklist (Since You Recently Switched)

Since `768` of your solved problems are in C++ and your recent submissions are in Java, watch out for these exact interview bugs:
1. **No `std::multiset` or `std::lower_bound` built-in**: Use `TreeMap<K, Integer>` (frequency count map) or write a clean 6-line `lowerBound`/`upperBound` helper.
2. **Comparator overflow**: Never write `(a, b) -> a - b`! Always use `Integer.compare(a, b)` or `Long.compare(a, b)`.
3. **`PriorityQueue` is Min-Heap by default**: For Max-Heap use `Collections.reverseOrder()` or `(a, b) -> Integer.compare(b, a)`. Note `pq.remove(obj)` is **$O(N)$** — use lazy deletion with a `HashMap` or `TreeMap` instead!
4. **Graph/Stack containers**: Prefer `ArrayDeque<>` over legacy `Stack<>` (synchronized/slow) and `LinkedList<>`.
5. **String equality & mutability**: Always `.equals()` (never `==`), `StringBuilder` inside loops, and beware `Integer` cache traps (`-128..127` `==` works, outside fails — always `.equals()` or unbox!).
6. **Modulo with negatives**: Java `%` preserves negative sign — always use `((x % k) + k) % k` in problems like `523`.

---

## 6. Don't Forget Non-DSA Rounds for SDE-2 / SDE-3 (5 YOE)
DSA alone rarely clears L5/SDE-3 loops in 2025–2026:
- **HLD (System Design):** Distributed Rate Limiter, Real-Time Log Monitoring/Aggregation, Inventory/Booking concurrency, News Feed / Search, Notification System.
- **LLD / Machine Coding:** State/Strategy patterns, clean interfaces, concurrency primitives (`ReadWriteLock`, `Semaphore`, atomic CAS), unit tests (especially Amazon, Uber, Atlassian, Stripe).
- **Code Reading / AI-Verification Rounds:** Practice reading unfamiliar multi-file codebases, spotting subtle race conditions, N+1 queries, off-by-one bugs, and explaining trade-offs.
