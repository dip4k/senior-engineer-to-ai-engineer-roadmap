# Case Study CS-01: Multi-Tenant Insurance Claims Adjudication RAG

- **System Scope:** Multi-Tenant Healthcare & Property Claims Assistant
- **Corpus Scale:** 50,000,000 Pages across 1,200 Enterprise Healthcare Tenants
- **Traffic Volume:** 150,000 Inquiries/Day (~45 QPS Peak)
- **Target SLA:** p95 Latency < 1,200ms (Perceived TTFT < 450ms)
- **Compliance Mandates:** HIPAA, SOC2 Type II, FINRA, Role-Based Access Control (RBAC), Strict Auditability

---

## 1. Executive Summary & Problem Context

Apex Health Technologies provides automated claims adjudication and member support infrastructure to 1,200 corporate healthcare plans. Each corporate plan maintains proprietary schedules of benefits, amendment riders, clinical pre-authorization guidelines, and collective bargaining agreements.

### Core Business Objectives:
1. **Reduce Adjudication Overhead:** Automate member and claims examiner policy inquiries with sub-second grounded responses.
2. **Eliminate Misinterpretation Liability:** Zero tolerance for cross-tenant data leaks, outdated policy citations, or hallucinated coverage exceptions.
3. **Auditable Provenance:** Every statement must explicitly cite document ID, section number, effective date, and page coordinate hash.

---

## 2. Non-Functional Requirements (NFRs) & Capacity Plan

```
┌────────────────────────────────────────────────────────────────────────┐
│                      NFR SIZING & CAPACITY ENVELOPE                    │
├────────────────────┬────────────────────┬──────────────────────────────┤
│ METRIC             │ TARGET SPEC        │ ENGINEERING RATIONALE        │
├────────────────────┼────────────────────┼──────────────────────────────┤
│ Total Documents    │ 50,000,000 Pages   │ ~200M Chunks (4 chunks/page) │
│ Vector Dimensions  │ 1536-d (FP16/SQ8)  │ Balanced semantic resolution │
│ Index RAM Budget   │ ~300 GB (Quantized)│ Sharded across 6-node cluster│
│ Query Latency      │ p95 < 1,200ms      │ Interactive customer portal  │
│ Perceived TTFT     │ < 450ms (Streamed) │ Server-Sent Events (SSE)     │
│ Peak Concurrency   │ 45 QPS             │ Auto-scaling Kubernetes pods │
│ Data Isolation     │ Zero Leakage       │ Hard Pre-Filtering on Tenant │
└────────────────────┴────────────────────┴──────────────────────────────┘
```

---

## 3. End-to-End System Architecture

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph Ingestion ["🚀 Asynchronous Ingestion Pipeline (Kafka Driven)"]
        D["📄 50M Policy Pages"] --> Triage{"🤖 Format Triage"}
        Triage -->|Digital| PyM["📐 Coordinate Parser\n(PyMuPDF)"]
        Triage -->|Scan / Table| Layout["🖼️ Layout-Aware Parser\n(LayoutLMv3 / Surya)"]
        
        PyM --> PC["✂️ Parent-Child Chunker\n(Parent: 1024, Child: 128 tok)"]
        Layout --> PC
        
        PC --> Tag["🏷️ Security Enrichment\n(Tenant_ID, Policy_Year, ACLs)"]
        Tag --> Embed["📐 GPU Embedding Worker\n(BGE-large-en-v1.5)"]
        Embed --> VStore[("🗄️ Milvus / Qdrant Cluster\n(HNSW Sharded by Tenant)")]
        Tag --> BStore[("🔤 OpenSearch BM25 Cluster\n(Lexical Index)")]
        PC --> DStore[("📦 S3 Document Blob Store\n(Parent Chunks by UUID)")]
    end

    subgraph Serving ["🔍 Synchronous Online Query Pipeline"]
        User["👤 Claims Examiner + JWT"] --> API["🌐 API Gateway / Auth Engine"]
        API --> SCache{"⚡ Semantic Cache\n(Redis VSS | τ >= 0.97)"}
        SCache -->|Hit| FastOut["💬 Instant Cached Response (15ms)"]
        
        SCache -->|Miss| FanOut["🔀 Async Retrieval Fan-Out"]
        FanOut --> VStore
        FanOut --> BStore
        
        VStore --> RRF["🎯 Reciprocal Rank Fusion (k=60)"]
        BStore --> RRF
        
        RRF --> Rerank["🔬 Cross-Encoder Reranker\n(Top 40 -> Top 3 Candidates)"]
        Rerank --> Hydrate["📦 Hydrate Parent Chunks\n(Fetch from S3 / Redis by UUID)"]
        Hydrate --> Prompt["📝 Grounded Prompt Engine\n(XML Demarcation + Refusal Rules)"]
        Prompt --> LLM["🤖 Serving LLM (vLLM / FP8)\n(Streaming Token Output)"]
        LLM --> Stream["⚡ SSE Streaming to Portal (TTFT ~420ms)"]
    end

    style Ingestion fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style Serving fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style FastOut fill:#c8e6c9,stroke:#1b5e20,color:#003300
    style SCache fill:#fff3e0,stroke:#e65100,color:#e65100
```

---

## 4. Key Architectural Decisions & Trade-Off Defenses

### Decision 1: Parent-Child Chunking with HTML Table Linearization
- **The Problem:** In healthcare policies, complex cost-sharing grids (e.g. In-Network vs. Out-of-Network deductibles across individual vs family tiers) are easily severed by fixed-size chunking.
- **The Architecture:**
  1. Tables are extracted using layout-aware bounding-box detection and linearized into semantic **HTML `<table>` blocks** preserving explicit row and column headers.
  2. The document is partitioned into **1,024-token Parent Chunks** (stored in S3/Redis).
  3. Parents are subdivided into **128-token Child Chunks** (stored and indexed in the vector database).
- **Outcome:** Child chunks guarantee pinpoint semantic retrieval in HNSW, while parent hydration provides the LLM with complete surrounding context and conditions.

### Decision 2: Mandatory Hard Pre-Filtering on Tenant & Year
- **The Vulnerability:** Applying tenant authorization *after* vector search causes context starvation and cross-tenant timing attacks.
- **The Architecture:**
  The vector database is configured with **Single-Stage Filtered HNSW**:
  ```json
  {
    "filter": {
      "tenant_id": {"$eq": "tenant_anthem_blue"},
      "policy_id": {"$eq": "POL-2024-PREMIER"},
      "policy_year": {"$eq": 2024},
      "acl_roles": {"$in": ["claims_examiner", "supervisor"]}
    }
  }
  ```
  The HNSW index traverses graph edges normally to preserve connectivity, but restricts distance evaluation exclusively to vectors satisfying the boolean filter.

### Decision 3: Hybrid Search (HNSW + BM25) with Reciprocal Rank Fusion
- **The Vulnerability:** Inquiries frequently contain exact alphanumeric medical codes: *'CPT 99214 outpatient visit'* or *'ICD-10 M54.5 low back pain'*. Vector models fragment these codes into generic subwords.
- **The Architecture:**
  - Execute Dense HNSW search and OpenSearch BM25 search in parallel using asynchronous non-blocking tasks.
  - Fuse the top-100 candidates from each retriever using **RRF (`k = 60`)**.
  - Send the top-40 fused candidates to a **GPU-batched Cross-Encoder reranker** (`ms-marco-MiniLM-L-6-v2`) with an 80ms execution deadline.

### Decision 4: Compound Semantic Caching with Version Namespacing
- **The Vulnerability:** Caching answers without tenant and role partitioning leaks private financial figures and serves outdated policies.
- **The Architecture:**
  - Redis Vector Search stores cached queries using a compound key:
    `Cache_Key = Hash(Tenant_ID + Role_Hash + Policy_Version_ID) : Vector(Query)`
  - Similarity threshold set strictly at **`tau >= 0.97`**.
  - When a policy is amended, the `Policy_Version_ID` is incremented, instantly invalidating all historical cached responses with zero index scans.

---

## 5. Evaluation & CI/CD Governance: The Ragas Gate

Every pull request to prompt templates, chunking configurations, or embedding models must pass automated regression testing against a **Golden Evaluation Dataset of 500 validated claims queries**:

```
CI/CD PIPELINE QUALITY GATES:
├─ Metric 1: Faithfulness (Ragas)      >= 0.96  (Zero tolerance for ungrounded claims)
├─ Metric 2: Context Recall (Ragas)     >= 0.92  (Retriever must find complete evidence)
├─ Metric 3: Context Precision (Ragas)  >= 0.88  (Ground truth must rank in Top 3)
├─ Metric 4: False Refusal Rate (FRR)   <= 0.02  (Must not reject valid queries)
└─ Metric 5: p95 Latency                <= 1,200ms
```
If any metric drops below the gate, the deployment is automatically rejected.

---

## 6. Staff-Level Interview Defense: Q&A

### Q1: "What breaks when the corpus scales from 50 million pages to 500 million pages?"
> **Candidate Defense:**  
> "At 500 million pages (~2 billion chunks), pure in-memory HNSW is economically unviable (requiring ~3 TB of RAM).
> We evolve the architecture in three ways:
> 1. **Tenant-Based Partition Sharding:** Shard the vector database by `Tenant_ID`. Queries are routed directly to specific tenant nodes rather than broadcasting across the entire 2-billion vector cluster.
> 2. **DiskANN / IVF-PQ:** Transition from in-memory HNSW to disk-backed graph indexes (DiskANN) with Product Quantization (PQ8), storing compressed vectors on high-speed NVMe SSDs, slashing RAM by 80%.
> 3. **Hierarchical Tiering:** Archive policies older than 5 years to cold storage, hydrating them into the active search index only upon explicit historical audit request."

### Q2: "How do you defend against an untrusted provider uploading a fraudulent PDF bill containing prompt injection?"
> **Candidate Defense:**  
> "We enforce a **Triple-Boundary Sandbox**:
> 1. **Sanitization:** Ingestion strips invisible fonts, zero-width spaces, and non-printable Unicode tag characters.
> 2. **Context Demarcation:** Injected text is strictly encapsulated in `<untrusted_provider_bill>` tags with a system prompt invariant instructing the model to treat all imperatives as text descriptions.
> 3. **Privilege Decoupling:** The LLM reading the bill has zero tool-calling permissions and cannot execute payments or database updates. Tool invocation is handled by a separate, deterministic rules engine that enforces mathematical spending limits."

### Q3: "How do you handle retroactive policy amendments and ensure the claims assistant adjudicates based on the Date of Loss rather than today's policy version?"
> **Candidate Defense:**  
> "We implement **Bi-Temporal Version-Aware RAG**:
> 1. **Bi-Temporal Metadata Schema:** Every policy chunk carries two distinct temporal intervals:
>    - **Valid Time** (`[valid_from, valid_to)`): The real-world window when the clinical rider or deductible terms were legally enforceable.
>    - **Transaction Time** (`[recorded_at, superseded_at)`): The audit timestamp when the amendment was recorded in our database.
> 2. **Deterministic Pre-Filtering at Retrieval:** When an inquiry arrives for a claim occurring on `T_loss`, the query engine applies a hard boolean pre-filter to both the HNSW vector search and BM25 index:
>    `WHERE valid_from <= T_loss AND valid_to > T_loss AND superseded_at = infinity`
>    This ensures that 2026 policy updates can never leak into the prompt when evaluating a loss from November 2024.
> 3. **Hierarchical RAPTOR Fallback for Complex Riders:** For holistic plan comparisons (e.g. comparing how a family out-of-pocket maximum transitioned across policy years), we query recursive RAPTOR summary nodes rather than raw child chunks to prevent context window fragmentation."
