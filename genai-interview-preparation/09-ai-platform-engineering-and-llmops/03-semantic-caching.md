# Module 15: Semantic Caching & Multi-Tenant Boundaries

- **Track:** Round 3 (GenAI System Optimization)
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 2.5 hours
- **Prerequisites:** Module 01 (RAG Architecture), Module 04 (Vector Geometry), Distributed Caching (Redis)
- **Authoritative Resources:**
  - *Redis Technical Documentation* - [Semantic Caching with Redis Vector Search](https://redis.io/docs/latest/develop/interact/search-and-query/advanced-concepts/vectors/) (Verified: 2026-10-10)
  - *GPTCache Project* - [A Library for Creating Semantic Cache for LLM Queries](https://github.com/zilliztech/GPTCache) (Verified: 2026-10-10)

---

## A. Interview Question

> **"How does Semantic Caching differ from traditional exact-match caching? What are the architectural mechanics of calibrating similarity thresholds, and what are the catastrophic failure modes—specifically regarding multi-tenant data leakage, authorization bypass, and semantic false positives—in an enterprise banking or healthcare environment?"**

- **Difficulty Tier:** Senior / Staff Architect
- **Competency Evaluated:** Semantic vs Deterministic Caching, Cosine Cliff Calibration, Multi-Tenant Security Isolation, Cache Poisoning & Invalidation Protocols.

---

## B. Short Interview-Ready Answer

### 1. 30-Second Spoken Pitch (The Opening Hook)
> "Exact-match caching fails on LLM workloads because users phrase identical questions with different words. **Semantic Caching** embeds the query and matches against cached query vectors using an ANN index. If cosine similarity exceeds threshold `tau` (e.g. 0.96), it returns the cached response in under 20ms at zero token cost, bypassing retrieval and generation entirely."

### 2. 60-Second Architectural Deep-Dive (Unpack If Not Interrupted)
> "However, semantic caching introduces severe enterprise security and correctness hazards:
> 1. **Semantic False Positives:** A query like *'Is dental covered?'* vs *'Is dental covered for dependents?'* might score 0.91 similarity and return the wrong answer if the threshold is set too low.
> 2. **Authorization & Multi-Tenant Bypass:** Caching a privileged response (e.g., an executive query) and serving it to an unprivileged user or another corporate tenant.
> 
> In production, we enforce **Compound Tenant Cache Keys**:
> `Cache_Key = HMAC_SHA256(Tenant_ID + User_Role + Document_Corpus_Version)`.
> We evaluate semantic similarity ONLY within the exact same security partition, enforce a tight threshold (`tau >= 0.96`), and invalidate caches atomically whenever the document corpus version hash changes."

### 3. Senior Bottom-Line
> "Never share a semantic cache across tenant or authorization boundaries, and keep your similarity threshold above 0.95 to prevent semantic false positives."

---

## C. First-Principles Explanation

### 1. Exact-Match Caching vs. Semantic Caching

```
EXACT-MATCH CACHING (Deterministic):
Query 1: "What is my auto deductible?" ──► SHA256: 0x9f8a... ──► Cache MISS (Generates & Stores)
Query 2: "What is my car deductible?"  ──► SHA256: 0x1b2c... ──► Cache MISS! (Zero Hit Rate!)

SEMANTIC CACHING (Probabilistic Geometric Proximity):
Query 1: "What is my auto deductible?" ──► Embed u ──► Vector Index: Stores (u, Response)
Query 2: "What is my car deductible?"  ──► Embed v ──► cos(u, v) = 0.97 > 0.96 ──► Cache HIT!
                                                        (Bypasses RAG & LLM entirely; 12ms!)
```

---

### 2. The Cosine Threshold Cliff (`tau`)

Choosing the cosine similarity threshold `tau` for semantic cache hits is an empirical precision-recall trade-off:

```
┌────────────────────────────────────────────────────────────────────────┐
│                   THE COSINE SIMILARITY THRESHOLD CLIFF                │
├────────────────────┬────────────────────┬──────────────────────────────┤
│ THRESHOLD (τ)      │ CACHE HIT RATE     │ RISK OF SEMANTIC CORRUPTION  │
├────────────────────┼────────────────────┼──────────────────────────────┤
│ τ = 0.85 – 0.89    │ High (~35%–45%)    │ EXTREME: High false-positive │
│                    │                    │ rate; serves opposite answers│
│                    │                    │                              │
│ τ = 0.90 – 0.94    │ Moderate (~20%–25%)│ MODERATE: Subtle modifiers   │
│                    │                    │ (dates, names) are ignored   │
│                    │                    │                              │
│ τ = 0.96 – 0.98    │ Lower (~10%–18%)   │ MINIMAL: High safety; catches│
│ (Enterprise Std)   │                    │ genuine rephrasings & typos  │
└────────────────────┴────────────────────┴──────────────────────────────┘
```

#### Why `tau = 0.88` Fails Catastrophically:
- **Query 1:** *"Can I renew my commercial lease before January 1st?"*
- **Query 2:** *"Can I renew my commercial lease after January 1st?"*
- In 1536-dimensional embedding space, these queries share 90% of their vocabulary and structural syntax. Their cosine similarity is often **0.91**!
- If `tau = 0.88`, Query 2 triggers a Cache Hit and returns the answer for Query 1, reversing the legal advice.
- **Enterprise Rule:** For legal, financial, and healthcare RAG, never set `tau < 0.96`.

---

### 3. The Enterprise Vulnerability: The Multi-Tenant Auth Leak

Why is standard semantic caching dangerous out of the box?

```
┌────────────────────────────────────────────────────────────────────────┐
│                      THE MULTI-TENANT CACHE LEAK                       │
├────────────────────────────────────────────────────────────────────────┤
│ 1. Alice (Finance Director, Tenant A) asks:                            │
│    "What is the Q3 operating margin for our client accounts?"          │
│ 2. System retrieves confidential Q3 financials; LLM generates answer:   │
│    "Tenant A's operating margin in Q3 was 24.2%."                      │
│ 3. Semantic Cache stores:                                              │
│    Key = Vector("What is the Q3 operating margin for our client?")     │
│    Value = "Tenant A's operating margin in Q3 was 24.2%."              │
│                                                                        │
│ 4. Bob (Junior Intern, Competitor Tenant B) asks 5 minutes later:      │
│    "What is the Q3 operating margin for client accounts?"              │
│ 5. NAIVE CACHE: cos(u_Alice, u_Bob) = 0.98 -> CACHE HIT!               │
│    Bob receives Alice's confidential internal financial figures!       │
└────────────────────────────────────────────────────────────────────────┘
```

#### The Senior Solution: Compound Cache Keys
A semantic cache key must never be a naked vector. It must be a **Composite Cryptographic Partition**:

`Cache_Key = Hash(Tenant_ID + User_Role_Group + Active_Policy_Version_ID) : Vector(Query)`

During cache lookup, the vector database applies a **mandatory hard pre-filter** on the tenant and role metadata before calculating vector similarity!

---

## D. Mental Model & Architecture

### The Physical Metaphor: The Hotel Front Desk vs. Room Keys
- **Exact-Match Cache is a Name Badge:** If your name matches the guest list letter-for-letter, you get the key. If there is a typo, you are turned away.
- **Naive Semantic Cache is a Guard Who Lets in Anyone Who 'Looks Similar':** If a stranger wears the same coat and hat as Alice, the guard hands them Alice's room key.
- **Enterprise Semantic Cache is a Biometric Safe Inside a Specific Room:** You can only enter Room 402 if you have the keycard for Room 402 (`tenant_id`), and once inside, the safe only opens if the handprint (`query_vector`) matches above 98% certainty.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    Req["👤 User Query + JWT"] --> Auth["🔒 Extract Tenant ID & Roles"]
    Auth --> Hash["🏷️ Compute Context Signature:\nHash(Tenant_ID + Role + Doc_Version)"]
    Hash --> Embed["📐 Compute Query Vector"]
    Embed --> Cache{"🔍 Search Semantic Cache\n(Filtered by Signature & Sim >= 0.96)"}
    
    Cache -->|Cache HIT| FastResp["⚡ Return Cached Answer\n(Latency: ~12ms | Cost: $0)"]
    Cache -->|Cache MISS| RAG["🔍 Execute RAG Pipeline\n(Hybrid + Rerank + LLM: ~1.2s)"]
    RAG --> Populate["💾 Store (Signature, Vector, Answer) in Cache"]
    Populate --> Resp["💬 Return Fresh Response"]

    style Req fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style Cache fill:#fff3e0,stroke:#e65100,color:#e65100
    style FastResp fill:#c8e6c9,stroke:#1b5e20,color:#003300
    style RAG fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
```

---

## E. Concrete Enterprise Scenario: Banking Wire Transfer Cutoff

### The Scenario
A customer support agent queries the treasury system:
- **Query A:** *"Can I submit an international Euro wire transfer after 3 PM today?"*
- **Query B:** *"Can I submit a domestic USD wire transfer after 3 PM today?"*

### The Naive Semantic Cache Failure:
1. Both queries have high vector similarity (`cos(u_A, u_B) = 0.92`) because both discuss wire transfers after 3 PM.
2. If similarity threshold `tau = 0.90`, Query B hits the cache populated by Query A!
3. The cached answer states: *"No, Euro wires cut off at 2:30 PM."*
4. However, domestic USD transfers are allowed until 5:00 PM! The customer's urgent wire transfer is delayed unnecessarily.

### The Remediation:
1. Increase threshold to **`tau >= 0.96`**.
2. Pre-process queries to extract **Named Entity Slots**: if the incoming query contains an entity (e.g. `currency: USD` vs `currency: EUR`) that differs from the cached entry, the cache hit is invalidated.

---

## F. Trade-offs and Architectural Alternatives

| Caching Architecture | Hit Rate on Human Queries | Risk of Serving Wrong Answer | Latency on Hit | Storage Mechanism | Implementation Complexity |
|---|---|---|---|---|---|
| **Exact-Match (Redis SHA-256)** | Very Low (<5%) | **Zero (Exact byte match)** | **Fastest (<2ms)** | Redis In-Memory KV | Negligible |
| **Normalized Exact-Match** (Strip spaces/case/stopwords) | Low (~8%–12%) | Near-Zero | Very Fast (<3ms) | Redis KV | Low |
| **Naive Semantic Caching** | High (~30%–45%) | **Extreme (Leaks data & false answers)**| Fast (~15ms) | Vector DB (HNSW) | Moderate |
| **Enterprise Partitioned Semantic Caching** | Moderate (~15%–22%) | **Minimal (Protected by tenant keys & high `tau`)** | Fast (~18ms) | Redis VSS / Milvus with hard metadata filter | Moderate-High |
| **Provider Prefix Prompt Caching (KV-Cache)** | High on multi-turn conversations (~60%–80%) | **Zero (Exact token prefix match)** | Moderate (~200ms TTFT) | GPU High Bandwidth Memory / vLLM RadixTree | Low-Moderate (Vendor API / vLLM flag) |

### Gateway Semantic Caching vs. Provider Prefix Prompt Caching (KV-Cache Reuse)

In senior technical interviews, interviewers frequently probe whether a candidate distinguishes between **Gateway-level Semantic Caching** and **Inference-level Prefix Prompt Caching**:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│               GATEWAY SEMANTIC CACHING VS. PROVIDER PREFIX PROMPT CACHING              │
└────────────────────────────────────────────────────────────────────────────────────────┘

1. Gateway Semantic Caching (Application Layer):
   Client Query ──► [ AI Gateway / Redis ] ──(Similarity >= 0.96)──► Return Stored String
                    (LLM is 100% Bypassed | Cost: $0 | Latency: ~15ms)

2. Provider Prefix Prompt Caching (GPU Serving Layer):
   Client Query ──► [ Model Serving Cluster / vLLM ]
                    ├─ Common Prefix (System Prompt, Context) ──► Reused from GPU KV-Cache
                    └─ New Dynamic User Query ──────────────────► Run Decode Phase Only
                    (LLM Generates Fresh Answer | Cost: ~80% cheaper input | Latency: ~200ms)
```

#### Detailed Architectural Comparison:

| Architectural Dimension | Gateway Semantic Caching | Provider Prefix Prompt Caching |
|---|---|---|
| **Execution Layer** | Application Gateway / In-Memory Vector DB (Redis, Qdrant) | Model Serving Engine / GPU VRAM (vLLM, SGLang, Anthropic, Gemini) |
| **Matching Mechanism** | Approximate Nearest Neighbor Vector Cosine Similarity | Exact bitwise token prefix match in RadixTree |
| **LLM Execution** | Completely bypassed (0 GPU execution) | Prefill skipped for prefix; decode phase still runs |
| **Output Freshness** | Static (returns identical previous text string) | Dynamic (generates fresh, non-deterministic completion) |
| **Personalization Support** | Poor (risks returning another user's answer) | Full (appends unique user question to cached system prompt) |
| **Failure Mode** | False positive collision returns incorrect or unauthorized answer | Cache miss falls back to standard prefill latency |
| **Ideal Workload** | High-volume read-only public queries (e.g. FAQ bots) | Multi-turn agent loops, code copilots, Contextual RAG ingestion |

#### Enterprise Multi-Tier Caching Standard:
Production architectures combine both approaches:
1. **Perimeter (Gateway):** Check Exact-Match cache, then Partitioned Semantic Cache for generic informational questions.
2. **Inference (Serving):** If cache misses, route to the inference engine where **Prefix Prompt Caching** reuses KV-cache blocks for common system prompts, tool schemas, and document reference manuals, cutting prefill compute by up to 80%.

---

## G. Senior-Engineer Perspective: Invalidation & Cache Poisoning

### 1. The Cache Invalidation Cascade
In traditional caching, updating a database row invalidates a single key: `DEL user:101`.
In semantic caching, **you cannot easily identify which historical queries are invalidated when a document changes**:
- If `Policy_Document_2024.pdf` is updated, which of the 100,000 cached query vectors depended on that document?
- **The Senior Architecture Solution (Versioned Cache Namespacing):**
  - Never try to delete individual semantic cache vectors.
  - Stamp every cache entry with a **`corpus_version_hash`**.
  - When any document in the corpus is amended, increment the global or tenant-level `corpus_version_hash`.
  - Future queries filter strictly by the *new* hash. Old cached entries are automatically orphaned and safely evicted via Redis TTL (Time-to-Live)!

### 2. Cache Poisoning Defense
If a malicious user submits an adversarial prompt that causes the LLM to hallucinate or generate unauthorized content, that toxic answer will be stored in the semantic cache, serving hundreds of subsequent innocent users.
- **The Defense:** Never cache an answer until it passes automated **Post-Generation Guardrails** (Faithfulness score `>= 0.95`, toxicity filter, PII detector). Only verified compliant responses enter the cache.

---

## H. Common Interview Follow-ups

### Follow-up 1: "How do you handle queries with temporal terms like 'yesterday', 'this quarter', or 'last week' in a semantic cache?"
- **Interviewer's Goal:** Testing understanding of time-decaying semantic validity.
- **Candidate Delivery:**
  > "Relative temporal words make answers expire immediately. If a user asks *'What were our sales yesterday?'*, caching the answer on Tuesday will serve Tuesday's sales when a user asks the identical question on Wednesday!
  > We solve this via:
  > 1. **Temporal Entity Normalization:** In our preprocessing layer, relative dates are resolved to absolute ISO dates: *'yesterday'* `->` *'2026-10-09'*.
  > 2. **Short TTL / Cache Exclusion:** Any query classified as time-dependent (containing dates, seasons, or relative markers) is stamped with `Cache-Control: no-store` or assigned a strictly bounded 1-hour TTL."

### Follow-up 2: "What is the computational overhead of semantic caching, and at what cache hit rate does it become economically beneficial?"
- **Interviewer's Goal:** Probing knowledge of unit economics and latency budgeting.
- **Candidate Delivery:**
  > "A semantic cache lookup is not free: it requires:
  > 1. One embedding model forward pass (~15ms on GPU, $0.00002).
  > 2. One vector index lookup in Redis/Qdrant (~3ms).
  > If the cache misses, we have added **18ms of pure latency overhead** to the subsequent RAG pipeline!
  > Economically:
  > - An LLM completion costs ~\`0.005–`0.02.
  > - An embedding query costs ~$0.00002.
  > - If cache hit rate is **above 5%**, the cost savings on LLM generation tokens massively outweigh the embedding lookup costs.
  > - However, if cache hit rate is <2%, the system is paying an 18ms latency tax on every request for zero benefit, and semantic caching should be disabled."

### Follow-up 3: "Why is Redis Vector Similarity Search (VSS) commonly preferred over dedicated vector databases (like Pinecone) for semantic caching?"
- **Interviewer's Goal:** Testing infrastructure component selection for low-latency caching.
- **Candidate Delivery:**
  > "Dedicated vector databases like Pinecone or Milvus are optimized for massive, persistent datasets (millions of documents) with network round-trip latencies of 15ms–40ms.
  > A cache must be **ultra-low-latency (sub-5ms)**.
  > Redis VSS runs in-memory with C-optimized speed, supports sub-millisecond key lookups alongside HNSW vector search on the same node, supports automatic TTL expiration per key, and integrates natively with existing enterprise Redis cluster deployments."

### Follow-up 4: "How do you detect that your semantic cache threshold `tau` is set too low in production?"
- **Interviewer's Goal:** Testing production feedback loop observability.
- **Candidate Delivery:**
  > "We monitor two critical telemetry signals:
  > 1. **Downstream User Feedback on Cache Hits:** Track the thumbs-down / user complaint rate segmented by `cache_hit: true` vs `cache_hit: false`. If cache hits have a higher complaint rate, false positives are occurring.
  > 2. **Shadow Evaluation:** Sample 1% of cache hits, execute the full RAG pipeline in the background asynchronously, and compute semantic similarity between the cached answer and the freshly generated answer. If divergence is high, threshold `tau` is too low and must be tightened."

### Follow-up 5: "How does Semantic Caching interact with personalized user context (e.g., 'What is my policy number?')?"
- **Interviewer's Goal:** Testing awareness of user-private versus global knowledge.
- **Candidate Delivery:**
  > "User-specific queries must **never be cached in a shared global cache**.
  > We classify queries using intent detection:
  > - **Global / Public Knowledge:** *'What are the general exclusions for flood damage?'* `->` Shared across all users in Tenant A.
  > - **Private / PII Queries:** *'What is my account balance?'* `->` Stamped with `User_ID` in the cache key, or flagged as non-cacheable (`no-cache`). Storing private PII in a shared semantic cache is a severe HIPAA / GDPR compliance violation."

---

## I. Common Mistakes and Misconceptions

### 1. Caching Raw Vector Embeddings Without Tenant Metadata
- ❌ **Inaccurate Candidate Statement:** *"We store all query vectors in a single Redis vector index and fetch the closest match."*
- ⚠️ **Why It Is Inaccurate:** This creates an immediate cross-tenant data leak vulnerability, allowing Tenant B to receive proprietary answers cached by Tenant A.
- ✅ **Technically Rigorous Delivery:** *"All cache lookups must enforce hard metadata pre-filtering on Tenant ID and User Role Group before vector distance is calculated."*

### 2. Setting a Low Similarity Threshold to Maximize Hit Rate
- ❌ **Inaccurate Candidate Statement:** *"We set our cosine similarity threshold to 0.85 so we get a 50% cache hit rate."*
- ⚠️ **Why It Is Inaccurate:** At 0.85, the cache will confuse affirmative and negative queries, serving contradictory answers and severely damaging user trust.
- ✅ **Technically Rigorous Delivery:** *"We set conservative thresholds (>=0.96) for enterprise compliance, prioritizing factual correctness over raw hit rate."*

### 3. Forgetting Cache Invalidation on Document Edits
- ❌ **Inaccurate Candidate Statement:** *"Our semantic cache has a 30-day TTL; we don't need to do anything when documents change."*
- ⚠️ **Why It Is Inaccurate:** If a legal policy or pricing schedule changes today, the system will continue serving legally inaccurate cached answers for up to 30 days!
- ✅ **Technically Rigorous Delivery:** *"We namespace cache keys with a corpus version hash, ensuring that document updates immediately orphan and invalidate historical cache entries."*

---

## J. Practical Exercise: Secure Multi-Tenant Semantic Cache

### Scenario
Implement a Python class `SecureSemanticCache` that:
1. Constructs a compound cache partition key: `tenant_id:role_hash:corpus_version`.
2. Evaluates incoming query vectors against cached vectors strictly within the same partition.
3. Enforces a strict cosine similarity threshold `tau = 0.96`.
4. Demonstrates that queries from Tenant B or users with different roles **never** trigger a cache hit, even with identical query text.

---

### Benchmark Solution

```python
import numpy as np
import hashlib
from typing import Dict, List, Optional

class SecureSemanticCache:
    def __init__(self, similarity_threshold: float = 0.96):
        self.similarity_threshold = similarity_threshold
        # In-memory storage partitioned by compound key
        # Partition Key -> List of (query_vector, answer_text)
        self.partitions: Dict[str, List[dict]] = {}

    @staticmethod
    def _create_partition_key(tenant_id: str, role: str, corpus_version: str) -> str:
        """Constructs an immutable compound security boundary."""
        role_hash = hashlib.sha256(role.encode()).hexdigest()[:8]
        return f"{tenant_id}:{role_hash}:{corpus_version}"

    def get(self, query_vec: np.ndarray, tenant_id: str, role: str, corpus_version: str) -> Optional[dict]:
        """
        Looks up cached answer strictly within the authenticated partition.
        """
        partition_key = self._create_partition_key(tenant_id, role, corpus_version)
        entries = self.partitions.get(partition_key, [])

        best_score = -1.0
        best_answer = None

        for entry in entries:
            cached_vec = entry["vector"]
            # Cosine similarity on unit vectors is Dot Product!
            sim = float(np.dot(query_vec, cached_vec))
            if sim > best_score:
                best_score = sim
                best_answer = entry["answer"]

        if best_score >= self.similarity_threshold:
            return {"hit": True, "similarity": round(best_score, 4), "answer": best_answer}

        return {"hit": False, "similarity": round(best_score, 4) if best_score != -1.0 else 0.0, "answer": None}

    def put(self, query_vec: np.ndarray, answer: str, tenant_id: str, role: str, corpus_version: str):
        """Stores response strictly inside the tenant partition."""
        partition_key = self._create_partition_key(tenant_id, role, corpus_version)
        if partition_key not in self.partitions:
            self.partitions[partition_key] = []

        self.partitions[partition_key].append({
            "vector": query_vec,
            "answer": answer
        })

# Verification Run
if __name__ == "__main__":
    cache = SecureSemanticCache(similarity_threshold=0.96)

    # Simulated unit vector for Query: "What is the medical deductible?"
    vec_q1 = np.array([0.90, 0.43, 0.05])
    vec_q1 = vec_q1 / np.linalg.norm(vec_q1)

    # 1. Tenant A (Executive Role, Version 1) populates cache
    cache.put(
        query_vec=vec_q1,
        answer="Tenant A Executive Deductible is $0 under VIP plan.",
        tenant_id="tenant_A",
        role="executive",
        corpus_version="v1"
    )

    # 2. Similar query from SAME Tenant A (Executive, Version 1) -> MUST HIT!
    vec_q2 = np.array([0.91, 0.41, 0.06])  # Very close phrasing
    vec_q2 = vec_q2 / np.linalg.norm(vec_q2)

    res_hit = cache.get(vec_q2, tenant_id="tenant_A", role="executive", corpus_version="v1")
    print("--- TEST 1: SAME TENANT / ROLE ---")
    print(res_hit)
    assert res_hit["hit"] is True

    # 3. IDENTICAL query from Tenant B (Competitor) -> MUST MISS!
    res_tenant_b = cache.get(vec_q1, tenant_id="tenant_B", role="executive", corpus_version="v1")
    print("\n--- TEST 2: COMPETITOR TENANT B ACCESS ---")
    print(res_tenant_b)
    assert res_tenant_b["hit"] is False, "CRITICAL SECURITY LEAK: Tenant B received Tenant A's cached data!"

    # 4. Same Tenant A, but Junior Employee Role -> MUST MISS!
    res_junior = cache.get(vec_q1, tenant_id="tenant_A", role="junior_staff", corpus_version="v1")
    print("\n--- TEST 3: PRIVILEGE ESCALATION CHECK ---")
    print(res_junior)
    assert res_junior["hit"] is False, "AUTHORIZATION LEAK: Junior staff received executive cached response!"

    # 5. Corpus Version Updated to 'v2' -> MUST MISS (Automatic Invalidation)
    res_v2 = cache.get(vec_q1, tenant_id="tenant_A", role="executive", corpus_version="v2")
    print("\n--- TEST 4: VERSION INVALIDATION CHECK ---")
    print(res_v2)
    assert res_v2["hit"] is False, "STALE CACHE LEAK: Old version response served after corpus update!"

    print("\n[SUCCESS] Multi-tenant boundaries, RBAC isolation, and version invalidation verified.")
```

---

## K. Revision Notes (Rapid-Recall Deck)

### Key Takeaways
1. **Semantic Caching Replaces Exact Hash:** Uses vector proximity to catch rephrasings; drops latency to sub-20ms and token costs to $0.
2. **Never Cache Naked Vectors:** Always partition cache keys by `Tenant_ID + Role_Hash + Corpus_Version_Hash`.
3. **The Cosine Cliff:** Setting threshold `tau < 0.96` introduces semantic false positives (confusing affirmative and negative queries).
4. **Invalidate by Namespacing:** Increment the corpus version hash to invalidate all historical cached responses instantly without expensive index scans.

### Important Distinctions
- **Exact-Match vs. Semantic Cache:** Exact requires 100% identical byte string (SHA-256); Semantic matches conceptual vector angle.
- **Latency Overhead vs. Hit Savings:** Cache lookups add an 18ms latency tax on misses; cache hits save 1,500ms+ and eliminate LLM API bills.

### Compact Mental Model
> *"A semantic cache is a biometric hotel safe: you must be in the correct room (tenant ID) with the correct authorized badge (role hash) before the fingerprint scanner (query vector) will open the safe."*

### 5 Rapid-Recall Questions

1. **Q: Why does traditional exact-match caching fail in LLM applications?**  
   *A:* Users express the exact same question using varied vocabulary, synonyms, and syntax, resulting in a near-zero exact-hash hit rate.

2. **Q: What is a Semantic False Positive in semantic caching?**  
   *A:* When two queries sound very similar in vocabulary but require opposite answers (e.g. asking about policy rules with or without an exclusion), causing the cache to serve the wrong answer.

3. **Q: What is the risk of using a global vector cache across enterprise corporate tenants?**  
   *A:* Cross-tenant data leakage: Tenant B's queries can trigger cache hits that expose Tenant A's private confidential responses.

4. **Q: How do you invalidate a semantic cache when an underlying policy document is updated?**  
   *A:* Include a `corpus_version_hash` in the composite cache key; incrementing the hash automatically isolates and invalidates all prior cached entries.

5. **Q: What is the recommended minimum cosine similarity threshold for enterprise semantic caching?**  
   *A:* `tau >= 0.96` to prevent semantic false positives and subtle modifier mismatches.

### Spaced-Revision Checklist
- [ ] **24 Hours After Study:** Write down the 4 components of an enterprise compound cache key.
- [ ] **3 Days After Study:** Deliver Section B (Short Spoken Answer) aloud in under 90 seconds.
- [ ] **7 Days After Study:** Review Section C (The Cosine Threshold Cliff) and Section G (Cache Invalidation).
- [ ] **30 Days After Study:** Re-run the `SecureSemanticCache` exercise in Section J.
