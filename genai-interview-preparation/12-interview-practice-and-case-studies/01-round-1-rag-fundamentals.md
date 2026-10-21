# Mock Interview MI-01: Round 1 — RAG Fundamentals

- **Format:** 45-Minute Simulated Live Technical Interview
- **Interviewer Persona:** Staff AI Systems Architect (FAANG Bar Raiser)
- **Candidate Persona:** Senior Software Engineer transitioning to AI Engineering
- **Focus Areas:** Document Ingestion, Layout Parsing, Chunking Invariants, Vector Math, ANN Indexing (HNSW/IVF), Failure Attribution.

---

## 🎙️ Live Interview Transcript & Scoring Guide

### Question 1: End-to-End RAG Architecture (00:00 – 08:00)

**Interviewer:**  
> "Welcome! Let's start with a foundational architectural question. Walk me through the end-to-end data flow of an enterprise Retrieval-Augmented Generation (RAG) system. What are the key architectural boundaries between ingestion and query serving, and where does the system fail most frequently in production?"

**Candidate (Strong Delivery):**  
> "An enterprise RAG system decouples knowledge retrieval from language reasoning across two distinct lifecycles: an **Asynchronous Ingestion Pipeline** and a **Synchronous Query Serving Pipeline**.
>
> In the **Ingestion Pipeline**, unstructured documents are triaged between digital text and scanned OCR, parsed into layout-aware Document ASTs preserving tables and reading order, split into hierarchical chunks, enriched with immutable tenant and RBAC metadata, converted into dense vectors via an embedding model, and persisted into a vector database with an Approximate Nearest Neighbor index alongside a sparse inverted index.
>
> In the **Query Serving Pipeline**, a user query with an authenticated JWT undergoes query expansion, passes through a mandatory hard pre-filter for tenancy and authorization, and executes parallel hybrid retrieval—combining dense HNSW vector search with sparse BM25 lexical search. Candidates are merged via Reciprocal Rank Fusion, reranked using a GPU-batched Cross-Encoder, and assembled into an immutable prompt schema with strict Grounded Refusal constraints before streaming to an LLM.
>
> In production, the architecture fails most frequently at three boundaries:
> 1. Ingestion data corruption (tables flattened or context severed mid-sentence).
> 2. Security leakage (applying RBAC filters *after* vector retrieval rather than as pre-filters).
> 3. Semantic mismatch (vector similarity retrieving high-cosine matches that carry the opposite legal polarity)."

**Interviewer Follow-up:**  
> "You emphasized applying authorization filters before vector retrieval. What exact failure mode occurs if an engineer applies authorization filters *after* vector search?"

**Candidate:**  
> "That causes **Context Starvation**. If the vector database returns the top 20 globally similar documents, but all 20 belong to restricted corporate tenants or privileged executive files, an application-layer post-filter strips all 20 results. The LLM receives zero context and responds that no information exists—even though perfectly valid, accessible documents existed at ranks 21 through 40. Furthermore, calculating distance across unauthorized vectors wastes GPU compute and introduces side-channel timing attack vectors."

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph Ingestion["🚀 Asynchronous Document Ingestion Pipeline"]
        RawDocs["⚙️ Unstructured Docs (PDF, HTML, DOCX)"] --> Triage{"🤖 Format Triage & Layout Parser"}
        Triage --> AST["🌳 Document AST (Tables preserved as HTML, Headings)"]
        AST --> Chunker["🔤 Hierarchical Chunker (Parent-Child 1024/128 tokens)"]
        Chunker --> Enrich["⚙️ Metadata Enrichment (Tenant_ID, RBAC ACLs, Timestamp)"]
        Enrich --> Embedder["🧠 Embedding Model (L2 Normalized Dense Vectors)"]
        Embedder --> VectorDB[("🗄️ Vector DB: HNSW Index (Child Chunks)")]
        Enrich --> InvertedIndex[("🗄️ Sparse BM25 Index (Lexical Tokens)")]
        Enrich --> BlobStore[("🗄️ Object Store (Parent Chunks)")]
    end

    subgraph Serving["🔍 Synchronous Query Serving Pipeline"]
        User["👤 User Query + JWT Token"] --> Gateway["📡 API Gateway: Auth & JWT Validation"]
        Gateway --> PreFilter["🔍 Hard Security Pre-Filter (Tenant_ID + ACL Scope)"]
        PreFilter --> Hybrid["🔍 Parallel Hybrid Search"]
        Hybrid --> SearchDense["🔢 Dense HNSW Search (Top 50)"]
        Hybrid --> SearchSparse["🔤 Sparse BM25 Search (Top 50)"]
        SearchDense & SearchSparse --> RRF["🎯 Reciprocal Rank Fusion (RRF)"]
        RRF --> Hydrate["⚙️ Parent Chunk Hydration & Deduplication"]
        Hydrate --> Rerank["🧠 Cross-Encoder Reranker (Top 5)"]
        Rerank --> PromptAssemble["⚖️ Prompt Assembler + Grounded Invariant"]
        PromptAssemble --> Generator["🧠 LLM Inference Engine (SSE Streaming)"]
    end
```

#### Evaluation Rubric for Question 1:
| Dimension | Weak Response (L4 / Mid) | Good Response (L5 / Senior) | Bar-Raiser Response (L6+ / Staff) |
| :--- | :--- | :--- | :--- |
| **Pipeline Decomposition** | Merges ingestion and querying into one monolithic step; focuses on framework abstractions. | Clearly distinguishes offline ingestion from online query serving; mentions embeddings and vector store. | Decouples async ingestion AST generation from sync query pipelines; specifies parent-child hydration and tenant ACL pre-filtering. |
| **Security & Isolation** | Mentions passing user ID in the LLM prompt. | Identifies RBAC metadata filtering at the database layer. | Details why post-filtering causes context starvation and timing side-channels; mandates cryptographic tenant tokens in query engine. |
| **Production Failure Attribution** | Blames LLM hallucinations generally. | Identifies chunk size issues and poor embeddings. | Pinpoints table flattening in PDF byte streams, polarity blindness in bi-encoders, and latency cliffs in cross-encoder rerankers. |

- **Interviewer Evaluation:** **Pass (Senior/Staff Level)**. Clear lifecycle separation, immediate identification of context starvation, zero hesitation on pre- vs post-filtering.

---

### Question 2: Document Parsing & Layout Preservation (08:00 – 16:00)

**Interviewer:**  
> "Suppose we are ingesting 5 million pages of health insurance policy documents. Many pages contain complex multi-column articles and 4-column cost-sharing tables with merged headers. Why does a standard stream parser like `pypdf` fail, and how do you design an ingestion parser that scales economically?"

**Candidate (Strong Delivery):**  
> "PDF is not a structured document object model; it is a compiled 2D canvas drawing instruction set. Standard extractors read text stream operators linearly from the byte stream, which has zero guarantee of matching visual human reading order.
> On multi-column layouts, it reads across the column divider, concatenating lines from adjacent columns into nonsensical prose.
> On tables, it flattens the grid into a single string of numbers and words, permanently severing cell values from their column and row headers.
>
> To solve this economically at a 5-million-page scale:
> 1. We deploy a **Tiered Classification Gateway**:
>    - 75% of pages are native digital text with simple layouts: we route them to fast coordinate-based extractors (`PyMuPDF`) at $0.001/page.
>    - 20% of pages contain tables or multi-column layouts: we route them to a specialized layout-aware parser (such as LayoutLMv3 or Surya) that detects bounding boxes and reconstructs tables into **HTML `<table>` blocks** preserving explicit row and column headers.
>    - 5% of degraded scans go to an OCR pipeline.
> 2. This tiered architecture maintains >98% structural table fidelity while slashing ingestion compute costs by over 80% compared to blindly running multimodal Vision LLMs on all 5 million pages."

**Interviewer Follow-up:**  
> "Why do you prefer HTML tables over Markdown tables for complex enterprise documents?"

**Candidate:**  
> "Markdown tables cannot natively represent **merged cells** (`colspan` and `rowspan`) or multi-line cell paragraphs. If a financial table groups columns—such as a header '2024' spanning four quarterly sub-columns—Markdown must flatten or duplicate cells, corrupting cell-header binding. HTML `<th>`, `<tr>`, and `<td>` tags handle arbitrary row/column spans natively, and all modern foundation LLMs are extensively pretrained on web HTML tables."

- **Interviewer Evaluation:** **Strong Pass**. Candidate understands low-level PDF specifications, proposes a cost-effective triage pipeline, and defends HTML over Markdown from first principles.

---

### Question 3: Chunking Strategies & Boundary Effects (16:00 – 25:00)

**Interviewer:**  
> "Compare fixed-size chunking with parent-child hierarchical chunking. How does chunk size establish a tension between retrieval precision and generation context sufficiency, and how does parent-child chunking resolve it?"

**Candidate (Strong Delivery):**  
> "Embedding models suffer from an **Information Bottleneck**: mean pooling averages an entire sequence into a single fixed vector.
> - **Small chunks (e.g. 128 tokens):** Produce vectors with high semantic specificity, yielding high **Retrieval Precision**. However, when passed to an LLM, the chunk lacks surrounding qualifying context, exceptions, or definitions, causing context starvation and generation failure.
> - **Large chunks (e.g. 1024 tokens):** Contain complete narrative context, but the vector representation is diffuse and diluted. High-level noise pulls the vector away from specific factoid queries, lowering retrieval recall.
>
> **Parent-Child Chunking resolves this tension by decoupling the retrieval unit from the synthesis context**:
> 1. We chunk the document into 1024-token **Parent Chunks** representing complete policy sections.
> 2. Each parent is subdivided into 128-token **Child Chunks** with a UUID link to the parent.
> 3. We index **only Child Chunks** in our HNSW vector index.
> 4. When a query matches a child chunk, the query engine extracts the `parent_id` from metadata and hydrates the **Parent Chunk** into the LLM context window.
> We achieve the high retrieval precision of small vectors alongside the rich context sufficiency of large documents."

**Interviewer Follow-up:**  
> "What happens if 4 child chunks from the exact same parent document appear in your top-5 retrieval results?"

**Candidate:**  
> "Without deduplication, the system would inject four identical 1024-token parent blocks into the prompt, burning 4,000 redundant tokens, driving up API costs, and triggering the Lost-in-the-Middle attention dip. In our query pipeline, we implement **Parent Deduplication**: we group retrieved children by `parent_id`, sort parents by the maximum child similarity score, and hydrate each unique parent exactly once into the prompt."

**Interviewer Second Follow-up (2026 Architectural Probe):**  
> "Parent-child chunking works when evidence lives in local sections. What if the user asks a holistic corpus-wide thematic question across 500 policies—e.g., 'Summarize how our underwriting risk appetite for cyber claims changed across all commercial lines'? Child chunks fail to capture the high-level pattern, and retrieving 500 parents exceeds the context window. How do you solve this?"

**Candidate:**  
> "That is the boundary where Parent-Child chunking breaks and **Recursive Abstractive Processing (RAPTOR)** or **GraphRAG DRIFT** is required:
> 1. **Parent-Child is Local**: It expands context strictly along linear document byte boundaries.
> 2. **RAPTOR is Global & Thematic**: We run unsupervised Gaussian Mixture Model (GMM) soft clustering over all text chunks across all 500 policies, generate recursive LLM summaries for each cluster, and cluster the summaries iteratively into an abstraction tree.
> 3. **Query Resolution**: The holistic question matches top-layer root and intermediate thematic summary nodes directly in vector space, returning the cross-policy synthesis in a single prompt without drowning the LLM in hundreds of raw policy pages."

- **Interviewer Evaluation:** **Strong Pass (Staff Level)**. Candidate recognizes the structural limitations of local window expansion and fluently introduces RAPTOR tree abstraction for thematic queries.

---

### Question 4: Vector Geometry & Metric Invariants (25:00 – 34:00)

**Interviewer:**  
> "Explain Cosine Similarity, Dot Product, and Euclidean (L2) Distance. Why is L2-normalized Dot Product preferred in production vector databases over raw Cosine Similarity, and how much RAM is required to store 10 million 1536-dimensional FP32 vectors in an HNSW index?"

**Candidate (Strong Delivery):**  
> "Cosine Similarity measures the cosine of the angle between two vectors, invariant to magnitude. Dot Product multiplies corresponding coordinate dimensions and sums them, scaling with both angle and magnitude. Euclidean distance measures the straight-line spatial gap between vector endpoints.
>
> On **L2-normalized unit vectors** (`||u|| = 1, ||v|| = 1`), the endpoints lie on the surface of a unit hypersphere. Here, **Cosine Similarity is mathematically identical to Dot Product**, and squared Euclidean distance is simply `2 - 2 * Dot_Product(u, v)`.
>
> In production vector databases, we pre-normalize vectors at ingestion because raw Cosine Similarity requires calculating vector norms—involving expensive runtime square roots and divisions—for every single candidate comparison. L2-normalized Dot Product executes via single-cycle **SIMD Fused Multiply-Add (FMA)** instructions, accelerating search throughput by 3x–5x on modern CPU/GPU hardware.
>
> For RAM sizing across 10 million 1536-dimensional vectors:
> - Raw FP32 vectors: `10,000,000 * 1536 * 4 bytes ~= 61.44 GB`.
> - HNSW graph overhead (bidirectional neighbor edge lists for `M = 32`): adds approximately 80% to 100% memory overhead (~50 GB).
> - **Total Index RAM Required:** **~110 GB to 125 GB RAM**, necessitating a clustered multi-node deployment or 8-bit scalar quantization (SQ8) to compress footprint by 75% down to ~35 GB."

- **Interviewer Evaluation:** **Pass (Staff Level)**. Proved unit hypersphere equivalence without LaTeX, calculated exact hardware memory footprint, and suggested scalar quantization.

---

### Question 5: ANN Indexing (HNSW vs. IVF) & Hybrid Search (34:00 – 45:00)

**Interviewer:**  
> "Deep-dive into HNSW and IVF. Compare their index build times, query latencies, and update behaviors. Then explain: why is vector search alone inadequate for enterprise IT support or medical search, and how does Hybrid Search resolve it?"

**Candidate (Strong Delivery):**  
> "ANN algorithms trade 1–3% of search recall for a 100x latency reduction compared to brute-force `O(N * d)` exact k-NN.
> - **HNSW (Graph-based):** A multi-layer skip graph. Higher layers have sparse, long-range express links for fast logarithmic geometric routing; Layer 0 has dense local clustering. It provides sub-10ms query latency and the highest recall (95–99%), but has slow build times (`O(N log N)` heavy graph insertion) and heavy memory overhead for graph edges.
> - **IVF (Clustering-based):** Partitions vector space into `nlist` Voronoi cells via k-means. At query time, it scans only the nearest `nprobe` centroids. It builds faster and uses minimal memory overhead, but has lower recall and requires periodic offline re-clustering as data drifts.
>
> **Why Vector Search Alone Fails in Enterprise Support:**
> Dense embeddings compress token sequences into continuous semantic vectors. They excel at high-level concepts, but **fail on exact alphanumeric codes, model numbers, error codes, and unique identifiers** (e.g. `ERR-0x80070005` or `CPT-99214`). The subword tokenizer fragments these into generic pieces, scattering the vector.
>
> **The Solution: Hybrid Search with Reciprocal Rank Fusion (RRF)**:
> We execute dense HNSW vector search and sparse BM25 inverted index search concurrently. BM25 catches exact keyword matches, while HNSW catches conceptual intent. We merge candidates using RRF:
> `RRF_Score(d) = sum( 1 / (60 + rank_i(d)) )`.
> A document ranking well across both lists is elevated to the top of the candidate pool, which is then refined by a Cross-Encoder reranker."

**Interviewer Follow-up:**  
> "How do you handle real-time document deletions in an HNSW index without corrupting graph search?"

**Candidate:**  
> "HNSW does not support cheap in-place atomic node deletion; removing a node can break graph connectivity and create unreachable island subgraphs.
> We use **Soft Deletion with Tombstone Bitsets**:
> When a document is deleted, we flip a bitmask in the storage engine. During graph traversal, the search algorithm still uses the tombstoned node as a routing bridge to traverse between clusters, but excludes it from the final result set. A background compaction worker periodically rebuilds dirty graph segments during off-peak hours."

- **Interviewer Evaluation:** **Pass (Staff Level)**. Mastered graph vs inverted list tradeoffs, derived tombstone bitsets, and proved hybrid RRF necessity.

#### ANN Indexing Architecture Comparison:
| Index Strategy | Index Construction Time | Query Latency (p99) | Recall @ 10 | RAM Footprint Overhead | Dynamic Mutation Behavior | Production Sweet Spot |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Exact Flat (k-NN)** | Zero (`O(1)` append) | Slow: `O(N * d)` (~100-800ms) | 100% (Ground truth) | 0% (Raw vectors only) | Instant appends and deletes | < 50k vectors; validation benchmarks |
| **HNSW (Graph)** | Slow: `O(N log N)` (~hours for 10M) | Ultra-Fast (< 5-15ms) | Highest (95% - 99%) | Heavy (+80% to +120% for edge lists) | Soft tombstone deletion; background rebuild | Latency-critical serving (< 50M vectors) |
| **IVF-Flat (Centroids)** | Fast: `O(N * k * iterations)` | Medium (20-60ms) | Moderate (85% - 92%) | Low (+5% to +10% for inverted lists) | Requires periodic offline re-clustering | Moderate read scale with tight RAM limits |
| **IVF-PQ (Quantized)** | Medium (K-Means + Codebook) | Fast (< 15-25ms) | Lower (75% - 88%) | Minimal (Compresses vectors by 80-90%) | Quantization distortion on vector updates | Giant corpus (> 100M vectors) on limited RAM |
| **SCaNN (Anisotropic)** | Medium-Slow | Ultra-Fast (< 8-12ms) | High (90% - 96%) | Moderate (Quantized + re-scoring buffer) | Batch rebuilds required | High-throughput web-scale search (Google) |

---

## 📊 Final Interview Scorecard

| Competency Area | Rating (1–5) | Evaluator Notes |
|---|:---:|---|
| **System Decomposition** | 5 / 5 | Clear separation of ingestion vs query pipelines; proactive security boundaries. |
| **Ingestion & Parsing** | 5 / 5 | Mastered PDF stream limitations, layout analysis, and tiered cost routing. |
| **Information Retrieval Trade-offs** | 5 / 5 | Fluent on parent-child chunking, pooling bottlenecks, and parent deduplication. |
| **Vector Mathematics & Geometry** | 5 / 5 | Derived unit hypersphere equivalence; accurate RAM capacity calculations. |
| **Production Index Engineering** | 5 / 5 | Deep grasp of HNSW graph mechanics, IVF clustering, and tombstone deletion. |
| **OVERALL RECOMMENDATION** | **STRONG HIRE** | Ready for Lead / Staff AI Architect responsibilities. |
