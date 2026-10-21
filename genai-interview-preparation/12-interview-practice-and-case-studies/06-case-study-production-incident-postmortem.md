# Case Study CS-02: Severity-1 Outage Incident Post-Mortem

- **Incident Classification:** Severity-1 (Production Outage & Security Breach)
- **Impact Summary:** 8.2-second p95 latency spike, 504 Gateway Timeouts on 14% of requests, and a cross-tenant data leak affecting two enterprise corporate tenants.
- **Incident Duration:** 1 hour 42 minutes (Detection to Full Remediation)
- **Root Causes:**
  1. Unpartitioned Semantic Cache configuration allowing cross-tenant similarity hits.
  2. Unbounded Parent Chunk Hydration combined with sequential Cross-Encoder reranking causing GPU thread starvation and memory-bandwidth exhaustion.

---

## 1. Executive Incident Summary

On October 4th, at 09:15 EST, the enterprise knowledge platform experienced a cascading Severity-1 outage following the deployment of Release `v2.4.0`.
- **User Symptom:** Interactive customer support agents experienced frozen screens, with p95 response latencies surging from 950ms to **8,200ms**, accompanied by widespread HTTP 504 gateway timeout errors.
- **Security Breach:** A claims examiner from Tenant `BetaCorp` submitted a compensation question and received confidential executive severance package guidelines belonging to Tenant `AlphaCorp`.

---

## 2. Forensic Timeline of the Incident

```
INCIDENT TIMELINE (ALL TIMES IN EST):
09:00 - Release v2.4.0 deployed to production cluster via rolling update.
09:15 - Latency alert triggers: p95 duration exceeds 3,000ms SLA.
09:22 - Error rate spikes: 504 Gateway Timeouts reach 14% of incoming traffic.
09:34 - Security Incident Ticket SEC-9021 opened: Tenant BetaCorp reports seeing AlphaCorp data.
09:40 - Incident Commander declares SEV-1; halts deployment and initiates bridge.
09:48 - Root Cause 1 identified: Global Redis vector cache enabled without tenant hashing.
09:52 - Emergency Action 1: Semantic Cache disabled cluster-wide via Redis feature flag.
        Cross-tenant data leakage halted immediately.
10:15 - Root Cause 2 identified: Parent-child chunk deduplication missing; 12,000-token 
        prompts causing GPU prefill thread starvation in vLLM serving pods.
10:28 - Emergency Action 2: Deployed hotfix capping injected parent chunks to top-3 unique IDs.
10:42 - Cluster health metrics return to baseline: p95 latency drops to 980ms; error rate = 0.00%.
```

---

## 3. Root Cause Technical Deconstruction

### Root Cause 1: The Unpartitioned Semantic Cache (Security Leak)
In Release `v2.4.0`, a performance optimization introduced **Semantic Caching** in Redis to reduce LLM API bills.
- **The Defective Code:**
  ```python
  # DEFECTIVE IMPLEMENTATION IN v2.4.0
  def check_cache(query_vector):
      # Bug: Queried raw vector index without tenant metadata pre-filtering!
      hit = redis_vss.search(query_vector, threshold=0.89)
      return hit.response if hit else None
  ```
- **The Failure Sequence:**
  1. At 09:08, an authorized HR Director from `AlphaCorp` asked: *"What is the standard severance multiplier for senior executives?"*
  2. The system retrieved AlphaCorp's confidential board resolution: *"3.5x annual base salary plus unvested equity acceleration."*
  3. The response was stored in the semantic cache keyed **solely by the query embedding vector**.
  4. At 09:31, a junior claims examiner from `BetaCorp` asked: *"What is the standard severance multiplier for senior managers?"*
  5. The query vector matched with a cosine similarity of `0.92 > 0.89`.
  6. The cache returned AlphaCorp's confidential severance figures to BetaCorp's employee!

---

### Root Cause 2: Unbounded Context & Sequential GPU Starvation (Latency Spike)
Simultaneously, `v2.4.0` refactored chunking from fixed 512-token chunks to a **Parent-Child Hierarchical model** (Parent: 1,024 tokens, Child: 128 tokens).
- **The Defective Code:**
  ```python
  # DEFECTIVE RETRIEVAL LOGIC
  retrieved_children = vector_db.search(query, top_k=50)

  # Bug 1: Loop over 50 candidates sequentially on GPU!
  for child in retrieved_children:
      score = cross_encoder.predict(query, child.text) # 50 sequential GPU kernel launches!

  # Bug 2: Missing Parent Deduplication!
  parent_contexts = []
  for child in top_10_reranked:
      parent_contexts.append(fetch_parent(child.parent_id)) # Injected 10x 1024-token parents!
  ```

#### The Latency Cascade:
1. **Reranker Bottleneck:** The cross-encoder ran in a sequential Python loop across 50 items. Sequential host-to-device transfers consumed **850ms** per request, saturating the GPU compute queue.
2. **Context Window Bloat:** Because multiple child chunks originated from the same parent documents, the prompt assembly engine injected 10 duplicate and near-duplicate parent blocks, bloating the prompt context to **over 10,000 tokens**.
3. **vLLM Prefill Starvation:** Processing 10,000 prefill prompt tokens overwhelmed the GPU VRAM KV-cache allocation. Requests queued up in the vLLM scheduler, driving p95 Time to First Token (TTFT) from 300ms to **6,500ms**, triggering 504 Gateway Timeouts across the ingress reverse proxy.

---

## 4. OpenTelemetry Forensic Trace Waterfall

```
FORENSIC OTEL TRACE DUMP (SPAN DURATION ANALYSIS):
Trace ID: 0x4a89bc2190f
Total Request Duration: 8,240ms [CRITICAL SLA BREACH]

├─ api.gateway.auth: 12ms
├─ cache.semantic_lookup: 18ms [RETURNED CROSS-TENANT DATA!]
├─ retrieval.dense_hnsw: 42ms
├─ retrieval.sparse_bm25: 35ms
├─ reranker.cross_encoder_loop: 890ms [BOTTLENECK: Sequential Python loop]
├─ prompt.assembly: 8ms [INJECTED 10,240 TOKENS (UNBOUNDED DUPLICATES)]
├─ llm.serving.queue_wait: 4,850ms [BOTTLENECK: vLLM scheduler starved]
├─ llm.ttft.prefill: 1,820ms [BOTTLENECK: 10k token KV-cache compute]
└─ llm.stream.generation: 565ms
```

---

## 5. Architectural Remediation & Permanent Safeguards

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart LR
    subgraph Safeguards ["🚀 Permanent Production Invariants"]
        I1["🔒 Invariant 1: Compound Cache Key\nHash(Tenant + Role + Version)"]
        I2["🛡️ Invariant 2: Single-Stage Filtered HNSW\n(Strict Pre-Filter)"]
        I3["📦 Invariant 3: Parent Deduplication\n(Max 3 Unique Parents <= 1.5k tok)"]
        I4["⚡ Invariant 4: Batched GPU Reranking\n(Single Tensor Forward Pass)"]
    end

    Safeguards --> Target["🎯 Target SLA Restored:\np95 < 980ms | Zero Leakage Guarantee"]

    style Safeguards fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style Target fill:#c8e6c9,stroke:#1b5e20,color:#003300
```

### Remediation 1: Cryptographic Compound Cache Keys
Rewrote the semantic cache service to enforce strict tenant isolation:
```python
# PERMANENT PRODUCTION FIX
def create_secure_cache_key(tenant_id: str, role_hash: str, version: str) -> str:
    return f"cache:{tenant_id}:{role_hash}:{version}"

# Lookup enforces hard partition isolation in Redis
cached_hit = redis_vss.search(
    vector=query_vector,
    filter_expression=f"@partition:{{{create_secure_cache_key(tenant_id, role, version)}}}",
    threshold=0.97  # Tightened from 0.89 to 0.97!
)
```

### Remediation 2: Parent Deduplication & Context Clamping
Implemented an in-memory parent deduplication filter:
```python
# PARENT DEDUPLICATION & TOKEN BUDGET CLAMP
unique_parents = {}
for child in reranked_children:
    if child.parent_id not in unique_parents:
        unique_parents[child.parent_id] = fetch_parent(child.parent_id)
    if len(unique_parents) >= 3:  # Hard limit: maximum 3 unique parent blocks
        break

total_tokens = sum(p.token_count for p in unique_parents.values())
assert total_tokens <= 1800, "Context budget violation!"
```
- **Outcome:** Prompt token count dropped from 10,240 tokens to **1,450 tokens**, cutting LLM TTFT from 1,820ms to **240ms**.

### Remediation 3: Tensor Batching on the Cross-Encoder
Replaced the sequential loop with a single batched tensor forward pass:
```python
# BATCHED GPU FORWARD PASS
pairs = [[query, child.text] for child in retrieved_children[:40]]
scores = cross_encoder.predict(pairs, batch_size=40)  # Single GPU kernel launch!
```
- **Outcome:** Reranking latency dropped from 890ms to **38ms**.

---

## 6. Post-Mortem Action Items & Invariants

| Action Item | Owner | Target Completion | Verification Gate |
|---|---|---|---|
| Enforce automated Multi-Tenant Pentest in CI/CD (Attempting cross-tenant vector hits). | Security Eng | Sprint 42 | PR blocked if cross-tenant hit succeeds |
| Add OpenTelemetry Alert: `llm.prompt_tokens > 2000`. | Observability | Sprint 42 | PagerDuty SEV-2 alert on context bloat |
| Deploy Redis Circuit Breaker: Auto-disable cache if error rate `> 0.5%`. | Platform Eng | Sprint 42 | Automated canary test |
| Tighten universal semantic cache threshold to `tau >= 0.97`. | AI Platform | Completed | Verified in production |
