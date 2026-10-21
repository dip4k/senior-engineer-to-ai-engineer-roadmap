# Module: Enterprise AI Gateway, Real-Time Streaming RAG, and Advanced Evaluation Engineering

## A. Overview of Enterprise AI Infrastructure and Evaluation Systems

In technical hiring loops for Senior, Staff, and Lead Artificial Intelligence Engineers at product firms (Stripe, Databricks, Snowflake, Uber) and global enterprise systems integrators (Accenture, Deloitte, Cognizant, AWS ProServe), interviewers focus heavily on **enterprise reliability, real-time data pipelines, and quantitative verification**:

1. **Pre-Retrieval Query Engineering:** Transforming short, ambiguous user prompts using **Hypothetical Document Embeddings (HyDE)**, sub-query decomposition, and step-back abstractions to maximize retrieval recall.
2. **Real-Time Streaming RAG & Change Data Capture (CDC):** Keeping vector indexes synchronized with mutating production databases in sub-2 seconds using event-driven architectures without corrupting HNSW graphs.
3. **Executable Code & SQL Sandboxed Evaluations:** Moving beyond LLM-as-a-judge to evaluate generated code and database queries via isolated Docker/gVisor sandboxes and deterministic unit tests (`pass@k`).
4. **Synthetic Data Generation Engines:** Constructing high-quality fine-tuning and evaluation corpora using **Self-Instruct**, **Evol-Instruct**, programmatic rejection sampling, and MinHash de-duplication.
5. **Enterprise AI Gateway & Cascade Routing:** Slashing enterprise token expenditure by 70% using intelligent query complexity classifiers to route traffic dynamically across small, frontier, and reasoning model tiers.
6. **Repository-Scale Code Intelligence:** Ingesting large codebases for legacy modernization using **Tree-sitter Abstract Syntax Trees (ASTs)** and symbol dependency graphs rather than naive flat text dumps.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph OverviewStack["🔍 Enterprise AI Gateway, Streaming RAG & Evaluation Architecture"]
        direction TB
        
        subgraph CDCStream["⚙️ 1. Real-Time Streaming Ingestion (CDC)"]
            PG[("🗄️ PostgreSQL DB")] -- "WAL Stream" --> Deb["⚙️ Debezium / Kafka Topic"]
            Deb --> Worker["🤖 Async Worker Pool"]
            Worker --> VStore[("🗄️ Vector Store (Tombstone Deletes)")]
        end

        subgraph GatewayRouting["🧠 2. Dynamic Model Cascade Routing (AI Gateway)"]
            UserQ["👤 User Query"] --> Classifier{"🧠 Complexity Classifier"}
            Classifier -- "Simple / Classification" --> SLM["🧠 Small 8B SLM ($0.15 / 1M)"]
            Classifier -- "Complex Multi-Doc RAG" --> Frontier["🧠 Frontier Model ($3.00 / 1M)"]
            Classifier -- "Math / Formal Logic" --> Reasoning["🧠 Reasoning Model ($15.00 / 1M)"]
        end

        subgraph SandboxedEval["⚙️ 3. Sandboxed Execution Evaluation"]
            GenCode["📄 Generated Code"] --> MicroVM["⚙️ Ephemeral MicroVM Sandbox (gVisor)"]
            MicroVM --> UnitTests["⚙️ Execute Golden Unit Tests"]
            UnitTests --> PassK["✅ Compute pass@k Score"]
        end

        CDCStream ~~~ GatewayRouting ~~~ SandboxedEval
    end
```

---

## 🔍 Topic 1: Pre-Retrieval Query Engineering (HyDE, Decomposition & Step-Back)

### Primary Interview Question
> **"Why does naive semantic vector search fail when user queries are short or multi-faceted, and how do query transformation techniques like HyDE and Sub-Query Decomposition improve retrieval recall?"**

### Core Engineering Problem Solved
Traditional vector bi-encoders embed queries and documents into the same latent space. However, real-world search encounters an **asymmetry problem**:
- **The Query:** Short, interrogative, and dense in intent (*"OOM 137 in Kubernetes"*).
- **The Target Chunk:** Long, declarative, and descriptive (*"When a container exceeds its memory limit, the Linux kernel OOM killer sends SIGKILL (exit code 137)..."*).
Because vector cosine distance measures semantic similarity, a question vector often has low mathematical proximity to its ideal answer vector.

#### The Three Core Pre-Retrieval Transformations:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph Transformations["🔍 Pre-Retrieval Query Transformation Archetypes"]
        direction TB

        subgraph HyDE["🔢 1. Hypothetical Document Embeddings (HyDE)"]
            Q1["🔍 Query: 'Fix K8s Exit Code 137'"] --> PromptHyDE["🧠 Fast LLM: Generate Speculative Chunk"]
            PromptHyDE --> Hypo["⚙️ Hypothetical Doc: 'K8s 137 is OOMKilled...'"]
            Hypo --> EmbedHyDE["🔢 Dense Vector Embedding"]
            EmbedHyDE --> Search1["🔢 Vector Proximity Match to Real Corpus Docs"]
        end

        subgraph SubQuery["🔍 2. Sub-Query Decomposition (Multi-Hop)"]
            Q2["🔍 Query: 'Compare Snowflake vs Databricks Q3 Growth'"] --> Decomp["📄 Planning Prompt"]
            Decomp --> SubA["🔍 Sub-Query A: 'Snowflake Q3 Revenue' -> RAG Path A"]
            Decomp --> SubB["🔍 Sub-Query B: 'Databricks Q3 Revenue' -> RAG Path B"]
            SubA & SubB --> Merge["🎯 RRF Rank Fusion & Joint Synthesis"]
        end

        subgraph StepBack["⚙️ 3. Step-Back Prompting (Systemic Abstraction)"]
            Q3["🔍 Query: 'Why Cassandra dropped writes at 2 PM'"] --> Abstract["📄 Step-Back Prompt: General Architectural Question"]
            Abstract --> HighLevel["⚙️ 'Common root causes of Cassandra write drop under peak load'"]
            HighLevel --> Search3["⚙️ Retrieves Foundational Principles to Ground Incident"]
        end

        HyDE ~~~ SubQuery ~~~ StepBack
    end
```

### Senior Spoken Answer (60–90 Seconds)
> "In production RAG, naive vector similarity frequently fails because queries and answers occupy asymmetric linguistic distributions.
> 
> We implement **pre-retrieval query transformation** to reshape the query before it hits our indexes:
> 
> 1. **Hypothetical Document Embeddings (HyDE):** We prompt a fast, low-latency model to generate a speculative answer chunk. Even if the hypothetical answer contains minor factual errors, its vocabulary, structure, and embedding profile align closely with real documentation in the vector database, bridging the query-document gap.
> 2. **Sub-Query Decomposition:** For comparative or multi-hop questions, a planning prompt decomposes the prompt into independent atomic queries, executes parallel asynchronous vector searches, and merges the retrieved candidate pools using Reciprocal Rank Fusion.
> 3. **Step-Back Prompting:** For complex troubleshooting queries, we generate a high-level conceptual query to retrieve foundational system principles, preventing the model from missing the forest for the trees.
> 
> The engineering trade-off is **additional latency**: running a model call before retrieval adds 200–400ms to the request. We guard this by using a fast query classifier to apply transformations only when query ambiguity exceeds a calibrated threshold."

---

## 🔄 Topic 2: Real-Time Streaming RAG with Change Data Capture (CDC)

### Primary Interview Question
> **"In a high-throughput enterprise platform where documents are updated and deleted thousands of times per hour, how do you keep vector search synchronized with PostgreSQL without corrupting HNSW graphs or locking tables?"**

### Core Engineering Problem Solved
Batch re-indexing an entire vector database nightly is unviable when enterprise users expect real-time document searchability. However, updating an approximate nearest neighbor graph (like HNSW) synchronously on every database `INSERT` or `UPDATE` locks the primary database and degrades transactional write throughput.

#### The Real-Time Event-Driven Architecture:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph CDCPipeline["🔢 Real-Time Streaming Vector Sync via Change Data Capture (CDC)"]
        direction TB
        PG[("🗄️ PostgreSQL Primary Database")] -- "Transactional Write / Update / Delete" --> WAL["💾 PostgreSQL Write-Ahead Log (WAL)"]
        WAL --> Debezium["⚙️ Debezium CDC Connector"]
        Debezium -- "Emits Change Event {op: 'UPDATE', id: 101}" --> Kafka["⚙️ Apache Kafka Topic: doc-mutations"]
        Kafka --> Consumer["🤖 Async Worker Pool (Consumer Group)"]
        Consumer --> Chunker["🌳 Chunker: Split Updated Document AST"]
        Consumer --> Embedder["🔢 GPU Batched Embedding Generator"]
        Embedder --> Upsert["🗄️ Upsert New Chunk Vectors (HNSW Index)"]
        Upsert --> Tombstone["⚙️ Soft Delete Old Vectors: Set is_deleted = true in Metadata"]
    end
```

### Managing Document Deletions & HNSW Tombstones:
- **The Graph Problem:** Physically removing a node from an HNSW graph requires recalculating bidirectional entry points across multiple hierarchical layers, consuming high CPU cycles.
- **The Production Solution:** 
  1. We execute a **Soft Delete (Tombstoning)**: write an update setting `is_deleted = true` in the vector metadata.
  2. All search queries apply a **hard metadata pre-filter**: `Filter: is_deleted == false`.
  3. Scheduled off-peak compaction jobs rebuild and vacuum the physical graph index once the tombstone ratio exceeds 15%.

---

## 🧪 Topic 3: Executable Code & SQL Sandboxing Evals (`pass@k`)

### Primary Interview Question
> **"Why is LLM-as-a-judge fundamentally flawed for evaluating code generation and Text-to-SQL systems, and how do you design an automated execution evaluation harness in CI/CD?"**

### Core Engineering Problem Solved
Evaluating code synthesis (Python, TypeScript, SQL) using standard NLP metrics (BLEU, ROUGE) or LLM-as-a-judge fails completely:
- An LLM judge will easily hallucinate that a non-working Python script is syntactically valid.
- Two SQL queries can look completely different textually while producing identical database output tables. Conversely, a one-character typo in a SQL join clause destroys query results while scoring high on textual similarity.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph Sandbox["✅ Executable Sandbox Evaluation Pipeline (pass@k)"]
        direction TB
        Code["📄 Generated Code / SQL Snippet"] --> Static["🌳 Security Sanitizer & AST Static Analysis<br/>(Rejects forbidden syscalls, os.system, socket)"]
        Static --> MicroVM["📡 Ephemeral MicroVM Sandbox (gVisor / Docker)<br/>Limits: 512MB RAM, 1 vCPU, 2.0s Timeout, Network Disabled"]
        MicroVM --> TestHarness["⚙️ Inject Golden Test Harness (test_suite.py)"]
        TestHarness --> Execute{"⚙️ Run Assertions"}
        Execute -- "All Tests Pass" --> StatusPass["✅ Status: PASS (Increment c)"]
        Execute -- "Assertion Error / Timeout" --> StatusFail["⚙️ Status: FAIL (Capture Traceback)"]
        StatusPass & StatusFail --> Metric["✅ Compute Quantitative pass@k Metric Across N Samples"]
    end
```

### Understanding the Pass@K Metric:
```text
Pass@1 = (Number of Problems where the single generated solution passes all unit tests) / Total Problems
```
To calculate `Pass@k` where `k > 1` (e.g., generating `n = 10` candidate solutions and evaluating the probability that at least one candidate passes all unit tests):
```text
Pass@k = 1 - [ Combination(n - c, k) / Combination(n, k) ]
```
where `n` is total samples per problem, `c` is the number of passing solutions, and `k` is the evaluation budget.

---

## 🧬 Topic 4: Synthetic Data Generation Engines (Self-Instruct & Evol-Instruct)

### Primary Interview Question
> **"How do frontier AI teams generate high-quality fine-tuning datasets when human demonstration data is limited, and how do you prevent data contamination and model collapse?"**

### Core Engineering Problem Solved
Training domain-specific models requires tens of thousands of instruction-response pairs. Sourcing human domain experts (lawyers, doctors, security engineers) is financially prohibitive and slow.

#### The Synthetic Data Production Pipeline:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                        SYNTHETIC DATA PRODUCTION ENGINE                                │
└────────────────────────────────────────────────────────────────────────────────────────┘

[ Seed Human Examples (100 High-Quality Tasks) ]
      │
      ▼
[ Evol-Instruct Prompt Mutation Engine ]
      ├─ In-Depth Evolution: Add constraints, deepen reasoning, introduce edge cases
      ├─ In-Breadth Evolution: Mutate topic, domain, and entity contexts
      │
      ▼
[ Candidate Pool: 100,000 Generated Pairs ]
      │
      ▼
[ Rigorous Quality Filtering Pipeline ]
      ├─ 1. Programmatic Linters: Syntax checkers, JSON schema parsers, regex filters
      ├─ 2. Deduplication (MinHash LSH): Prune pairs with Jaccard similarity > 0.80
      ├─ 3. Reward Model / PRM Scoring: Reject outputs with score < 0.85
      ├─ 4. Contamination Checker: Verify zero n-gram overlap with production eval sets!
      │
      ▼
[ Curated Golden Fine-Tuning Dataset (15,000 High-Quality Pairs) ]
```

---

## 🏛️ Topic 5: Enterprise AI Gateway: Dynamic Model Routing Cascades & FinOps

### Primary Interview Question
> **"How do you design an Enterprise AI Gateway that slashes model operational costs by over 70% while guaranteeing enterprise SLAs, quota limits, and department chargebacks?"**

### Core Engineering Problem Solved
In an enterprise with 5,000 developers across multiple business units, sending all model requests to a frontier model (like GPT-4o or Claude 3.5 Sonnet) costs hundreds of thousands of dollars per month, even though 70% of requests are trivial lookups or simple formatting.

#### The Three-Tier Dynamic Gateway Routing Architecture:

```
Incoming Enterprise Request
      │
      ▼
[ Layer 1: Security & Identity ] ──► Validate JWT, enforce tenant quotas, redact PII
      │
      ▼
[ Layer 2: Fast Complexity Classifier ] (< 15ms Latency)
      │
      ├─ Tier 1: Low Complexity (Short FAQ, classification, extraction)
      │  └──► Route to Small Fast Model (Claude Haiku / GPT-4o-mini)
      │       Cost: $0.15 / 1M tokens | Latency: 250ms
      │
      ├─ Tier 2: Medium Complexity (Multi-document synthesis, complex RAG)
      │  └──► Route to Frontier Model (Claude Sonnet / GPT-4o)
      │       Cost: $3.00 / 1M tokens | Latency: 1.2s
      │
      └─ Tier 3: High Complexity (Formal logic, multi-step math, code refactoring)
         └──► Route to Extended Reasoning Model (OpenAI o1 / DeepSeek-R1)
              Cost: $15.00 / 1M tokens | Latency: 15s - 45s
```

### FinOps Quota Enforcement and Chargeback Engine:
- **Token-Bucket Reservation:** Before a request is forwarded upstream, the gateway reserves an estimated token budget from the client's balance.
- **Streaming Token Settlement:** As output tokens stream back through the gateway, actual token counts are recorded. Unused reserved tokens are refunded immediately.
- **Audit Logging & Showback:** Every transaction logs tenant ID, department code, model version, input/output tokens, and dollar cost into an analytical data warehouse (ClickHouse / Snowflake) for automated monthly internal chargebacks.

---

## 💻 Topic 6: Repository-Scale Code Intelligence (Tree-sitter AST vs. Flat Text)

### Primary Interview Question
> **"When building an AI code refactoring tool for a massive monorepo, why does naive flat-text RAG fail, and how do you use Abstract Syntax Trees (ASTs) to index codebase context?"**

### Core Engineering Problem Solved
Code is not linear prose; code is a **graph of symbols, scopes, and dependencies**:
- Naive chunking breaks functions in half at arbitrary line counts, separating function signatures from their bodies.
- A flat vector search for `"authenticate_user"` finds every file where the string occurs, but cannot tell the model which class defines the method, which interfaces it implements, or which controllers call it.

#### The AST-Based Code Indexing Architecture:

```
[ Source Code Repository ]
      │
      ▼
[ Tree-sitter AST Parser ] (Language-Aware Syntax Parser)
      │
      ├─ Extracts Semantic Nodes: Classes, Methods, Function Signatures, Imports
      ├─ Never splits a function across chunk boundaries!
      │
      ▼
[ Symbol Dependency Graph Construction ]
      ├─ Node: Function `verify_token()`
      ├─ Edges: [ Defined in `auth.py` ] ──Calls──► [ `decode_jwt()` in `crypto.py` ]
      │         ▲ Called by: [ `login_handler()` in `controller.py` ]
      │
      ▼
[ Context Hydration Engine ]
When a user asks to refactor `verify_token`:
The system traverses the symbol graph and injects the exact interface definitions of its callers and callees into the prompt context!
```

---

## ⚠️ Common Mistakes and Interview Anti-Patterns

1. **Relying Exclusively on LLM-as-a-Judge for Code and Math:**
   - *Inaccurate Statement:* "We evaluate our code-generation models by prompting GPT-4 to score code quality on a 1-to-5 scale."
   - *Correction:* LLM judges cannot execute code; they overlook subtle edge-case bugs, off-by-one errors, and syntax anomalies. Code and SQL systems must be evaluated using sandboxed automated unit test runners measuring `pass@k`.
2. **Ignoring Deletion Lifecycle in Vector Databases:**
   - *Inaccurate Statement:* "When a user deletes a file, we run a DELETE query on our vector database to instantly remove the vectors."
   - *Correction:* Vector index graphs like HNSW cannot perform fast real-time node deletions without expensive re-indexing. Production systems use metadata tombstoning (`is_deleted = true`) during queries and vacuum the graph asynchronously off-peak.
3. **Flat Text Chunking on Source Code:**
   - *Inaccurate Statement:* "We use recursive character chunking with 500-token windows to index our monorepo."
   - *Correction:* Character-based windowing slices functions in half and discards symbol relationships. Use language-specific AST parsers (like Tree-sitter) to ensure chunks strictly align with semantic function, class, and scope boundaries.
