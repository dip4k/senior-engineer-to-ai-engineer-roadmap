# Module 16: OpenTelemetry GenAI Semantic Conventions & Distributed Latency Decomposition

- **Track:** Domain 07: Evaluation, Observability, and Reliability
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 2.5 hours
- **Learning Priority:** P0 (Essential Foundation)
- **Depth Tier:** D4 (Internal Mechanics, Wire Protocols & Latency Profiling)
- **Interview Relevance:** Foundational (Universal across Platform, Systems, and Staff screens)
- **Prerequisites:** Distributed tracing concepts (W3C TraceContext, Spans, Context Propagation), Vector RAG pipelines, Autoregressive token decoding.
- **Authoritative Resources:**
  - *OpenTelemetry Community* — [Semantic Conventions for Generative AI Systems](https://opentelemetry.io/docs/specs/semconv/gen-ai/) (v1.27.0+, Verified: 2026-10-10)
  - *OpenTelemetry Specification* — [Distributed Tracing Span and Event Conventions](https://opentelemetry.io/docs/specs/otel/trace/api/) (Verified: 2026-10-10)
  - *Pope et al. (2022)* — [Efficiently Scaling Transformer Inference: Latency vs. Throughput Breakdown](https://arxiv.org/abs/2211.05102) (Verified: 2026-10-10)
  - *Kwon et al. (2023)* — [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180) (Verified: 2026-10-10)

---

### 1. Interview Question and Difficulty Tier

- **Primary Question:** *"Walk through the OpenTelemetry GenAI semantic conventions for tracing an enterprise agentic RAG pipeline. How do you instrument parent-child spans across retrieval, tool execution, and token streaming, and how do you diagnose a p99 latency regression decomposing TTFT vs TPOT?"*
- **Difficulty Tier:** Senior / Staff AI Engineer
- **Competencies Evaluated:** Distributed Tracing Architecture (W3C TraceContext), OpenTelemetry GenAI Semantic Conventions (`gen_ai.*`), Streaming Span Lifecycle, Latency Physics Decomposition (Prefill vs. Decode), Tail Latency Profiling (p95/p99), High-Throughput Tail-Based Sampling.

---

### 2. Interviewer's Intent

The interviewer wants to establish whether you possess production systems engineering competence in distributed AI observability or merely treat LLMs as black-box REST endpoints monitored by vendor SaaS tools:
- **What they are really testing:**
  1. Do you know the standard OpenTelemetry GenAI semantic conventions by heart (`gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.operation.name`), ensuring vendor neutrality across Datadog, Honeycomb, Dynatrace, and self-hosted Jaeger/ClickHouse?
  2. Can you design a clean parent-child span hierarchy that models the lifecycle of an agent turn, decoupling asynchronous retrieval, external tool RPCs, and token streaming?
  3. Do you understand the physical and hardware breakdown of LLM inference latency: **Time-to-First-Token (TTFT)** as compute-bound prompt prefill and queueing, versus **Time-per-Output-Token (TPOT)** as memory-bandwidth-bound autoregressive decoding?
  4. Can you systematically diagnose a p99 latency regression without guessing, isolating whether the bottleneck stems from prompt bloat, KV-cache thrashing, unindexed vector search, or external API timeouts?
- **Red Flags:** Treating an LLM call as a single un-annotated HTTP span; not knowing the distinction between TTFT and TPOT; logging raw prompts and completions without PII sanitization or tenant boundaries; proposing 100% trace capture in high-throughput production (causing network and storage collapse).
- **Green Flags:** Quoting official OTel GenAI attribute namespaces; capturing TTFT as an internal span event or server-timing attribute during streaming; formulating the latency decomposition equation `Total = TTFT + (Tokens - 1) × TPOT`; implementing tail-based sampling for cost-effective tracing; isolating queueing delay from GPU execution time.

---

### 3. Concise Spoken Answer (30–90 Seconds)

> "In production agentic RAG, we implement the vendor-neutral **OpenTelemetry GenAI Semantic Conventions** using a hierarchical span tree under W3C TraceContext propagation.
>
> The root span captures the user session or agent turn. Underneath, we instrument specialized child spans:
> 1. **Retrieval Spans:** Capturing embedding generation (`gen_ai.operation.name = 'embeddings'`) and vector database search (`db.system = 'qdrant'`, `db.vector.query.top_k = 10`), recording recall latency and candidate chunk counts.
> 2. **Tool Spans:** Tagged with `gen_ai.tool.name` and execution status, enforcing idempotency and capturing external RPC latencies.
> 3. **Inference Spans:** Tagged with `gen_ai.system`, `gen_ai.request.model`, and token usage attributes (`gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`). For streaming responses, the span measures total end-to-end duration while emitting a span event or recording `gen_ai.server.ttft` upon receiving the first Server-Sent Event (SSE) chunk.
>
> To diagnose a p99 latency regression, we decompose total inference latency into its two physical components:
> `Total Latency = TTFT + ((Output_Tokens - 1) × TPOT)`
>
> If **TTFT** is regressing at p99, the bottleneck is in the **compute-bound prefill phase** or scheduling queue: caused by prompt context bloat (e.g., retrieval returning oversized chunks), KV-cache allocation delays, or inference server queue saturation.
>
> If **TPOT** is regressing at p99, the bottleneck is in the **memory-bandwidth-bound decode phase**: caused by GPU memory bus contention under high concurrent batch sizes, or excessive sequence generation lengths. We isolate the root cause by correlating span attributes with token metrics and queue wait times."

---

### 4. Detailed First-Principles Explanation

#### 1. Why GenAI Systems Require Specialized Semantic Conventions
In standard web microservices, an HTTP RPC takes 20ms to 200ms, and its resource cost is roughly linear with request payload size.
In Generative AI pipelines, traditional APM breaks down:
- **Extreme Latency Asymmetry:** An inference call can take anywhere from 300ms to 45 seconds depending on generated token count and prompt size.
- **Dual-Phase Execution Physics:** A single request undergoes two radically different compute phases on hardware: prompt prefill (massively parallel matrix multiplication) and autoregressive decode (sequential memory-bandwidth-bound weight streaming).
- **Non-Deterministic Multi-Step Trajectories:** Agents execute iterative loops, calling tools, evaluating intermediate outputs, and branching dynamically based on model decisions.
- **Economic Dimensions:** Every span consumes variable financial cost directly tied to input and output token counts and tiered model pricing.

OpenTelemetry GenAI Semantic Conventions provide a standardized attribute taxonomy so that APM backends can analyze model routing, token economics, guardrail refusals, and tail latency across heterogeneous providers (OpenAI, Anthropic, Google Gemini, self-hosted vLLM/Triton) without vendor lock-in.

#### 2. Terminology Onboarding for Backend Engineers

```text
+-----------------------+-----------------------------+------------------------------------+
| GenAI Observability   | Traditional Backend Analogy | Where the Analogy Breaks Down      |
+-----------------------+-----------------------------+------------------------------------+
| Trace                 | Distributed RPC call graph  | Contains cyclic multi-turn agent   |
|                       | across microservices        | loops and non-deterministic paths  |
+-----------------------+-----------------------------+------------------------------------+
| Span                  | Single unit of work         | LLM spans stream partial tokens    |
|                       | (HTTP request, SQL query)   | over seconds; requires event hooks |
+-----------------------+-----------------------------+------------------------------------+
| TTFT                  | Time-to-First-Byte (TTFB)   | TTFB is network/disk bound; TTFT   |
| (Time-to-First-Token) | for web servers             | is bound by GPU prompt FLOPs +     |
|                       |                             | KV-cache allocation queueing       |
+-----------------------+-----------------------------+------------------------------------+
| TPOT                  | Network packet streaming    | Network streaming is I/O bound;    |
| (Time-per-Output-     | throughput (bytes/sec)      | TPOT is bound by GPU HBM memory    |
| Token)                |                             | bandwidth reading all model weights|
+-----------------------+-----------------------------+------------------------------------+
| Inter-Token Latency   | Packet jitter               | Dictates interactive conversational|
| (ITL)                 |                             | smoothness; human-perceptible pause|
+-----------------------+-----------------------------+------------------------------------+
```

#### 3. When to Use vs. When NOT to Use Full Tracing
- **Always Instrument:** Span boundaries, durations, model identifiers, token usage counts (`input_tokens`, `output_tokens`), tool names, error statuses, and decomposed latency markers (TTFT, TPOT).
- **When NOT to Capture Payloads (Prompts / Completions):**
  - High-throughput production environments handling regulated PII, HIPAA medical records, or PCI-DSS financial data.
  - Payloads must be scrubbed, hashed, or sampled via explicit opt-in debug flags. Capturing full text in every span inflates telemetry storage costs by 10x to 50x.

---

### 5. Internal Mechanics and Architecture

#### 1. OpenTelemetry GenAI Attribute Catalog
The OpenTelemetry specification defines standardized namespaces for GenAI spans. All enterprise GenAI spans should adhere to these key attributes:

```text
ATTRIBUTE NAME                  TYPE     DESCRIPTION / EXAMPLE VALUES
-------------------------------------------------------------------------------------------------
gen_ai.system                   string   Provider or framework: "openai", "anthropic", "vllm", "vertexai"
gen_ai.request.model            string   Requested model: "gpt-4o", "claude-3-5-sonnet", "llama-3-70b"
gen_ai.response.model           string   Actual served model (e.g. pinned snapshot version)
gen_ai.operation.name           string   Operation type: "chat", "text_completion", "embeddings"
gen_ai.request.temperature      float    Sampling temperature (e.g. 0.2)
gen_ai.request.top_p            float    Nucleus sampling probability (e.g. 0.95)
gen_ai.request.max_tokens       int      Maximum output token limit configured
gen_ai.usage.input_tokens       int      Count of tokens in prompt / context
gen_ai.usage.output_tokens      int      Count of tokens generated in completion
gen_ai.response.finish_reasons  string[] Array of termination reasons: ["stop"], ["length"], ["tool_calls"]
gen_ai.server.ttft_ms           float    Time to first token in milliseconds (streaming operations)
gen_ai.server.tpot_ms           float    Mean time per output token in milliseconds
gen_ai.tool.name                string   Tool name executed (for tool spans): "execute_sql", "fetch_kyc"
gen_ai.tool.call_id             string   Unique tool call invocation ID matching LLM tool request
```

#### 2. Span Hierarchy and Context Propagation
Every agentic RAG transaction is modeled as a directed acyclic graph (DAG) of spans linked by W3C `traceparent` headers (`version-trace_id-parent_id-trace_flags`):

```text
[Root Span] agent.workflow (Session / User Turn)
 │
 ├── [Child Span 1] agent.plan (Decomposition & query rewriting)
 │
 ├── [Child Span 2] retrieval.hybrid (Sparse + Dense RAG)
 │    ├── [Sub-Span 2.1] gen_ai.embeddings (Vectorization of search query)
 │    ├── [Sub-Span 2.2] db.vector.search (Qdrant / Pinecone HNSW query)
 │    └── [Sub-Span 2.3] rerank.cross_encoder (Reciprocal Rank Fusion / Scoring)
 │
 ├── [Child Span 3] gen_ai.chat (LLM Reasoning & Tool Call Decision)
 │    └── [Span Event] gen_ai.content.prompt (Optional sanitized prompt snapshot)
 │    └── [Span Event] gen_ai.first_token (Emitted at TTFT arrival)
 │
 ├── [Child Span 4] tool.execution (Deterministic Function Execution)
 │    └── [Sub-Span 4.1] db.sql.query (PostgreSQL transaction / Policy check)
 │
 └── [Child Span 5] gen_ai.chat (Final Synthesis with Tool Output Context)
      └── [Span Event] gen_ai.first_token (Emitted at TTFT arrival)
```

#### 3. Mathematical Latency Decomposition

The total latency of an LLM generation call `T_total` is mathematically defined as:

```text
T_total = TTFT + Sum_{i=2}^{N} (ITL_i)
        = TTFT + (N_output - 1) × TPOT
```

Where:
- `TTFT` (Time-to-First-Token): Elapsed time from request dispatch to the arrival of the first output token.
- `ITL_i` (Inter-Token Latency): Time elapsed between token `i-1` and token `i`.
- `TPOT` (Time-per-Output-Token): Arithmetic mean of inter-token latencies:
  `TPOT = (T_total - TTFT) / (N_output - 1)` for `N_output > 1`.
- `N_output`: Total number of output tokens generated.

#### First-Principles Latency Breakdown: Prefill vs. Decode Physics

```text
1. Prompt Prefill Phase (Dominates TTFT):
   - All input tokens (N_input) are processed concurrently in parallel.
   - Attention computation scales quadratically with sequence length: O(N_input^2).
   - Compute intensity is HIGH: GEMM operations fully utilize GPU Tensor Cores.
   - TTFT Physics:
     TTFT = Queue_Delay + (2 × Num_Params × N_input) / Peak_FLOPs + Memory_Allocation_Time

2. Autoregressive Decode Phase (Dominates TPOT):
   - Output tokens (N_output) are generated strictly sequentially, one by one.
   - In each step, the entire model weight matrix (e.g. 140 GB for 70B FP16) must be
     transferred from GPU High-Bandwidth Memory (HBM) to on-chip SRAM to generate 1 token.
   - Compute intensity is LOW (~1 FLOP per byte transferred): strictly MEMORY-BANDWIDTH BOUND.
   - TPOT Physics:
     TPOT ≈ Model_Weights_Bytes / GPU_Memory_Bandwidth + Inter_GPU_Communication_Latency
```

---

### 6. Diagram: Enterprise Agentic RAG Trace Waterfall

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph TraceTree ["⚙️ Distributed Trace: agent_turn_9a4f (Total: 2,450ms)"]
        direction TB

        ROOT["📦 agent.turn #91;Session: user_104#93; (0ms - 2450ms)"]

        subgraph S1 ["🔍 1. Retrieval Pipeline (0ms - 320ms)"]
            EMB["🔍 gen_ai.embeddings (15ms - 65ms)<br/>model: text-embedding-3-large | 45 tokens"]
            VEC["🗄️ db.vector.search (68ms - 240ms)<br/>db.system: qdrant | k: 10 | HNSW"]
            RRF["⚖️ rag.rerank (242ms - 315ms)<br/>RRF top 3 selected"]
            EMB --> VEC --> RRF
        end

        subgraph S2 ["🧠 2. Reasoner LLM Call (325ms - 1520ms)"]
            LLM1["🧠 gen_ai.chat #91;Tool Calling#93; (325ms - 1520ms)<br/>model: gpt-4o | tokens: 1,420in / 85out"]
            TTFT1["⚡ TTFT Event: 410ms (Queue: 35ms + Prefill: 375ms)"]
            TPOT1["⚙️ TPOT: 13.2ms/token (Decode: 1,110ms for 84 tokens)"]
            LLM1 -.-> TTFT1
            LLM1 -.-> TPOT1
        end

        subgraph S3 ["🛠️ 3. Deterministic Tool Execution (1525ms - 1710ms)"]
            TOOL["🛠️ tool.execute #91;portfolio_db_query#93; (1525ms - 1710ms)<br/>status: OK | duration: 185ms"]
        end

        subgraph S4 ["🧠 4. Final Synthesis LLM Call (1715ms - 2445ms)"]
            LLM2["📝 gen_ai.chat #91;Streaming Synthesis#93; (1715ms - 2445ms)<br/>model: gpt-4o | tokens: 2,150in / 120out"]
            TTFT2["⚡ TTFT Event: 380ms (Queue: 10ms + Prefill: 370ms)"]
            TPOT2["⚙️ TPOT: 2.9ms/token (Decode: 350ms for 119 tokens)"]
            LLM2 -.-> TTFT2
            LLM2 -.-> TPOT2
        end

        ROOT --> S1
        S1 -->|"320ms"| S2
        S2 -->|"1520ms"| S3
        S3 -->|"1710ms"| S4
    end

    style TraceTree fill:#f8f9fa,stroke:#343a40,color:#212529
    style S1 fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style S2 fill:#fff3e0,stroke:#e65100,color:#bf360c
    style S3 fill:#f3e5f5,stroke:#6a1b9a,color:#4a148c
    style S4 fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style TTFT1 fill:#ffebee,stroke:#c62828,color:#b71c1c
    style TPOT1 fill:#fff8e1,stroke:#f57f17,color:#e65100
    style TTFT2 fill:#ffebee,stroke:#c62828,color:#b71c1c
    style TPOT2 fill:#fff8e1,stroke:#f57f17,color:#e65100
```

#### Diagram Walkthrough
The trace waterfall illustrates a single agent turn executing an enterprise financial query. The root span (`agent.turn`) spawns three sequential execution blocks: retrieval (embedding, vector search, reranking taking 320ms), initial reasoning and tool selection (taking 1,195ms where TTFT is 410ms and TPOT is 13.2ms/token), deterministic SQL tool execution (taking 185ms), and final streaming synthesis (taking 730ms). Every child span records exact start/end offsets, allowing instant visual isolation of latency drivers.

---

### 7. Concrete Worked Example: Wealth Management Advisory Agent

#### Domain Setting & Input Payload
A private wealth client queries: *"Review my municipal bond holdings in California and compute my after-tax yield compared to Treasury bills."*
- **Tenant:** `wealth_corp_tier1`
- **User ID:** `user_wm_8831`
- **Context Size:** 12 client portfolio records + 4 tax regulatory documents (1,850 tokens).

#### Step-by-Step Distributed Trace Generation

```json
{
  "trace_id": "4bfb1a23c038d0cced7358dac34d48b4",
  "spans": [
    {
      "span_id": "0000000000000001",
      "parent_span_id": null,
      "name": "agent.workflow",
      "start_time_unix_nano": 1728560000000000000,
      "end_time_unix_nano": 1728560002150000000,
      "attributes": {
        "gen_ai.system": "agent_forge",
        "session.id": "sess_wm_8831",
        "tenant.id": "wealth_corp_tier1"
      }
    },
    {
      "span_id": "0000000000000002",
      "parent_span_id": "0000000000000001",
      "name": "retrieval.vector_search",
      "start_time_unix_nano": 1728560000010000000,
      "end_time_unix_nano": 1728560000185000000,
      "attributes": {
        "db.system": "qdrant",
        "db.collection.name": "wealth_tax_rules",
        "db.vector.top_k": 5,
        "db.vector.similarity_metric": "cosine",
        "retrieval.documents_returned": 4
      }
    },
    {
      "span_id": "0000000000000003",
      "parent_span_id": "0000000000000001",
      "name": "gen_ai.chat",
      "start_time_unix_nano": 1728560000190000000,
      "end_time_unix_nano": 1728560001890000000,
      "attributes": {
        "gen_ai.system": "openai",
        "gen_ai.operation.name": "chat",
        "gen_ai.request.model": "gpt-4o",
        "gen_ai.response.model": "gpt-4o-2024-08-06",
        "gen_ai.request.temperature": 0.0,
        "gen_ai.request.max_tokens": 512,
        "gen_ai.usage.input_tokens": 1940,
        "gen_ai.usage.output_tokens": 88,
        "gen_ai.response.finish_reasons": ["tool_calls"],
        "gen_ai.server.ttft_ms": 320.4,
        "gen_ai.server.tpot_ms": 15.68
      },
      "events": [
        {
          "name": "gen_ai.first_token",
          "time_unix_nano": 1728560000510400000,
          "attributes": {
            "first_token.latency_ms": 320.4
          }
        }
      ]
    },
    {
      "span_id": "0000000000000004",
      "parent_span_id": "0000000000000001",
      "name": "tool.execution",
      "start_time_unix_nano": 1728560001895000000,
      "end_time_unix_nano": 1728560002145000000,
      "attributes": {
        "gen_ai.tool.name": "calculate_after_tax_yield",
        "gen_ai.tool.call_id": "call_muni_991",
        "tool.status": "success",
        "tool.duration_ms": 250.0
      }
    }
  ]
}
```

#### Latency Verification
- **Total Span Duration:** `1728560001890000000 - 1728560000190000000 = 1,700,000,000 ns = 1,700 ms`.
- **Recorded TTFT:** `320.4 ms`.
- **Decode Time:** `1,700 ms - 320.4 ms = 1,379.6 ms`.
- **Tokens Generated After First:** `88 - 1 = 87 tokens`.
- **Computed TPOT:** `1,379.6 ms / 87 tokens = 15.85 ms/token` (closely matching recorded average of 15.68 ms).

---

### 8. Alternatives and Trade-Offs

| Observability Approach | Standardization & Portability | Performance & Streaming Overhead | Operational Ingestion Cost | Deep Latency Breakdown (TTFT/TPOT) | PII & Governance Control |
|---|---|---|---|---|---|
| **OpenTelemetry GenAI Conventions (Recommended)** | **Industry Standard** (W3C, CNCF, zero vendor lock-in; works with any APM) | **Low** (Decoupled async span exporters, single TTFT event per stream) | **Tunable** via head/tail sampling; metadata only without full payloads | **Native** (First-class support via semantic attributes and events) | **High** (Standard collector processors redact/hash attributes before export) |
| **Vendor Proprietary SDKs (LangSmith, Phoenix, Arize)** | **Proprietary Lock-In** (Coupled to specific SaaS vendor schema) | **Moderate** (Synchronous hooks and automatic payload capture add 10–30ms) | **High** (Captures 100% of payloads by default; expensive SaaS storage) | **Vendor-Dependent** (Usually computed server-side in vendor UI) | **Moderate** (Requires trusting third-party SaaS cloud with raw data) |
| **Raw JSON Logging to Elasticsearch / CloudWatch** | **Custom / Unstandardized** (Requires ad-hoc log parsing and grok filters) | **Low** (Standard async file/stdout logging) | **Very High** (Massive index volume; search queries on JSON logs are slow) | **Poor** (Hard to reconstruct parent-child streaming waterfalls without trace context) | **Poor** (High risk of unredacted developer logging leaking PII to logs) |
| **Black-Box Gateway Proxy Tracing (Envoy / Kong)** | **Standard HTTP Only** (Treats LLM call as opaque HTTP payload) | **Near Zero** (Executed at proxy layer) | **Low** | **Zero** (Cannot introspect token counts, TTFT, or tool calls inside streaming SSE) | **Low** (Blind to internal agent loop semantics) |

---

### 9. Common Misconceptions

#### Misconception 1: "Decomposing TTFT and TPOT is over-engineering; total latency tells us everything."
- **❌ Inaccurate Candidate Statement:** *"We just monitor the p99 of the total HTTP response duration. If the duration exceeds 5 seconds, our alert fires."*
- **⚠️ Why It Is Technically Inaccurate:** Total latency conflates two opposing hardware realities. An inference call that takes 5 seconds could be: (A) A 4,000-token prompt that waited 4.5 seconds in a GPU prefill queue followed by generating 10 tokens (TTFT issue), or (B) A 20-token prompt that started generating tokens in 150ms but rambled into a 1,200-token hallucination loop at 25ms/token (TPOT issue). Alerting only on total duration leaves engineers blind to whether to optimize retrieval context size or enforce generation token limits.
- **✅ Technically Rigorous Delivery:** *"Total latency hides whether performance is compute-bound during prefill or memory-bandwidth-bound during decode. We isolate TTFT to monitor prompt token sizing, retrieval chunk bloat, and engine scheduling queues, while monitoring TPOT to detect GPU memory-bus saturation, concurrent batch thrashing, and token generation creep."*

#### Misconception 2: "We must emit an OpenTelemetry span for every streamed token chunk."
- **❌ Inaccurate Candidate Statement:** *"To get complete visibility into streaming, our client loop opens and ends a child span for every incoming token chunk."*
- **⚠️ Why It Is Technically Inaccurate:** Emitting a span per token generates hundreds of spans per second per user. For an agent generating 500 tokens across 1,000 concurrent users, this forces the telemetry agent to serialize, buffer, and export 500,000 spans every second. The CPU overhead of telemetry serialization causes severe client-side thread starvation and inter-token jitter, degrading user experience.
- **✅ Technically Rigorous Delivery:** *"We maintain a single parent inference span for the entire generation lifecycle. We capture TTFT by emitting a lightweight internal Span Event on the arrival of chunk index zero, and calculate aggregate TPOT on span termination by dividing remaining duration by total generated tokens. This provides granular latency metrics with zero streaming overhead."*

#### Misconception 3: "A p99 tail latency spike always indicates that the LLM provider API is slow."
- **❌ Inaccurate Candidate Statement:** *"When p99 latency spiked from 1.2s to 6.8s, it was an upstream OpenAI / Anthropic outage."*
- **⚠️ Why It Is Technically Inaccurate:** In over 60% of enterprise RAG latency incidents, the root cause is upstream of the LLM: (1) Vector database HNSW graph degradation searching millions of un-indexed tenant filters, (2) Hybrid search RRF rerankers computing cross-encoder scores on unbatched CPU pools, or (3) External tool timeouts (e.g. slow CRM REST APIs). Without distributed parent-child spans, teams default to blaming model providers.
- **✅ Technically Rigorous Delivery:** *"Distributed tracing breaks down the critical path. Before blaming model providers, our traces verify whether the delta occurred in retrieval, tool execution, or inference. Even within the inference span, we isolate whether TTFT grew due to a 3x surge in retrieved context tokens or whether provider queueing actually degraded."*

#### Misconception 4: "We should log 100% of user prompts and model completions into trace attributes."
- **❌ Inaccurate Candidate Statement:** *"We attach the full prompt string and complete response text to the `gen_ai.prompt` and `gen_ai.completion` span attributes for every production call so we can debug any issue."*
- **⚠️ Why It Is Technically Inaccurate:** Capturing raw prompts and completions in all production traces violates data privacy regulations (GDPR Article 25, HIPAA, CCPA), as prompts often contain customer PII, API tokens, or proprietary financial records. Furthermore, storing multi-kilobyte text blobs across millions of spans explodes telemetry network bandwidth and storage costs.
- **✅ Technically Rigorous Delivery:** *"In production, we treat prompts and completions as sensitive payloads. Spans record token counts, models, and execution metadata by default. Full payloads are passed through an automated PII redaction and token hashing pipeline, or captured only on a minute sample of traces (e.g. 0.1%) or explicitly flagged debug sessions with audit approval."*

---

### 10. Failure Modes and Debugging Approach

#### 1. Comprehensive Failure Taxonomy

```text
FAILURE MODE                PRIMARY SYMPTOM                  ROOT CAUSE ARCHITECTURE
-------------------------------------------------------------------------------------------------
1. Prefill Queue Delay      Spiking p99 TTFT                 Serving engine (vLLM/Triton) has exhausted
                            (TPOT remains stable)            KV-cache memory blocks; incoming requests queue
                                                             waiting for active sequences to complete.

2. Quadratic Context Bloat  Spiking TTFT across all spans;   Retrieval returned 20 chunks instead of 5,
                            increased input_tokens           pushing prompt length from 2k to 16k tokens;
                                                             attention prefill compute scales quadratically.

3. GPU Memory Contention    Spiking p99 TPOT                 High concurrency on multi-tenant GPU server;
                            (TTFT remains stable)            memory bus saturated loading model weights
                                                             for divergent batch sequences.

4. HNSW Retrieval Stall     Retrieval child span             Vector DB lacks composite metadata index;
                            dominates total trace (>80%)     query performs brute-force vector scan across
                                                             large multi-tenant partition.

5. Tool Timeout Cascade     Tool execution span hits         External REST dependency / SQL query stalled;
                            hard timeout (e.g. 10s)          agent orchestrator lacked circuit breaker
                                                             or adaptive timeout budgeting.

6. Telemetry Dropping       Missing traces during traffic    OTel Collector memory buffer saturated;
                            surges (drop counter spikes)     asynchronous batch queue dropped spans due
                                                             to downstream APM backend backpressure.
```

#### 2. The 15-Minute Diagnostic Playbook for p99 Latency Regressions

```text
+---------------------------------------------------------------------------------------+
|                 15-MINUTE ENTERPRISE TRACE DIAGNOSTIC PLAYBOOK                         |
+---------------------------------------------------------------------------------------+
| T+00:00 - T+03:00  | STEP 1: ISOLATE THE FAILING SPAN IN THE WATERFALL                |
|                    | - Query APM for p99 trace waterfalls filtered by service name.   |
|                    | - Identify which child span duration accounts for >60% of delta: |
|                    |   A) retrieval.*  --> Proceed to Step 4 (Vector DB / Reranker).  |
|                    |   B) tool.*       --> Proceed to Step 5 (Tool / Dependency).     |
|                    |   C) gen_ai.chat  --> Proceed to Step 2 (LLM Latency Split).     |
+--------------------+------------------------------------------------------------------+
| T+03:00 - T+06:00  | STEP 2: DECOMPOSE INFERENCE INTO TTFT VS TPOT                     |
|                    | - Inspect `gen_ai.server.ttft_ms` vs `gen_ai.server.tpot_ms`:    |
|                    |   - If TTFT spiked: Prompt prefill or scheduling queue bottleneck.|
|                    |   - If TPOT spiked: Generation runaway or GPU memory bottleneck. |
+--------------------+------------------------------------------------------------------+
| T+06:00 - T+09:00  | STEP 3A: DIAGNOSE TTFT REGRESSION                                |
|                    | - Check `gen_ai.usage.input_tokens`: Did prompt token count grow?|
|                    |   - YES: Check retrieval chunk count; rollback prompt template.  |
|                    |   - NO: Check serving engine queue metrics (`vllm:num_requests_  |
|                    |     waiting`). Scale up inference replicas or enable prefix cache.|
+--------------------+------------------------------------------------------------------+
| T+09:00 - T+12:00  | STEP 3B: DIAGNOSE TPOT REGRESSION                                |
|                    | - Check `gen_ai.usage.output_tokens`: Are responses rambling?     |
|                    |   - YES: Model looping due to missing stop token or high temp.   |
|                    |   - NO: GPU memory-bandwidth saturation. Check GPU utilization   |
|                    |     (`nvidia-smi dmon`); reduce max concurrent batch size.    |
+--------------------+------------------------------------------------------------------+
| T+12:00 - T+15:00  | STEP 4 & 5: MITIGATE AND RECOVER                                 |
|                    | - Vector DB: Flush stale connections; enable HNSW payload index. |
|                    | - Tool: Trip circuit breaker; return graceful fallback response. |
|                    | - Enforce token budget clamp: Set hard `max_tokens = 512`.       |
+---------------------------------------------------------------------------------------+
```

---

### 11. Security and Production Considerations

#### 1. Adversarial Threats in GenAI Telemetry
- **Prompt Injection via Span Poisoning:** Attackers submit crafted inputs containing malicious script tags or command escapes (e.g., `<script>alert(1)</script>` or log4j-style syntax) designed to execute within internal APM dashboards (Datadog, Jaeger, Grafana). All string attributes must be HTML-escaped and sanitized before ingestion.
- **PII and Secret Ingestion:** Users frequently paste Social Security Numbers, credit cards, or internal API bearer tokens into prompts. If traces capture unredacted strings, the APM platform becomes an unencrypted, high-risk data store violating compliance mandates. Enterprise OTel Collectors must implement regex-based redaction processors (`transformprocessor` / `redactionprocessor`).

#### 2. Tenant Isolation in Distributed Traces
In multi-tenant SaaS architectures, every trace must enforce strict tenant boundaries:
- Spans must include `tenant.id` as a high-cardinality indexed attribute.
- APM backend query filters must enforce tenant isolation, ensuring a developer from Organization A cannot view trace waterfalls containing sensitive business logic from Organization B.

#### 3. High-Throughput Tail-Based Sampling
Capturing 100% of traces in an enterprise processing 10,000 requests per second will generate tens of gigabytes of telemetry per hour, overwhelming network and APM budgets.
- **Head-Based Sampling (Naive):** Decides whether to sample at the root span start (e.g., random 5%). **Fatal flaw:** You drop 95% of slow p99 outliers and 95% of errors.
- **Tail-Based Sampling (Production Standard):** Telemetry collectors buffer spans in memory for the duration of the trace. The sampling decision is evaluated **after the trace completes**:
  - Sample 100% of traces with `status.code == ERROR`.
  - Sample 100% of traces where `duration > 2,000ms` (capturing all p99 outliers).
  - Sample 100% of traces where `gen_ai.response.finish_reasons == 'content_filter'`.
  - Sample 1% of normal, healthy p50 traces (`duration < 1,000ms`).
  This cuts telemetry ingestion costs by over 90% while retaining 100% of diagnostic value.

---

### 12. Evaluation Criteria and Relevant Metrics

| Metric | Target Threshold | Measuring Instrument | Operational Significance |
|---|---|---|---|
| **TTFT (p95 / p99)** | `< 600ms` / `< 1,200ms` | OTel `gen_ai.server.ttft_ms` | Direct measure of perceived responsiveness and queue depth. |
| **TPOT (p95 / p99)** | `< 25ms` / `< 45ms` per token | Computed from span duration & output tokens | Measures conversational streaming reading speed (approx. 25-40 tokens/s). |
| **Inter-Token Latency (ITL) Jitter** | `< 10ms` standard deviation | Client-side chunk arrival timestamps | Measures streaming smoothness; prevents jarring "burst-freeze" reading experience. |
| **Retrieval Span Duration (p95)** | `< 150ms` | Child span `retrieval.*` | Guarantees vector search does not consume more than 20% of latency budget. |
| **Tool Execution Duration (p95)**| `< 250ms` | Child span `tool.*` | Identifies slow microservice dependencies and unindexed SQL lookups. |
| **Token Cost Attribution** | 100% attributed per tenant | Sum of `gen_ai.usage.*` multiplied by pricing tier | Financial chargeback and gross margin reconciliation. |
| **Trace Drop Rate** | `< 0.001%` | OTel Collector `otelcol_processor_dropped_spans` | Proves observability pipeline stability under sudden traffic spikes. |

---

### 13. Progressively Harder Follow-Up Questions

#### Question 1 (Streaming Instrumentation): *"How do you accurately measure TTFT in a Server-Sent Events (SSE) streaming HTTP response without introducing thread locks or client latency?"*
- **Interviewer's Focus:** Understanding asynchronous streaming span lifecycles and non-blocking metric recording.
- **Model Answer:** *"In an asynchronous SSE pipeline, the client or gateway opens an OpenTelemetry span when the HTTP request is dispatched. Rather than ending the span or holding locks, we attach an asynchronous chunk listener to the streaming iterator. When the first chunk containing token content arrives (chunk index 0), we record the high-resolution timestamp (`time.perf_counter_ns()`), compute `TTFT = timestamp - span_start`, and record it as both a Span Event (`gen_ai.first_token`) and a span attribute (`gen_ai.server.ttft_ms`). Subsequent chunks simply increment a local integer token counter. When the stream emits `[DONE]` or closes, the iterator finalizes the span, attaches `gen_ai.usage.output_tokens`, and calculates `TPOT = (stream_end - first_token_time) / (token_count - 1)`. This introduces zero thread locking and sub-microsecond CPU overhead."*
- **Scoring Rubric:**
  - *Weak Answer:* Suggests opening and closing spans for every streamed chunk, or waiting until the entire stream completes before calculating any timing.
  - *Good Answer:* Identifies that TTFT must be captured at the arrival of the first SSE chunk using a span event or attribute without blocking the stream.
  - *Bar-Raiser Answer:* Details high-resolution monotonic timestamps, event emission, token counter accumulation without memory allocation, and exact mathematical calculation of TPOT from remaining stream duration.

#### Question 2 (High-Throughput Scale): *"At 20,000 requests per second across an enterprise agent fleet, standard tracing will saturate your network and bankrupt your APM budget. How do you architect a scalable telemetry collection pipeline?"*
- **Interviewer's Focus:** High-throughput telemetry engineering, collector topologies, and tail-based sampling.
- **Model Answer:** *"At 20k RPS, generating 5 spans per request yields 100,000 spans/sec. We solve this via a tiered OpenTelemetry Collector architecture:
  1. **Node-Local Collectors (DaemonSet / Sidecar):** Applications export spans over gRPC to local sidecars via non-blocking in-memory ring buffers. If the buffer fills, spans are dropped gracefully without stalling business traffic.
  2. **Load-Balancing Collector Layer:** Local sidecars route spans to a dedicated collector cluster using a consistent-hashing trace ID exporter, ensuring all spans for a specific `trace_id` land on the same collector instance.
  3. **Tail-Based Sampling Processor:** The collector cluster buffers completed traces in memory for 5 seconds. It evaluates a sampling policy: 100% of HTTP 5xx or LLM errors, 100% of p99 latency outliers (>2,000ms), 100% of tool failures, and 0.5% of uniform healthy traces.
  4. **Payload Stripping:** Prompts and completions are dropped by default; only metadata and token counts are forwarded to the storage backend (ClickHouse or Jaeger), reducing telemetry bandwidth by over 92%."*
- **Scoring Rubric:**
  - *Weak Answer:* Proposes random 1% head-based sampling or writing all traces to Elasticsearch.
  - *Good Answer:* Mentions tail-based sampling to retain errors and high-latency traces while dropping healthy ones.
  - *Bar-Raiser Answer:* Explains the complete end-to-end architecture: sidecar collectors, consistent trace-id routing across collector clusters, in-memory buffering windows, and automated payload stripping.

#### Question 3 (Asynchronous Agent Chains): *"How do you maintain distributed trace context across multi-agent workflows that communicate asynchronously through message brokers like Kafka, RabbitMQ, or AWS SQS?"*
- **Interviewer's Focus:** W3C TraceContext propagation across asynchronous messaging boundaries.
- **Model Answer:** *"When an agent publishes a task to a message broker, it must not allow trace context to terminate. We use the W3C TraceContext specification (`traceparent` and `tracestate`).
  Before publishing, the producer injects its current span context into the message headers or metadata record using the OpenTelemetry `inject()` propagator: `traceparent: 00-{trace_id}-{span_id}-{trace_flags}`.
  When the downstream worker agent consumes the message, it extracts the header using `extract()` and initializes the consumer span with the extracted context as its **Parent Context** or as a **Span Link**.
  If the downstream agent is executing a decoupled background task where the parent is not waiting for a response, we use a **Span Link** rather than a direct parent-child relationship. This avoids distorting parent span duration while maintaining bidirectional causal graph navigation in the APM UI."*
- **Scoring Rubric:**
  - *Weak Answer:* Assumes tracing works automatically or generates a new trace ID on every message consumption.
  - *Good Answer:* Explains injecting W3C headers into Kafka/SQS metadata and extracting them in consumer workers.
  - *Bar-Raiser Answer:* Distinguishes between synchronous parent-child spans and asynchronous Span Links to prevent parent duration skew, demonstrating deep distributed systems expertise.

#### Question 4 (Financial Attribution): *"How do you construct a real-time dollar cost attribution engine using OpenTelemetry GenAI spans across multiple foundation model providers with tiered pricing models?"*
- **Interviewer's Focus:** FinOps, token economics, and telemetry-driven cost accounting.
- **Model Answer:** *"Foundation model providers bill on asymmetric rates per 1,000 or 1,000,000 tokens (e.g., GPT-4o at $2.50/M input tokens and $10.00/M output tokens; Claude 3.5 Sonnet at $3.00/M input and $15.00/M output; prompt caching read tokens at $0.30/M).
  We build a real-time FinOps pipeline by feeding the OpenTelemetry span stream into an event streaming processor (Kafka + Flink, or ClickHouse materialized views):
  1. The processor extracts `tenant.id`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, and cache attributes (`gen_ai.usage.cache_read_input_tokens`).
  2. It joins these attributes with a dynamic model rate card table maintained in Redis.
  3. The formula:
     `Cost = (Input_Tokens × Rate_Input) + (Output_Tokens × Rate_Output) + (Cache_Read_Tokens × Rate_Cache_Read)`
  4. The calculated dollar cost is emitted as a new metric (`gen_ai.cost.dollars`) tagged by tenant, department, and application name, powering real-time billing alerts and hard tenant quota enforcement."*
- **Scoring Rubric:**
  - *Weak Answer:* Suggests downloading monthly billing CSVs from OpenAI or multiplying total tokens by a single flat dollar rate.
  - *Good Answer:* Recognizes input vs output token cost differences and shows how to join span attributes with provider rate cards.
  - *Bar-Raiser Answer:* Accounts for prompt cache hit discounts, streaming stream processors (Flink/ClickHouse), and publishing real-time dollar metrics for automated tenant rate limiting.

#### Question 5 (Advanced Inference Hardware): *"How do Speculative Decoding and Prompt Prefix Caching alter the mathematical relationship between TTFT, TPOT, and GPU hardware utilization in your telemetry?"*
- **Interviewer's Focus:** Frontier inference optimization physics and their direct observability footprint.
- **Model Answer:** *"Both optimizations fundamentally alter standard latency physics:
  1. **Prompt Prefix Caching (e.g., vLLM / Claude Prompt Caching):** When a user query matches a previously computed system prompt or document prefix in the KV cache, the engine bypasses prompt prefill computation. In telemetry, this causes **TTFT to plummet by 80–90%** (collapsing from 800ms to 80ms) and GPU FLOP utilization drops to near zero for that phase. We observe this via `gen_ai.usage.cache_read_input_tokens > 0`.
  2. **Speculative Decoding:** A small draft model generates `K` candidate tokens quickly (low TPOT), and the large target model verifies all `K` tokens in a single parallel forward pass. If the draft tokens are accepted, **effective TPOT drops dramatically** (e.g., from 30ms/token down to 10ms/token). However, if the draft model has low acceptance rates (e.g., creative writing or complex code), verification fails, causing speculative rollbacks. In telemetry, this appears as fluctuating TPOT and increased GPU compute utilization without corresponding token yield. We track this by recording `speculative.acceptance_rate` on inference spans."*
- **Scoring Rubric:**
  - *Weak Answer:* Treats speculative decoding and prefix caching as generic performance buzzwords without linking them to metrics.
  - *Good Answer:* Explains that prefix caching drops TTFT by skipping prefill, while speculative decoding reduces TPOT during decode.
  - *Bar-Raiser Answer:* Formulates the exact mechanical impact on KV-cache reuse, draft acceptance rates, GPU FLOP vs memory bandwidth shifts, and specifies the telemetry attributes required to monitor them.

---

### 14. Practical Exercise: Zero-Dependency OpenTelemetry GenAI Tracer & Latency Profiler

#### Problem Scenario
Build an enterprise OpenTelemetry-compliant GenAI Tracer and Latency Profiler in pure Python (standard library only). The implementation must:
1. Model parent-child distributed spans with W3C TraceContext identifiers (`trace_id`, `span_id`, `parent_span_id`).
2. Support standard OpenTelemetry GenAI attributes (`gen_ai.system`, `gen_ai.operation.name`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`).
3. Accurately capture TTFT and calculate average TPOT for streaming LLM generations.
4. Provide a Latency Analyzer that computes p50, p95, and p99 percentiles across decomposed TTFT and TPOT metrics.
5. Render a formatted ASCII trace waterfall showing timing offsets and GenAI metadata.

#### Python Benchmark Solution

```python
"""
OpenTelemetry GenAI Semantic Conventions Tracer & Latency Profiler.
Standard Library Only (Zero External Dependencies).
Compatible with Python 3.10+ and Windows 'py' launcher.
"""

import time
import math
import json
from typing import Dict, Any, List, Optional


class Span:
    """Represents an individual OpenTelemetry-compliant execution span."""
    def __init__(
        self,
        name: str,
        trace_id: str,
        parent_id: Optional[str] = None,
        attributes: Optional[Dict[str, Any]] = None
    ):
        self.span_id: str = f"{math.floor(time.time_ns() * 1000) % 0xFFFFFFFFFFFFFFFF:016x}"
        self.trace_id: str = trace_id
        self.parent_id: Optional[str] = parent_id
        self.name: str = name
        self.attributes: Dict[str, Any] = attributes or {}
        self.events: List[Dict[str, Any]] = []
        self.children: List["Span"] = []
        
        self.start_time_ns: int = time.perf_counter_ns()
        self.end_time_ns: Optional[int] = None
        self.duration_ms: float = 0.0

    def set_attribute(self, key: str, value: Any) -> None:
        self.attributes[key] = value

    def add_event(self, name: str, attributes: Optional[Dict[str, Any]] = None) -> None:
        self.events.append({
            "name": name,
            "timestamp_ns": time.perf_counter_ns(),
            "attributes": attributes or {}
        })

    def end(self) -> None:
        self.end_time_ns = time.perf_counter_ns()
        self.duration_ms = (self.end_time_ns - self.start_time_ns) / 1_000_000.0


class GenAITracer:
    """Manages hierarchical span trees and context propagation for GenAI pipelines."""
    def __init__(self, service_name: str = "wealth-agent-core"):
        self.service_name: str = service_name
        self.active_span_stack: List[Span] = []
        self.root_spans: List[Span] = []
        self.trace_id: str = f"{time.time_ns():032x}"

    def start_span(self, name: str, attributes: Optional[Dict[str, Any]] = None) -> Span:
        parent_id = self.active_span_stack[-1].span_id if self.active_span_stack else None
        span = Span(
            name=name,
            trace_id=self.trace_id,
            parent_id=parent_id,
            attributes=attributes
        )
        if self.active_span_stack:
            self.active_span_stack[-1].children.append(span)
        else:
            self.root_spans.append(span)
            
        self.active_span_stack.append(span)
        return span

    def end_span(self, span: Span) -> None:
        span.end()
        if self.active_span_stack and self.active_span_stack[-1] == span:
            self.active_span_stack.pop()


class LatencyProfiler:
    """Analyzes and decomposes TTFT vs TPOT metrics across captured traces."""
    @staticmethod
    def calculate_percentiles(values: List[float]) -> Dict[str, float]:
        if not values:
            return {"p50": 0.0, "p95": 0.0, "p99": 0.0}
        sorted_vals = sorted(values)
        n = len(sorted_vals)
        def get_p(p: float) -> float:
            k = (n - 1) * p
            f = math.floor(k)
            c = math.ceil(k)
            if f == c:
                return sorted_vals[int(k)]
            d0 = sorted_vals[int(f)] * (c - k)
            d1 = sorted_vals[int(c)] * (k - f)
            return d0 + d1
        return {
            "p50": round(get_p(0.50), 2),
            "p95": round(get_p(0.95), 2),
            "p99": round(get_p(0.99), 2)
        }

    @staticmethod
    def render_waterfall(span: Span, base_start_ns: int, depth: int = 0) -> str:
        offset_ms = (span.start_time_ns - base_start_ns) / 1_000_000.0
        prefix = "  " * depth + ("|-- " if depth > 0 else "[ROOT] ")
        
        # Format GenAI metadata tag
        meta = []
        if "gen_ai.request.model" in span.attributes:
            meta.append(f"model={span.attributes['gen_ai.request.model']}")
        if "gen_ai.usage.input_tokens" in span.attributes:
            meta.append(f"in={span.attributes['gen_ai.usage.input_tokens']}")
        if "gen_ai.usage.output_tokens" in span.attributes:
            meta.append(f"out={span.attributes['gen_ai.usage.output_tokens']}")
        if "gen_ai.server.ttft_ms" in span.attributes:
            meta.append(f"ttft={span.attributes['gen_ai.server.ttft_ms']:.1f}ms")
        if "gen_ai.server.tpot_ms" in span.attributes:
            meta.append(f"tpot={span.attributes['gen_ai.server.tpot_ms']:.2f}ms/tok")
        if "gen_ai.tool.name" in span.attributes:
            meta.append(f"tool={span.attributes['gen_ai.tool.name']}")
        if "db.system" in span.attributes:
            meta.append(f"db={span.attributes['db.system']}")

        meta_str = f" [{', '.join(meta)}]" if meta else ""
        line = f"{prefix}{span.name:<28} +{offset_ms:>7.1f}ms -> {span.duration_ms:>7.1f}ms{meta_str}"
        lines = [line]

        for child in span.children:
            lines.append(LatencyProfiler.render_waterfall(child, base_start_ns, depth + 1))
        return "\n".join(lines)


# =====================================================================
# SIMULATED ENTERPRISE RAG AGENT EXECUTION
# =====================================================================

def simulate_streaming_inference(
    tracer: GenAITracer,
    model: str,
    prompt_tokens: int,
    simulated_ttft_ms: float,
    simulated_tpot_ms: float,
    num_output_tokens: int
) -> Span:
    """Simulates an OTel-instrumented streaming LLM inference call."""
    span = tracer.start_span(
        name="gen_ai.chat",
        attributes={
            "gen_ai.system": "openai",
            "gen_ai.operation.name": "chat",
            "gen_ai.request.model": model,
            "gen_ai.usage.input_tokens": prompt_tokens,
            "gen_ai.request.temperature": 0.2
        }
    )
    
    # 1. Simulate prompt prefill queue and TTFT
    time.sleep(simulated_ttft_ms / 1000.0)
    span.add_event("gen_ai.first_token", {"first_token.latency_ms": simulated_ttft_ms})
    span.set_attribute("gen_ai.server.ttft_ms", simulated_ttft_ms)

    # 2. Simulate autoregressive token decode
    if num_output_tokens > 1:
        decode_duration_ms = (num_output_tokens - 1) * simulated_tpot_ms
        time.sleep(decode_duration_ms / 1000.0)
    else:
        decode_duration_ms = 0.0

    span.set_attribute("gen_ai.usage.output_tokens", num_output_tokens)
    span.set_attribute("gen_ai.server.tpot_ms", simulated_tpot_ms)
    span.set_attribute("gen_ai.response.finish_reasons", ["stop"])
    
    tracer.end_span(span)
    return span


def run_enterprise_pipeline_test():
    tracer = GenAITracer(service_name="wealth-advisory-platform")
    base_time = time.perf_counter_ns()

    # Root Span
    root = tracer.start_span(
        "agent.turn",
        attributes={"session.id": "sess_wm_9901", "tenant.id": "wealth_tier1"}
    )

    # 1. Retrieval Span
    retrieval_span = tracer.start_span(
        "retrieval.hybrid",
        attributes={"db.system": "qdrant", "db.vector.top_k": 5}
    )
    # Child embedding span
    emb_span = tracer.start_span(
        "gen_ai.embeddings",
        attributes={"gen_ai.system": "openai", "gen_ai.request.model": "text-embedding-3-large"}
    )
    time.sleep(0.025)  # 25ms embedding
    tracer.end_span(emb_span)
    time.sleep(0.040)  # 40ms vector search
    tracer.end_span(retrieval_span)

    # 2. Reasoner LLM Call (Streaming)
    simulate_streaming_inference(
        tracer=tracer,
        model="gpt-4o",
        prompt_tokens=1850,
        simulated_ttft_ms=65.0,
        simulated_tpot_ms=4.5,
        num_output_tokens=30
    )

    # 3. Tool Execution Span
    tool_span = tracer.start_span(
        "tool.execute",
        attributes={"gen_ai.tool.name": "tax_yield_calculator", "tool.call_id": "call_tx_102"}
    )
    time.sleep(0.035)  # 35ms deterministic calculation
    tracer.end_span(tool_span)

    # 4. Final Synthesis LLM Call (Streaming)
    simulate_streaming_inference(
        tracer=tracer,
        model="gpt-4o",
        prompt_tokens=2200,
        simulated_ttft_ms=75.0,
        simulated_tpot_ms=4.8,
        num_output_tokens=60
    )

    tracer.end_span(root)

    # Print Trace Waterfall
    print("\n" + "=" * 95)
    print("OPENTELEMETRY GenAI DISTRIBUTED TRACE WATERFALL")
    print("=" * 95)
    print(LatencyProfiler.render_waterfall(root, base_time))
    print("=" * 95 + "\n")

    # Latency Percentile Profiling over 20 Simulated Requests
    sample_ttft = [45.2, 48.0, 52.1, 49.3, 51.0, 55.4, 47.8, 50.2, 53.0, 48.9,
                   52.4, 49.8, 51.5, 54.0, 46.9, 120.5, 180.2, 450.0, 680.0, 1150.0]
    sample_tpot = [4.1, 4.2, 4.0, 4.3, 4.1, 4.2, 4.4, 4.0, 4.2, 4.1,
                   4.3, 4.2, 4.1, 4.4, 4.2, 4.5, 4.8, 5.1, 5.6, 6.2]

    ttft_stats = LatencyProfiler.calculate_percentiles(sample_ttft)
    tpot_stats = LatencyProfiler.calculate_percentiles(sample_tpot)

    print("--- GenAI Latency Profiling Report ---")
    print(f"Time-to-First-Token (TTFT): p50={ttft_stats['p50']}ms | p95={ttft_stats['p95']}ms | p99={ttft_stats['p99']}ms")
    print(f"Time-per-Output-Token (TPOT): p50={tpot_stats['p50']}ms | p95={tpot_stats['p95']}ms | p99={tpot_stats['p99']}ms")
    
    # Diagnosis Isolation
    if ttft_stats["p99"] > 3 * ttft_stats["p50"] and tpot_stats["p99"] < 1.8 * tpot_stats["p50"]:
        print("DIAGNOSTIC CONCLUSION: Severe p99 latency spike detected in TTFT (prefill/queueing delay).")
        print("ACTION: Investigate prompt context token bloat and serving engine KV-cache block contention.")
    print("=" * 95)


if __name__ == "__main__":
    run_enterprise_pipeline_test()
```

---

### 15. Rapid-Revision Notes (48-Hour Recall Deck)

- **The Core Decomposition Equation:**
  `Total Latency = TTFT + ((N_output - 1) × TPOT)`
  - **TTFT (Time-to-First-Token):** Measures queueing delay + prompt prefill. Compute-bound (`O(N^2)` attention). If p99 spikes, check prompt token bloat or serving engine queue saturation.
  - **TPOT (Time-per-Output-Token):** Measures autoregressive token generation speed. Memory-bandwidth bound (reading model weights from HBM to SRAM for every single token). If p99 spikes, check GPU memory-bus contention or batch thrashing.
- **Top 5 OpenTelemetry GenAI Semantic Attributes:**
  1. `gen_ai.system`: Provider identifier (`openai`, `anthropic`, `vllm`).
  2. `gen_ai.request.model`: Model identifier requested (`gpt-4o`, `claude-3-5-sonnet`).
  3. `gen_ai.operation.name`: Workflow operation type (`chat`, `embeddings`).
  4. `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens`: Token accounting counts.
  5. `gen_ai.server.ttft_ms`: Time to first token in milliseconds.
- **Tail-Based Sampling Rule:**
  Never sample 100% of production traces. Use tail-based sampling: sample 100% of errors (`status.code == ERROR`), 100% of p99 latency outliers (`duration > 2000ms`), and 1% of normal healthy p50 executions.
- **5 Rapid-Recall Questions:**
  1. *What GPU hardware resource dictates TPOT in single-user autoregressive generation?* -> High-Bandwidth Memory (HBM) memory bandwidth (TB/s), not peak TFLOPs.
  2. *Why should you never emit an OTel span for every streamed token chunk?* -> Emits hundreds of spans per second, causing serialization CPU thrashing, client thread starvation, and network collapse. Use a single span with a `gen_ai.first_token` event instead.
  3. *What does a surging p99 TTFT with a flat p99 TPOT indicate?* -> Upstream prompt context bloat (retrieval returning too many tokens) or inference engine prefill queueing delay.
  4. *What W3C header propagates distributed trace context across HTTP and message queues?* -> `traceparent` (format: `version-trace_id-parent_id-trace_flags`).
  5. *What is the difference between Head-Based and Tail-Based sampling in GenAI observability?* -> Head-based samples randomly at request initiation (dropping 99% of rare errors); Tail-based buffers traces in collector memory and evaluates sampling decisions after the trace completes, retaining 100% of errors and p99 anomalies.
- **Spaced-Revision Intervals:** Review in 24 hours -> 3 days -> 1 week -> night before technical interview.
