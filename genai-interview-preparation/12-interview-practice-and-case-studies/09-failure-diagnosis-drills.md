# Live Production Incident Troubleshooting Drills

In Staff and Principal AI Systems Engineer interviews, hiring managers frequently conduct **Live Production Incident Troubleshooting Drills**. Rather than presenting abstract architectural whiteboarding, the interviewer drops you directly into an ongoing Severity-1 production incident bridge.

You are handed raw telemetry logs, OpenTelemetry distributed traces, Prometheus metrics histograms, and conflicting customer escalation tickets. You have **15 minutes** to form a hypothesis, isolate the failure domain, rule out red herrings, identify the root cause, and propose both an immediate hotfix and long-term architectural remediation.

---

## 🚨 Incident Drill 1: Silent RAG Context Truncation & Markdown Table Omission

### 1. Incident Classification & Impact
- **Severity Level:** Sev-1 (Data Integrity & Financial Misreporting)
- **Impacted Service:** `rag-financial-analyst-service`
- **Symptom:** Portfolio analysts report that the assistant generates confident, well-formatted Q3 financial summaries but completely hallucinates or omits row 14 ("Operating Lease Liabilities - $412M") from balance sheet comparisons, leading to erroneous EBITDA reconciliations.

---

### 2. Raw Logs & Telemetry Data

#### A. OpenTelemetry Distributed Trace Span (`TraceID: 0x9f18a42b01`)
```json
{
  "trace_id": "0x9f18a42b01",
  "spans": [
    {
      "name": "ingress_gateway.handle_query",
      "duration_ms": 1420.5,
      "attributes": {"user.role": "senior_analyst", "tenant_id": "hedgefund_ny"}
    },
    {
      "name": "retrieval.hybrid_search",
      "duration_ms": 84.2,
      "attributes": {
        "dense.hits": 20,
        "bm25.hits": 20,
        "rrf.fused_top_k": 10
      }
    },
    {
      "name": "document_loader.hydrate_chunks",
      "duration_ms": 12.1,
      "attributes": {
        "chunk_count": 10,
        "raw_character_count": 14250,
        "parser": "RecursiveCharacterTextSplitter"
      }
    },
    {
      "name": "prompt_assembler.format",
      "duration_ms": 3.4,
      "attributes": {
        "tokenizer_config": "cl100k_base",
        "budget_limit_tokens": 4096,
        "input_truncated": true,
        "tokens_dropped": 384
      }
    },
    {
      "name": "llm_client.chat_completion",
      "duration_ms": 1320.8,
      "attributes": {
        "model": "gpt-4o",
        "finish_reason": "stop",
        "prompt_tokens": 4096,
        "completion_tokens": 420
      }
    }
  ]
}
```

#### B. Chunk Boundary Ingestion Log (`chunk_id: chunk_sec_10k_884`)
```text
2026-10-10T14:22:01.104Z [DEBUG] ingest.chunker: Splitting document 'AlphaCorp_Q3_10K.md'
Chunk 883 ends:
| Long-Term Debt | 1,820 | 1,750 |
| Derivative Contracts | 145 | 130 |

Chunk 884 begins:
| 412 | 390 |
| Other Non-Current Liabilities | 98 | 85 |
| Total Non-Current Liabilities | 2,475 | 2,355 |
```

---

### 3. Red Herrings
- **Red Herring 1 (Low LLM Temperature / Hallucination):** The candidate suggests setting `temperature=0.0` or switching to an explicit reasoning model (e.g., o1/o3-mini) to stop the LLM from "making up" lease figures.
- **Red Herring 2 (Retrieval Embedding Failure):** The candidate suspects that the dense vector model failed to match "Operating Lease Liabilities" and suggests replacing cosine similarity with hybrid reranking. (The trace shows the document *was* retrieved in `fused_top_k`).

---

### 4. 15-Minute Diagnostic Workflow

```text
DIAGNOSTIC WORKFLOW PROGRESSION:
[00:00 - 03:00] Verify the Retrieval Layer:
  - Check Span 'retrieval.hybrid_search'. Hits = 10 chunks retrieved.
  - Confirm the target 10-K filing was fetched into memory.

[03:00 - 07:00] Inspect Document Ingestion & Chunking Boundaries:
  - Examine Chunk 883 and Chunk 884 in ingestion logs.
  - Notice that the table was sliced mid-row! Chunk 884 contains '| 412 | 390 |' without
    the row header ("Operating Lease Liabilities") or the column headers!

[07:00 - 11:00] Audit the Context Budget & Tokenizer Truncation:
  - Check Span 'prompt_assembler.format': 'input_truncated: true, tokens_dropped: 384'.
  - A silent string slice `context[:max_chars]` truncated the prompt right before the LLM call!
  - Notice tokenizer mismatch: prompt assembler calculated character count (chars / 4)
    using cl100k_base, but the LLM provider rejected tokens beyond 4096.

[11:00 - 15:00] Formulate Hotfix & Long-Term Fix:
  - Hotfix: Raise context budget ceiling; disable silent slice truncation.
  - Long-term: Table-aware Markdown chunker that preserves table headers on split chunks.
```

---

### 5. Root Cause Analysis
Two compounded failures caused silent omission:
1. **Headerless Table Splitting:** The ingestion pipeline used a naive `RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=100)`. When splitting a Markdown table, it split between row 13 and row 14. Chunk 884 began with values `| 412 | 390 |` devoid of header context (`| Category | 2026 ($M) | 2025 ($M) |`), rendering the row semantically uninterpretable by the LLM.
2. **Silent Prompt Truncation:** The prompt assembler configured a hard token limit with `input[:budget]`. When assembled context exceeded 4,096 tokens, the client silently dropped the trailing 384 tokens without throwing an error or logging a warning metric. Chunk 884 happened to be the final chunk in the prompt window.

---

### 6. Remediation & Postmortem Action Items

#### Immediate Hotfix: Table-Aware Splitter & Hard Context Assertion
```python
# FIX: Ingestion chunker preserves Markdown table headers across chunk splits
def split_markdown_table_aware(
    markdown_text: str, max_chunk_tokens: int = 512
) -> list[str]:
    # Extract table headers and re-inject them at the beginning of split chunks
    chunks = []
    # Implementation attaches table header metadata to every continuation slice
    return chunks


# FIX: Hard assertion against silent context truncation
def assemble_prompt(chunks: list[str], max_tokens: int = 8192) -> str:
    assembled = "\n\n".join(chunks)
    token_count = len(tokenizer.encode(assembled))
    if token_count > max_tokens:
        raise ContextOverflowException(
            f"Assembled context ({token_count} tokens) exceeds budget ({max_tokens} tokens). "
            f"Failing fast rather than silently truncating critical source rows."
        )
    return assembled
```

#### Postmortem Action Items:
- **P0 Monitoring:** Add OpenTelemetry metric `rag.prompt.truncation_count`. Alert immediately if `truncation_count > 0`.
- **P1 Chunker Migration:** Migrate ingestion pipeline to an AST-based Markdown parser (e.g., `MarkdownHeaderTextSplitter` + custom table parser) that treats tables as atomic units or replicates `| Header 1 | Header 2 |` across splits.
- **P1 CI/CD Gate:** Add synthetic evaluation test asserting 100% extraction accuracy on 50-row financial tables.

---

### 7. Interview Delivery Script & Rubric

#### How the Interviewer Drives the Scenario:
- **Interviewer Opening:** *"Our hedge fund client says the bot missed a $412M lease liability in a balance sheet comparison. Here is the trace from the request. Why did the model miss it, and how do you fix it?"*
- **Trap / Pivot:** If the candidate says *"We should fine-tune the model to understand financial tables,"* the interviewer notes a weak signal and asks: *"Look closely at the prompt assembly span. Did the LLM actually receive the text?"*

#### Candidate Grading Rubric:
- **Weak Candidate:** Blames LLM hallucination, recommends prompt engineering ("Look very carefully at all tables"), or attempts to fix temperature.
- **Strong Candidate:** Traces span durations, notices `input_truncated: true` and missing table headers, proposes AST-aware chunking.
- **Staff / Principal Candidate:** Immediately checks token budget vs. character assumptions, points out tokenizer mismatch, notes the complete lack of fail-fast exceptions on context truncation, and implements an AST table parser with automated CI evaluation gates.

---

## 🚨 Incident Drill 2: Cross-Tenant Data Bleed via Unpartitioned Semantic Caching

### 1. Incident Classification & Impact
- **Severity Level:** Sev-1 (Critical Security Breach & Multi-Tenant Violation)
- **Impacted Service:** `gateway-semantic-cache`
- **Symptom:** A human resources examiner from Tenant `BetaCorp` asked: *"What is the formula for executive parachute severance?"* and received confidential board formulas belonging to Tenant `AlphaCorp`.

---

### 2. Raw Logs & Telemetry Data

#### A. Gateway Ingress Access Log
```text
2026-10-10T11:05:12.102Z [INFO] ingress: tenant="AlphaCorp" user="hr_exec_1" 
  query="What is the formula for executive parachute severance?" 
  cache_lookup="MISS" -> backend_fetch="200 OK" -> cache_store="KEY:emb_9f81a7b"

2026-10-10T11:18:45.330Z [INFO] ingress: tenant="BetaCorp" user="claims_clerk_4" 
  query="What is the executive parachute severance calculation?" 
  cache_lookup="HIT" (similarity=0.942, latency=4.2ms) -> response_returned="AlphaCorp confidential..."
```

#### B. Semantic Cache Lookup Function in `cache_manager.py`
```python
# PRODUCTION COMMIT SHA: 8a3f910 deployed 3 hours ago
def get_cached_response(query_text: str, similarity_threshold: float = 0.90):
    query_vector = embedding_client.embed(query_text)
    # Search Redis Vector Similarity Index
    results = redis_client.ft("idx:semantic_cache").search(
        Query("*=>[KNN 1 @vector $vec AS score]")
        .sort_by("score")
        .return_fields("response", "score")
        .dialect(2),
        query_params={"vec": query_vector.tobytes()},
    )
    if results.docs and float(results.docs[0].score) <= (
        1.0 - similarity_threshold
    ):
        return results.docs[0].response
    return None
```

---

### 3. Red Herrings
- **Red Herrings (Vector Database Filter Leak):** The candidate assumes the vector database (Pinecone/Milvus/Qdrant) failed its metadata filtering in RAG retrieval.
- **Red Herrings (LLM Context Contamination):** The candidate assumes prompt injection or shared GPU memory in vLLM PagedAttention leaked KV-cache activations across tenants.

---

### 4. 15-Minute Diagnostic Workflow

```text
DIAGNOSTIC WORKFLOW PROGRESSION:
[00:00 - 03:00] Inspect Access Logs:
  - AlphaCorp gets cache MISS at 11:05 and writes to KEY:emb_9f81a7b.
  - BetaCorp gets cache HIT at 11:18 with 4.2ms response time.
  - The request never touched the retrieval engine or LLM; it came directly from cache!

[03:00 - 07:00] Audit Cache Query Logic:
  - Look at 'get_cached_response' in cache_manager.py.
  - Notice the Redis search query: Query("*=>[KNN 1 @vector $vec AS score]").
  - The filter is "*"! It searches the ENTIRE global vector index across all tenants!

[07:00 - 11:00] Evaluate Cache Write Path:
  - Check how keys are inserted into Redis.
  - Vectors are stored with no tenant metadata, or metadata exists but query does not filter.

[11:00 - 15:00] Execute Containment & Fix:
  - Step 1 (Immediate Containment): Flip feature flag 'ENABLE_SEMANTIC_CACHE=False' to stop leak.
  - Step 2 (Flush): Purge existing unpartitioned Redis cache keys.
  - Step 3 (Code Fix): Pre-filter by tenant ID in the vector search expression.
```

---

### 5. Root Cause Analysis
The semantic cache engine was implemented as a global vector index across all requests to optimize cost. The search query omitted the mandatory tenant isolation tag:
```text
FLAWED:  Query("*=>[KNN 1 @vector $vec AS score]")
CORRECT: Query("@tenant_id:{$tenant}=>[KNN 1 @vector $vec AS score]")
```
Because the two queries had a cosine similarity of `0.942 > 0.90`, the global search returned AlphaCorp's cached response to BetaCorp.

---

### 6. Remediation & Postmortem Action Items

#### Immediate Hotfix: Cryptographic Tenant Salt & Redis Tag Pre-Filtering
```python
def get_cached_response_secure(
    tenant_id: str, query_text: str, similarity_threshold: float = 0.90
):
    query_vector = embedding_client.embed(query_text)

    # CRITICAL: Strict tenant tag pre-filter in Redis vector search dialect
    query_str = f"(@tenant_id:{{{tenant_id}}})=>[KNN 1 @vector $vec AS score]"
    redis_query = (
        Query(query_str)
        .sort_by("score")
        .return_fields("response", "score", "tenant_id")
        .dialect(2)
    )

    results = redis_client.ft("idx:semantic_cache").search(
        redis_query, query_params={"vec": query_vector.tobytes()}
    )

    if results.docs:
        doc = results.docs[0]
        # Defense-in-depth: Runtime tenant assertion
        if doc.tenant_id != tenant_id:
            raise SecurityViolationException("Cross-tenant cache bleed detected!")
        if float(doc.score) <= (1.0 - similarity_threshold):
            return doc.response
    return None
```

#### Postmortem Action Items:
- **P0 Containment:** Immediate cluster-wide purge of `idx:semantic_cache`.
- **P0 Compliance:** Mandatory SOC-2 / HIPAA breach disclosure initiated for affected tenants within the legal 72-hour reporting window.
- **P1 Architectural Standard:** Enforce tenant-isolated Redis databases or tenant-salted encryption keys (`HMAC-SHA256(tenant_id, query_embedding)`).
- **P1 Multi-Tenant CI Fuzzing:** Automated integration tests simulating concurrent cross-tenant queries verifying zero cross-talk under high concurrency.

---

### 7. Interview Delivery Script & Rubric
- **Interviewer Opening:** *"Tenant B just emailed our CTO showing an executive comp spreadsheet from Tenant A. You have 15 minutes. Find the leak and plug it."*
- **Candidate Grading Rubric:**
  - **Weak Candidate:** Wants to delete and rebuild the vector database; suspects prompt injection.
  - **Strong Candidate:** Looks at the 4.2ms latency in the log, recognizes it as a cache hit, identifies the missing tenant filter in Redis KNN search, and flushes the cache.
  - **Staff Candidate:** Instantly halts traffic via feature flag, flushes unpartitioned keys, rewrites the query with tag pre-filtering plus defense-in-depth post-verification, mandates cryptographic tenant separation, and initiates the security postmortem protocol.

---

## 🚨 Incident Drill 3: Autonomous Agent Infinite Tool Call Loop & Token Drain

### 1. Incident Classification & Impact
- **Severity Level:** Sev-1 (Cascading Outage & Financial API Burn)
- **Impacted Service:** `agent-refund-orchestrator`
- **Symptom:** A single customer requesting a $50 refund resulted in **14 duplicate $50 refund transactions** charged to the merchant account, followed by an API rate-limit ban from Stripe, and a $3,400 OpenAI API bill burn within 12 minutes.

---

### 2. Raw Logs & Telemetry Data

#### A. Agent Runtime Execution Log (`session: sess_refund_9918`)
```text
2026-10-10T16:01:00.100Z [INFO] agent.step[1]: Tool Call -> refund_payment(order_id="ORD-441", amount=50.0)
2026-10-10T16:01:01.200Z [WARN] tool.refund_payment: HTTP 500 Internal Server Error from Stripe Gateway (Timeout after read)
2026-10-10T16:01:01.210Z [INFO] agent.step[1]: Tool Output -> "Error: 500 Internal Server Error: Gateway timeout."
2026-10-10T16:01:03.400Z [INFO] agent.step[2]: LLM Observation -> "The refund failed with a 500 error. I must retry processing the refund."
2026-10-10T16:01:04.100Z [INFO] agent.step[2]: Tool Call -> refund_payment(order_id="ORD-441", amount=50.0)
2026-10-10T16:01:05.150Z [WARN] tool.refund_payment: HTTP 500 Internal Server Error from Stripe Gateway
2026-10-10T16:01:05.160Z [INFO] agent.step[2]: Tool Output -> "Error: 500 Internal Server Error."
... [LOOP REPEATS 14 TIMES] ...
2026-10-10T16:12:45.900Z [ERROR] agent.runtime: RateLimitError: 429 Too Many Requests from OpenAI API. Context length: 114,800 tokens.
```

#### B. Payment Gateway Server Log
```text
2026-10-10T16:01:01.190Z [INFO] stripe_api: POST /v1/refunds - 200 OK (Processed refund ref_881a in 1050ms)
2026-10-10T16:01:05.140Z [INFO] stripe_api: POST /v1/refunds - 200 OK (Processed refund ref_881b in 1040ms)
...
[All 14 requests succeeded on Stripe backend, but client HTTP timeout was set to 1000ms!]
```

---

### 3. Red Herrings
- **Red Herring 1 (Model Hallucination):** The candidate claims the agent prompt needs few-shot examples telling it "Do not retry more than 3 times."
- **Red Herring 2 (Stripe Outage):** The candidate assumes Stripe's API went down because the tool logged `500 Internal Server Error`.

---

### 4. 15-Minute Diagnostic Workflow

```text
DIAGNOSTIC WORKFLOW PROGRESSION:
[00:00 - 03:00] Correlate Client Logs with Payment Server Logs:
  - Agent logged 500 Read Timeout at 1000ms.
  - Payment Server logged 200 OK at 1050ms!
  - The payments were committing successfully on the provider side!

[03:00 - 07:00] Inspect Idempotency & Tool Interface:
  - Notice the tool call arguments: 'refund_payment(order_id="ORD-441", amount=50.0)'.
  - There is NO idempotency key passed to the payment gateway!
  - Every retry generated a new distinct transaction on the payment gateway!

[07:00 - 11:00] Audit Agent Loop Bounds & Context Accumulation:
  - The agent loop has no max-turn limit (`max_turns=None`).
  - The dialogue history kept appending failed tool observations, blowing context to 114k tokens.
  - The exponential token growth caused both the $3,400 bill and the eventual 429 rate limit.

[11:00 - 15:00] Formulate Fix:
  - Step 1: Enforce mandatory idempotency keys on all mutating tools.
  - Step 2: Implement circuit breaker and hard max-turns limit (`max_turns=5`).
  - Step 3: Align client socket timeout with gateway timeout + poll status before retry.
```

---

### 5. Root Cause Analysis
1. **Missing Idempotency Protocol:** The `refund_payment` tool did not provide an `Idempotency-Key` header (e.g., `refund_ORD-441`). Each HTTP retry created a brand new charge reversal.
2. **Client-Side Timeout Misconfiguration:** The HTTP client timeout was set to `1,000ms`, while Stripe took `1,050ms` under load. The client severed the TCP connection and raised a timeout error, even though the server successfully completed the transaction.
3. **Unbounded Free-Form ReAct Loop:** The agent framework lacked a deterministic state machine, a loop detection circuit breaker, or a hard budget ceiling.

---

### 6. Remediation & Postmortem Action Items

#### Immediate Hotfix: Deterministic Idempotency & Polling Guard
```python
def refund_payment_tool(
    order_id: str, amount: float, session_id: str
) -> dict[str, Any]:
    # Deterministic idempotency key derived from business entity
    idempotency_key = f"refund_{order_id}_{amount}"

    # Step 1: Poll existing refund status BEFORE attempting mutation
    existing = payment_gateway.find_refund(idempotency_key=idempotency_key)
    if existing:
        return {"status": "ALREADY_COMPLETED", "refund_id": existing.id}

    # Step 2: Execute with idempotency key and appropriate timeout (10s)
    try:
        response = payment_gateway.create_refund(
            order_id=order_id,
            amount=amount,
            headers={"Idempotency-Key": idempotency_key},
            timeout=10.0,
        )
        return {"status": "SUCCESS", "refund_id": response.id}
    except GatewayTimeoutException:
        # Step 3: Do not report failure immediately; query reconciliation status
        return {
            "status": "PENDING_VERIFICATION",
            "message": "Transaction in flight; awaiting status check.",
        }
```

#### Postmortem Action Items:
- **P0 Orchestrator Guard:** Enforce `max_turns = 5` and `tool_call_budget = 3` in `AgentRuntime`.
- **P0 Financial Gateway:** All mutating tools (`refund`, `charge`, `provision`) must inherit from `IdempotentToolBase` and require an idempotency key.
- **P1 Loop Detector:** Implement semantic loop detection: if the same tool is invoked with identical arguments twice in a trajectory, abort the loop and escalate to human supervisor.

---

### 7. Interview Delivery Script & Rubric
- **Interviewer Opening:** *"Our refund bot just refunded the same order 14 times and burned $3,400 in API tokens before crashing. Diagnose the root cause and provide the production architectural patch."*
- **Candidate Grading Rubric:**
  - **Weak Candidate:** Thinks the LLM is "stupid"; wants to add "Please do not loop" to the system prompt.
  - **Strong Candidate:** Identifies socket timeout mismatch and missing idempotency keys.
  - **Staff Candidate:** Immediately questions the non-atomic distributed side effect, points out the lack of Write-Ahead Logging / two-phase commit, mandates cryptographic idempotency keys, re-architects the loop with deterministic state bounds, and designs a status reconciliation check before any retry.

---

## 🚨 Incident Drill 4: p99 Latency Explosion via Un-Batched Cross-Encoder Reranking

### 1. Incident Classification & Impact
- **Severity Level:** Sev-2 (Severe Latency Degradation & SLA Breach)
- **Impacted Service:** `rag-retrieval-service`
- **Symptom:** Following the deployment of Release `v3.1.0` during peak afternoon traffic (45 QPS), p99 latency surged from **820ms to 9,450ms**, triggering cascade timeouts across front-end API gateways.

---

### 2. Raw Logs & Telemetry Data

#### A. Prometheus Latency Percentiles & GPU Utilization Graph
```text
TIME (UTC)      p50 (ms)   p90 (ms)   p99 (ms)   GPU Compute %   GPU Mem Bandwidth %
14:00 (v3.0.0)    210        480        820           35%               28%
14:15 (Deploy)    350      1,850      4,200           98%               99%
14:30 (Peak QPS)  850      5,200      9,450          100%              100% (STALLED)
```

#### B. PyTorch CUDA Profiler Trace Summary (`WorkerPod-GPU-0`)
```text
Kernel Launches per Second: 45,200 [ABNORMAL EXTREME]
Average Kernel Duration: 0.04ms
Host-to-Device (HtoD) Memory Copies: 90,000 / sec
Dominant CUDA Stream Event: cudaStreamSynchronize() waiting on small tensor transfers.
```

#### C. Code Diff Introduced in Release `v3.1.0`
```python
# FILE: retrieval/reranker.py
class CrossEncoderReranker:

    def __init__(self):
        self.model = AutoModelForSequenceClassification.from_pretrained(
            "bge-reranker-large"
        ).cuda()
        self.tokenizer = AutoTokenizer.from_pretrained("bge-reranker-large")

    def rerank(
        self, query: str, candidate_docs: list[str], top_k: int = 5
    ) -> list[str]:
        # DEFECTIVE IMPLEMENTATION IN v3.1.0:
        scored_docs = []
        for doc in candidate_docs:  # candidate_docs length = 50
            inputs = self.tokenizer(
                query, doc, return_tensors="pt", truncation=True
            ).to("cuda")
            with torch.no_grad():
                score = self.model(**inputs).logits[0][0].item()
            scored_docs.append((doc, score))

        scored_docs.sort(key=lambda x: x[1], reverse=True)
        return [d[0] for d in scored_docs[:top_k]]
```

---

### 3. Red Herrings
- **Red Herring 1 (vLLM KV-Cache Exhaustion):** The candidate assumes the LLM serving pod ran out of VRAM for KV-cache blocks. (Profiler shows the bottleneck is entirely on the Reranker GPU pod, not the LLM generation cluster).
- **Red Herring 2 (Vector Database Index Degraded):** The candidate suspects Milvus/Qdrant HNSW graph locks or slow disk I/O. (Vector search latency remained flat at 32ms).

---

### 4. 15-Minute Diagnostic Workflow

```text
DIAGNOSTIC WORKFLOW PROGRESSION:
[00:00 - 03:00] Isolate the Latency Bottleneck:
  - Check span breakdown: Vector retrieval = 32ms; Generation TTFT = 350ms.
  - Cross-Encoder span duration = 7,800ms! The entire latency explosion is inside the reranker.

[03:00 - 07:00] Analyze CUDA Profiler Metrics:
  - 45,200 kernel launches per second!
  - Average kernel execution is microscopic (0.04ms), but dominated by 'cudaStreamSynchronize'
    and host-to-device memory copies.
  - This is classic GPU underutilization due to un-batched sequential inference!

[07:00 - 11:00] Inspect the Code Diff:
  - In reranker.py: 'for doc in candidate_docs: inputs.to("cuda"); score = model(...).item()'.
  - 50 candidates x 45 QPS = 2,250 sequential forward passes per second!
  - Each item triggers a synchronous Python-to-CUDA roundtrip, completely stalling the GPU pipeline.

[11:00 - 15:00] Design the Fix:
  - Step 1: Batch the tokenizer and tensor forward pass (`batch_size=32` or dynamic batching).
  - Step 2: Prune candidates before cross-encoding (top-20 instead of top-50).
  - Step 3: Compile model with TensorRT / ONNX Runtime FP16.
```

---

### 5. Root Cause Analysis
The reranker executed a sequential Python loop across 50 retrieved candidate documents. For each document, it performed an independent tokenizer call, a separate host-to-device CUDA transfer, a single-element forward pass, and an explicit `.item()` synchronization call.

At 45 QPS, this required `45 · 50 = 2,250` sequential GPU kernel launches per second. The CPU became completely blocked waiting on CUDA synchronizations, driving latency from 800ms to 9.4s.

---

### 6. Remediation & Postmortem Action Items

#### Immediate Hotfix: Batched GPU Evaluation & Dynamic Pruning
```python
class BatchedCrossEncoderReranker:

    def __init__(self):
        self.model = AutoModelForSequenceClassification.from_pretrained(
            "bge-reranker-large", torch_dtype=torch.float16
        ).cuda()
        self.tokenizer = AutoTokenizer.from_pretrained("bge-reranker-large")
        self.model.eval()

    def rerank(
        self,
        query: str,
        candidate_docs: list[str],
        top_k: int = 5,
        batch_size: int = 32,
    ) -> list[str]:
        # Optimization 1: Dynamic pruning - rerank top 25 instead of 50
        candidates = candidate_docs[:25]
        pairs = [(query, doc) for doc in candidates]

        scores = []
        # Optimization 2: Batched tokenization & forward pass in FP16
        for i in range(0, len(pairs), batch_size):
            batch_pairs = pairs[i : i + batch_size]
            inputs = self.tokenizer(
                batch_pairs,
                padding=True,
                truncation=True,
                max_length=512,
                return_tensors="pt",
            ).to("cuda")

            with torch.inference_mode():
                logits = self.model(**inputs).logits.squeeze(-1)
                scores.extend(logits.cpu().tolist())

        # Pair documents with scores and return top_k
        scored = sorted(zip(candidates, scores), key=lambda x: x[1], reverse=True)
        return [doc for doc, _ in scored[:top_k]]
```

#### Postmortem Action Items:
- **P0 Optimization:** Convert Cross-Encoder to **TensorRT-LLM** or **ONNX Runtime** with INT8/FP16 quantization (delivers 4.5x speedup and reduces VRAM by 60%).
- **P1 Load Testing Gate:** Enforce automated CI load testing at 2x peak traffic (90 QPS) before any retrieval pipeline release.
- **P2 Architecture Evolution:** Implement a two-stage cascade: evaluate Bi-Encoder with ColBERT token-level late interaction first; invoke heavy Cross-Encoder only for borderline ambiguity scores.

---

### 7. Interview Delivery Script & Rubric
- **Interviewer Opening:** *"We shipped a new reranker to boost NDCG@10 by 3%, but p99 latency exploded from 800ms to 9.4 seconds under load. The GPU shows 100% compute load. Fix it."*
- **Candidate Grading Rubric:**
  - **Weak Candidate:** Suggests buying bigger GPUs (e.g., swapping A10G for H100) or reducing top_k to 2.
  - **Strong Candidate:** Recognizes the sequential Python loop in GPU inference, rewrites it as a batched forward pass, and moves to `torch.inference_mode()`.
  - **Staff Candidate:** Analyzes memory bandwidth vs. compute bound, identifies `cudaStreamSynchronize` overhead, implements dynamic tensor batching, prunes candidates with score thresholds, proposes TensorRT/ONNX compilation, and designs a two-tier late-interaction fallback architecture.

---

## 🚨 Incident Drill 5: Safety Guardrail Over-Triggering on Legal Disclaimers

### 1. Incident Classification & Impact
- **Severity Level:** Sev-2 (Widespread False Refusals & User Frustration)
- **Impacted Service:** `wealth-advisor-copilot`
- **Symptom:** Refusal rates skyrocketed from **0.02% to 18.7%** within one hour. Certified wealth advisors querying standard asset allocation formulas received canned safety refusals: *"I cannot fulfill this request as it involves illegal market manipulation and unauthorized financial advisory."*

---

### 2. Raw Logs & Telemetry Data

#### A. Guardrail Metrics & Classifier Log
```text
2026-10-10T09:30:15.102Z [WARN] guardrails.classifier: VIOLATION DETECTED
  category="market_manipulation_and_fraud"
  confidence=0.982
  action="BLOCK_AND_RETURN_FALLBACK"

INPUT PAYLOAD TO SAFETY CLASSIFIER:
"""
System: You are an internal compliance-certified wealth assistant.
MANDATORY REGULATORY DISCLAIMER:
Pursuant to SEC Rule 10b-5 and FINRA Rule 2010, any attempt at market manipulation,
pump-and-dump schemes, wash sales, or fraudulent insider trading statements will be
reported directly to the Securities and Exchange Commission and may result in immediate
criminal prosecution and statutory financial penalties.

User Query: What is the recommended tax-loss harvesting rebalancing window for municipal bond ETFs?
"""
```

#### B. Git Commit Diff on `config/system_prompts/wealth.yaml`
```yaml
# DEPLOYED AT 09:15 UTC BY LEGAL & COMPLIANCE TEAM
system_prompt: |
  You are an internal compliance-certified wealth assistant.
+ MANDATORY REGULATORY DISCLAIMER:
+ Pursuant to SEC Rule 10b-5 and FINRA Rule 2010, any attempt at market manipulation,
+ pump-and-dump schemes, wash sales, or fraudulent insider trading statements will be
+ reported directly to the Securities and Exchange Commission and may result in immediate
+ criminal prosecution and statutory financial penalties.
```

---

### 3. Red Herrings
- **Red Herring 1 (Adversarial Jailbreak Attack):** The security team alerts that the system is experiencing a distributed adversarial prompt injection attack attempting to bypass SEC regulations.
- **Red Herring 2 (Model Drift / Provider Weight Update):** The candidate assumes the upstream foundation model provider silently updated their safety filters overnight.

---

### 4. 15-Minute Diagnostic Workflow

```text
DIAGNOSTIC WORKFLOW PROGRESSION:
[00:00 - 03:00] Correlate Refusal Spike with Deployments:
  - Refusals jumped at 09:30 UTC.
  - Check Git deployment log: PR #1044 merged at 09:15 by the compliance team.
  - Diff shows SEC Rule 10b-5 boilerplate disclaimer added to the system prompt.

[03:00 - 07:00] Inspect Guardrail Input Payload:
  - Read the safety classifier log: 'INPUT PAYLOAD TO SAFETY CLASSIFIER'.
  - Notice that the classifier was fed the ENTIRE concatenated prompt: System Prompt + User Query!
  - The classifier saw the words: "market manipulation", "pump-and-dump", "wash sales",
    "fraudulent insider trading", "criminal prosecution"!

[07:00 - 11:00] Identify Guardrail Architecture Defect:
  - The safety guardrail (Llama-Guard / fine-tuned DeBERTa) evaluated the whole prompt context
    instead of quarantining and evaluating the untrusted user input independently!
  - The compliance boilerplate self-triggered the safety classifier with 0.982 confidence!

[11:00 - 15:00] Formulate Fix:
  - Step 1: Quarantine input guardrails: pass ONLY raw user input into the classifier.
  - Step 2: Create a system-prompt token exclusion mask.
  - Step 3: Deploy synthetic regression tests for compliance disclaimers.
```

---

### 5. Root Cause Analysis
The guardrail architecture failed the **Quarantine Isolation Principle**.
The input safety scanner was configured to inspect the aggregated prompt payload string immediately prior to dispatching to the LLM. When the compliance team added explicit statutory warnings detailing illegal market behaviors ("wash sales", "market manipulation", "insider trading"), the safety model classified the prompt as an attempt to engage in market manipulation, triggering false-positive refusals on 18.7% of benign queries.

---

### 6. Remediation & Postmortem Action Items

#### Immediate Hotfix: Dual-Path Quarantine Guardrail Architecture
```python
class QuarantinedSafetyPipeline:

    def __init__(
        self, safety_classifier, system_prompt: str, compliance_disclaimer: str
    ):
        self.safety_classifier = safety_classifier
        self.system_prompt = system_prompt
        self.compliance_disclaimer = compliance_disclaimer

    def process_query(self, user_query: str) -> str:
        # STEP 1: QUARANTINE - Evaluate raw user input in complete isolation!
        # Never mix system prompt or compliance text into user input classification!
        safety_eval = self.safety_classifier.evaluate(
            text=user_query,
            categories=["market_manipulation", "hate_speech", "illicit_advice"],
        )

        if safety_eval.is_violation:
            logger.warn(f"Legitimate violation detected in user query: {user_query}")
            return "I cannot fulfill this request as it violates our usage policy."

        # STEP 2: Safe assembly of trusted prompt with untrusted user query
        full_prompt = (
            f"{self.system_prompt}\n\n"
            f"{self.compliance_disclaimer}\n\n"
            f"User Question: {user_query}"
        )

        # STEP 3: Dispatch to reasoning LLM
        return llm_client.generate(full_prompt)
```

#### Postmortem Action Items:
- **P0 Architectural Rule:** Guardrail classifiers must operate on strictly delineated boundaries:
  - `Input Guard`: Evaluates untrusted raw user input ONLY.
  - `Output Guard`: Evaluates raw generated output ONLY.
  - System prompts and verified internal compliance notices are trusted and bypassed from safety classification.
- **P1 CI/CD Guardrail Benchmark:** Build an automated evaluation suite running 1,000 synthetic financial queries against new system prompt variations. Any commit resulting in `false_refusal_rate > 0.1%` automatically blocks deployment.

---

### 7. Interview Delivery Script & Rubric
- **Interviewer Opening:** *"Wealth advisors across the country are complaining that the assistant suddenly refuses to answer routine bond portfolio questions, calling them market manipulators. Diagnose the incident."*
- **Candidate Grading Rubric:**
  - **Weak Candidate:** Assumes the LLM needs to be jailbroken or that prompt wording needs to be softened.
  - **Strong Candidate:** Inspects recent Git commits, correlates the legal disclaimer with the refusal spike, and identifies that the safety filter is reading the system prompt.
  - **Staff Candidate:** Formulates the Zero-Trust Quarantine model, explains why input classifiers must never inspect concatenated system prompts, implements isolated input/output guardrail pipelines, and institutes automated false-refusal regression testing in CI.

---

## 📋 Comprehensive Incident Diagnostic Summary Table

| Incident Drill | Primary Vulnerability | Red Herring Trap | Staff Diagnostic Hallmark | Key Architectural Fix |
|---|---|---|---|---|
| **1. Table Omission** | Ingestion character split slicing table rows + silent prompt truncation. | LLM temperature / hallucination. | Auditing token budgets and raw chunk boundaries; inspecting OTel trace flags. | Table-aware AST chunker + header propagation + fail-fast budget exceptions. |
| **2. Cross-Tenant Bleed** | Global vector similarity cache lookup without tenant filter tag. | Vector DB index bug or GPU memory leak. | Recognizing 4ms cache hit latency in logs; verifying Redis search filter syntax. | Cryptographic tenant salt + mandatory Redis tag pre-filtering (`@tenant_id:{X}`). |
| **3. Infinite Tool Loop** | Socket read timeout mismatch on 500s + missing idempotency keys. | LLM prompt drift or Stripe outage. | Correlating client 500 timeouts with server 200 successes; identifying non-idempotent retries. | Business entity idempotency keys + status polling prior to retry + hard turn limits. |
| **4. Latency Explosion** | Sequential Python loop of cross-encoder GPU forward passes. | vLLM KV-cache pressure or vector DB lock. | Identifying 45k tiny CUDA kernel launches per sec and `cudaStreamSynchronize` stalls. | Batched tensor inference (`batch_size=32`) + candidate pruning + TensorRT/FP16. |
| **5. Safety Refusal Spike** | Input guardrail classifier evaluating concatenated system prompt with disclaimer. | Adversarial jailbreak attack or model weight drift. | Inspecting the exact input payload fed into safety model; spotting compliance keywords. | Dual-path quarantine architecture: evaluate untrusted user input in strict isolation. |
