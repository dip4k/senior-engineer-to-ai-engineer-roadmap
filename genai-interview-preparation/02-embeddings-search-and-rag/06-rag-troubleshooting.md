# Module 06: Production RAG Troubleshooting & Root-Cause Attribution

- **Track:** Round 1 (RAG Fundamentals)
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 2.5 hours
- **Prerequisites:** Modules 01 through 05
- **Authoritative Resources:**
  - *Barnett et al. (2024)* - [Seven Failure Points When Engineering a Retrieval Augmented Generation System](https://arxiv.org/abs/2401.05856) (Verified: 2026-10-10)
  - *Es et al. (2023)* - [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217) (Verified: 2026-10-10)

---

## A. Interview Question

> **"A production enterprise RAG system in your company has a 16% failure rate: users report confident hallucinations, missing answers, and wrong policy version citations. Walk me through your systematic root-cause attribution workflow. How do you isolate whether the root cause is parsing, chunking, metadata filtering, embedding geometry, ANN index recall, cross-encoder reranking, or LLM generation?"**

- **Difficulty Tier:** Senior / Staff Architect
- **Competency Evaluated:** Production Observability, Distributed Tracing, Failure Attribution Decision Trees, Stage-by-Stage Isolation, Remediation Engineering.

---

## B. Short Interview-Ready Answer

### 1. 30-Second Spoken Pitch (The Opening Hook)
> "When diagnosing production RAG failures, I never guess or blindly swap models. I execute a **Binary Stage Isolation Protocol**: Did the failure happen in **Retrieval** (was the required evidence absent from the prompt?) or in **Generation** (was the evidence present in the prompt, but the LLM hallucinated anyway?)."

### 2. 60-Second Architectural Deep-Dive (Unpack If Not Interrupted)
> "If the ground-truth evidence was **absent** from the context window:
> 1. *Metadata pre-filter bug:* Check if tenant or document version predicates prematurely dropped the chunk.
> 2. *Reranker pruning:* Check if the cross-encoder pruned a valid chunk between top 50 and top 5.
> 3. *ANN index miss:* Check if HNSW search radius (`ef_search`) was too low, missing the candidate.
> 4. *Ingestion/Parsing corruption:* Inspect source PDF parsing to see if table formatting or sentence boundaries were severed.
> 
> If the ground-truth evidence was **present** in the context window:
> 1. *Lost-in-the-Middle:* Check if the evidence was buried in the center of a long prompt context.
> 2. *Contextual contradiction:* Check if multiple retrieved chunks had conflicting statements.
> 3. *Weak prompt grounding:* Check if the prompt lacked negative constraints and XML citation rules."

### 3. Senior Bottom-Line
> "Always inspect the raw prompt context sent to the LLM before touching hyperparameters; that single log line tells you whether to debug retrieval or prompt engineering."

---

## C. First-Principles Explanation: The 7-Stage Diagnostic Protocol

A production RAG failure is rarely monolithic. It maps to exactly one of seven discrete pipeline stages:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    Start["🚨 Bug Report: Bad Answer"] --> Q1{"🧠 Is Correct Evidence in the LLM Prompt?"}
    
    Q1 -->|NO: Retrieval Failure| RetTree["🔍 Trace Backward in Retrieval Stack"]
    Q1 -->|YES: Generation Failure| GenTree["🤖 Inspect Generation & Prompt"]

    RetTree --> R1{"🔢 Did Vector DB retrieve chunk in Top 50?"}
    R1 -->|YES| Pruned["⚠️ Stage 6: Reranker Pruning (False Negative)"]
    R1 -->|NO| R2{"🔢 Does Exact k-NN find it while HNSW misses?"}
    
    R2 -->|YES| ANN["⚠️ Stage 5: ANN Index Recall Loss (Low efSearch)"]
    R2 -->|NO| R3{"🔍 Did Hard Pre-Filter exclude it?"}
    
    R3 -->|YES| Filter["⚠️ Stage 3: Metadata / ACL Filtering Trap"]
    R3 -->|NO| R4{"🔍 Is Cosine Similarity between Query & Chunk < 0.65?"}
    
    R4 -->|YES| Embed["⚠️ Stage 4: Embedding Semantic Gap / OOV Term"]
    R4 -->|NO| R5{"🗄️ Is Chunk Text Severed or Missing Table Header?"}
    
    R5 -->|YES| Chunk["⚠️ Stage 2: Chunking Boundary Truncation"]
    R5 -->|NO| Parse["⚠️ Stage 1: Document OCR / Parsing Corruption"]

    GenTree --> G1{"🧠 Did LLM invent facts not in context?"}
    G1 -->|YES| Hallucinate["⚠️ Stage 7a: Hallucination / Missing Refusal Rule"]
    G1 -->|NO| Middle["⚠️ Stage 7b: Lost-in-the-Middle / Context Overflow"]

    style Start fill:#ffebee,stroke:#c62828,color:#b71c1c
    style RetTree fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style GenTree fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
```

---

### Detailed Stage-by-Stage Diagnostics

#### Stage 1: Parsing & Ingestion Corruption
- **Symptom:** Chunk text in the database contains scrambled characters, flattened table cells, or missing words.
- **Root Cause:** Naive PDF extraction interwove two-column text, or OCR confidence failed on low-DPI scanned invoices.
- **Verification:** Inspect raw text in the database record for `chunk_id`. Compare visually against the original PDF page.
- **Fix:** Deploy layout-aware table extraction (HTML tables) and pre-classify scanned vs digital pages.

#### Stage 2: Chunking Boundary Severing
- **Symptom:** A policy rule is retrieved, but the exception clause that reverses its meaning was split into the subsequent chunk and missed.
- **Root Cause:** Fixed-size chunking cut text mid-sentence or mid-clause.
- **Verification:** Search for the neighboring text in the original document; check if the sentence was sliced across chunk IDs.
- **Fix:** Implement Recursive Character Chunking with sentence boundaries, or deploy Parent-Child hierarchical chunking.

#### Stage 3: Metadata & Security Pre-Filter Trap
- **Symptom:** Document exists in the database and has high vector similarity, but retrieval returns 0 results.
- **Root Cause:** The query pre-filter applied an overly restrictive predicate (e.g. `policy_year == 2024` on a policy amended in late 2023, or user lacked `acl_group`).
- **Verification:** Run the vector query with filters removed. If the document appears at Rank 1, the filter predicate is the culprit.
- **Fix:** Fix upstream identity claims mapping or implement fallback query relaxation for non-sensitive temporal attributes.

#### Stage 4: Embedding Semantic Gap & OOV Vocabulary
- **Symptom:** Unfiltered exact search ranks the relevant chunk at Rank 240 (similarity < 0.55).
- **Root Cause:** The query contains proprietary acronyms, alphanumeric error codes (e.g. `ERR-9021`), or company slang not present in the general-purpose embedding model's pretraining data.
- **Verification:** Compute cosine similarity between the query and the exact ground-truth passage. If score < 0.60, the embedding space is blind to this topic.
- **Fix:** Implement Hybrid Search (BM25 sparse search) to catch the exact token, or fine-tune the embedding model with Triplet Loss.

#### Stage 5: Approximate Nearest Neighbor (ANN) Recall Loss
- **Symptom:** An exact brute-force search finds the document at Rank 2, but HNSW index search places it at Rank 85 or misses it entirely.
- **Root Cause:** HNSW exploration parameter `efSearch` is too low, or graph edges were fragmented by frequent in-place deletes.
- **Verification:** Execute brute-force exact k-NN on the raw vectors. Compute Recall@50:
  `Recall = Count(ANN_hits in Exact_hits) / 50`. If Recall < 0.90, the index is misconfigured.
- **Fix:** Increase `efSearch` from 16 to 64; trigger an offline graph re-indexing/compaction job.

#### Stage 6: Cross-Encoder Reranker Pruning (False Negative)
- **Symptom:** The document appears at Rank 12 in the HNSW candidate pool, but drops to Rank 45 after the Cross-Encoder reranker.
- **Root Cause:** The Cross-Encoder model was trained on general QA (MS MARCO) and misinterprets domain-specific legal or financial sentence structures as irrelevant.
- **Verification:** Log the full top-50 candidate list before and after reranking with raw cross-encoder confidence scores.
- **Fix:** Re-tune the reranker threshold, or fine-tune the cross-encoder on domain-specific query-passage pairs.

#### Stage 7: LLM Generation Failure & Hallucination
- **Symptom:** The exact ground-truth passage is present in the prompt (top 3 chunks), but the LLM answers incorrectly or claims it cannot find the information.
- **Root Causes:**
  1. **Lost-in-the-Middle:** Chunk was placed in position 7 of 10 in a 12,000-token prompt.
  2. **Parametric Override:** The model's internal pretraining weights have a strong statistical bias that contradicts the retrieved context.
  3. **Vague Instructions:** System prompt failed to instruct: *"Answer strictly from context; do not use external assumptions."*
- **Verification:** Test the LLM with a minimal prompt containing ONLY the ground-truth chunk and the question. If it answers correctly, context bloat or positioning was the failure.
- **Fix:** Prune prompt context to top-3 chunks; place key evidence at the top or bottom of the context block; harden system prompt grounding rules.

---

## D. Mental Model & Architecture

### The Systems Analogy: Microservice Trace Debugging
Debugging RAG is identical to **debugging an HTTP 500 error in a Microservice Distributed Architecture**:
- You don't start by modifying database schemas.
- You pull the distributed trace (Jaeger/OpenTelemetry) and inspect the span status codes sequentially:
  `API Gateway -> Auth Service -> Cache Layer -> Database Index -> Service Logic`.
- In RAG, the trace spans are:
  `Parser -> Chunker -> Pre-Filter -> Vector ANN -> Reranker -> Context Window -> LLM Decoder`.

---

## E. Concrete Enterprise Scenario: Banking Wire Transfer Policy Incident

### The Incident
An international business client queries the corporate banking knowledge portal:
> **User Query:** *"What is the wire transfer cutoff time for outgoing Euro transfers from London to Frankfurt?"*
> **System Response:** *"The wire transfer cutoff time for outgoing Euro transfers is **5:00 PM GMT**."*
> **Ground Truth Fact:** Under the 2024 revised Treasury Operations Manual, Euro SEPA transfers cut off at **2:30 PM GMT**, whereas USD transfers cut off at 5:00 PM GMT.
> **Result:** The client submitted a 10M Euro transfer at 3:15 PM expecting same-day settlement. The transfer was delayed overnight, causing financial damages and a formal regulatory complaint.

### The Forensic Walkthrough

```
INVESTIGATION LOG:
[Step 1: Check Prompt Payload in OpenTelemetry Span]
Inspect LLM Input Prompt:
Context Chunks Injected:
- Chunk 1: "Treasury Ops Manual - Domestic GBP: Cutoff is 4:30 PM GMT."
- Chunk 2: "Treasury Ops Manual - USD Transfers: Cutoff is 5:00 PM GMT."
- Chunk 3: "General Banking Terms: International payment processing windows."

FINDING: The correct 2024 Euro cutoff clause (Section 8.4) was NOT present in the prompt!
=> CONCLUSION: Retrieval Failure (Not an LLM hallucination; the LLM did not have the text).

[Step 2: Check Vector Search Results (Top 50)]
Query: "wire transfer cutoff time for outgoing Euro transfers London Frankfurt"
- Dense Vector Hits: Chunks 1, 2, 3, 49, 82...
- Was Section 8.4 in the Top 50? YES, at Rank 38.

FINDING: Section 8.4 WAS found by vector search at Rank 38!
=> CONCLUSION: Failure occurred between Vector Retrieval and Prompt Injection.

[Step 3: Check Cross-Encoder Reranker Span]
Top 50 candidates were passed to the Cross-Encoder.
- Section 8.4 score: 0.12 (Pruned! Cutoff threshold was top 3).
Why did the reranker score it so low?
Let's read Chunk 38 text:
"Section 8.4: For outgoing SEPA Euro clearing across EU jurisdictions, instructions must be received by 14:30 GMT to guarantee same-day settlement via TARGET2."

ROOT CAUSE IDENTIFIED:
The user asked for 'Euro transfers from London to Frankfurt'. 
The document used the industry terms 'SEPA Euro clearing' and 'TARGET2' with 24-hour time notation '14:30 GMT'.
The cross-encoder reranker, trained on generic web text, failed to correlate 'London to Frankfurt' with 'TARGET2 / EU jurisdictions' and scored it below generic USD transfer text!

REMEDIATION APPLIED:
1. Added query-time acronym expansion (Euro transfer -> SEPA / TARGET2).
2. Expanded Cross-Encoder input context to include parent section breadcrumbs.
3. Fine-tuned the Cross-Encoder on corporate banking treasury terminology.
```

---

## F. Trade-offs and Architectural Alternatives

| Failure Point | Naive Reaction (Wrong Approach) | Senior Engineering Remediation | Cost / Latency Impact |
|---|---|---|---|
| **Alphanumeric code missed** | Switch to a larger embedding model | Add Sparse BM25 (Hybrid Search) | +15ms latency; near-zero compute cost |
| **Table numbers scrambled** | Prompt LLM to "read tables carefully" | Deploy Layout-Aware Table Parser (HTML) | Ingestion compute increase; 0ms query latency |
| **Old policy version retrieved** | Fine-tune LLM on new policy | Enforce strict Metadata Pre-Filtering (`effective_year`) | 0ms added latency; guarantees 100% version accuracy |
| **Correct text pruned by reranker** | Increase LLM context to top-30 chunks | Fine-tune cross-encoder or adjust RRF weights | Keeps prompt small; saves LLM token costs (High Savings) |
| **LLM ignores injected chunk** | Re-run query with higher temperature | Prune context to top-3; place key facts at top/bottom | Cuts latency by 40%; eliminates Lost-in-the-Middle |

---

## G. Senior-Engineer Perspective: Automated Diagnostic Instrumentation

A senior architect implements **Automated Continuous Failure Triage** using distributed telemetry:

```python
# PRODUCTION TELEMETRY EVENT SCHEMA FOR RAG AUDITING
{
  "trace_id": "tr_9a8f21c0b3",
  "user_query": "Euro transfer cutoff London Frankfurt",
  "retrieval_metrics": {
    "dense_top_1_score": 0.84,
    "sparse_top_1_score": 14.2,
    "top_50_contains_ground_truth": true,   # Golden set verification
    "ground_truth_rank_initial": 38,
    "ground_truth_rank_reranked": 42        # Reranker regression detected!
  },
  "generation_metrics": {
    "faithfulness_score": 0.98,            # LLM was faithful to WRONG chunks
    "context_recall_score": 0.00,          # Retriever failed to deliver truth
    "answer_relevancy": 0.72
  },
  "root_cause_flag": "RETRIEVAL_RERANKER_DROP"
}
```

Whenever an answer is flagged by an end-user or evaluation suite, the automated triage worker checks:
1. `context_recall < 0.5` `->` File Jira ticket under `AI-Retrieval-Pipeline`.
2. `context_recall > 0.9 AND faithfulness < 0.7` `->` File Jira ticket under `AI-Prompt-Grounding`.

---

## H. Common Interview Follow-ups

### Follow-up 1: "How do you detect that a production RAG failure is caused by an embedding semantic gap rather than an ANN index recall drop?"
- **Interviewer's Goal:** Probing precise mathematical isolation of vector components.
- **Candidate Delivery:**
  > "We execute a **Brute-Force k-NN Bypass Test**:
  > 1. Take the query and calculate exact dot products against all raw vectors in storage, bypassing the HNSW graph entirely.
  > 2. If the ground-truth document does NOT appear in the top-50 brute-force results, the vector geometry itself failed (Embedding Semantic Gap). The model does not understand the domain vocabulary.
  > 3. If the document DOES appear in the top-50 brute-force results, but was missed by HNSW during online search, the failure is purely in the ANN index (low `efSearch` or fragmented graph edges)."

### Follow-up 2: "What is 'Parametric Override' and how do you diagnose when it occurs?"
- **Interviewer's Goal:** Testing understanding of LLM prior-weight biases vs. in-context evidence.
- **Candidate Delivery:**
  > "Parametric Override occurs when the LLM's pretraining knowledge is so strongly reinforced that it overrides explicit contradictory evidence provided in the retrieved context.
  > For example: In general world knowledge, Python arrays are 0-indexed. If a proprietary enterprise language manual specifies 1-indexing, the LLM may still generate 0-indexed examples.
  > We diagnose this by testing with synthetic entities (e.g. replacing terms with 'Project Xylophone'). If the model performs accurately with synthetic names but fails with real-world names, parametric override is confirmed. We fix it by adding strong anti-bias framing in the system prompt."

### Follow-up 3: "If user queries are frequently ambiguous (e.g. 'How do I cancel?'), where in the RAG pipeline do you intervene?"
- **Interviewer's Goal:** Testing query formulation and conversational state handling.
- **Candidate Delivery:**
  > "You must intervene at the **Pre-Retrieval Query Rewriting Layer**:
  > 1. If it is a multi-turn conversation, a lightweight model rewrites the query using conversation history into a standalone query (e.g., 'How do I cancel my Gold Health Policy?').
  > 2. If the query is fundamentally ambiguous across multiple distinct products, we execute **Clarification Abstention**: rather than guessing and retrieving random cancellation policies, the system responds: *'Are you inquiring about canceling your auto policy, life policy, or health coverage?'*"

### Follow-up 4: "How do you systematically detect and remediate 'Context Bleed' where chunks from two different policy versions are mixed in the prompt?"
- **Interviewer's Goal:** Testing metadata enforcement and temporal data hygiene.
- **Candidate Delivery:**
  > "Context Bleed happens when the retriever fetches Section 4 from the 2021 policy and Section 5 from the 2024 policy.
  > We remediate this by:
  > 1. **Temporal Clustering:** In our reranking stage, we group candidate chunks by their `document_version` or `effective_date`.
  > 2. **Single-Version Coherence Constraint:** If a query targets a current policy, all chunks must originate from the latest active version unless the user explicitly requested a historical comparison. Chunks from superseded versions are dropped before prompt assembly."

### Follow-up 5: "How does a cross-encoder cause a 'False Pruning' disaster in RAG, and how do you monitor it?"
- **Interviewer's Goal:** Testing observability of two-stage retrieval systems.
- **Candidate Delivery:**
  > "A cross-encoder scores query-document pairs. If its score distribution has a steep cliff or if its training domain lacked technical tables, it may assign an irrelevant generic chunk a score of `0.85` and the real, dense technical table a score of `0.20`.
  > We monitor this by computing the **Rank Delta (`Delta Rank`)**:
  > `Delta = Rank_initial(HNSW) - Rank_reranked(CrossEncoder)`.
  > If a chunk that was Rank 1 in hybrid BM25 drops by more than 30 positions in the cross-encoder, we log an **Anomalous Pruning Alert** for offline review."

---

## I. Common Mistakes and Misconceptions

### 1. The "Hallucination Means Bad LLM" Fallacy
- ❌ **Inaccurate Candidate Statement:** *"The LLM hallucinated, so we should fine-tune the LLM or switch from LLaMA to GPT-4o."*
- ⚠️ **Why It Is Inaccurate:** In over 80% of enterprise RAG failures, the LLM was completely faithful to the context it was given—it's just that the retriever fed it wrong, incomplete, or corrupted context!
- ✅ **Technically Rigorous Delivery:** *"We must compute Ragas Faithfulness vs Context Recall. If Context Recall is 0, no LLM on earth can answer correctly without hallucinating."*

### 2. Changing Multiple Variables Simultaneously
- ❌ **Inaccurate Candidate Statement:** *"Our search was bad, so we changed the chunk size to 256, switched from OpenAI embeddings to Cohere, and upgraded our prompt."*
- ⚠️ **Why It Is Inaccurate:** You now have no idea which change fixed or worsened the failure. You cannot attribute performance changes without controlled ablation studies.
- ✅ **Technically Rigorous Delivery:** *"We run controlled ablation experiments against our Golden Evaluation Set: isolate chunk size first; once optimized, benchmark embedding models; then calibrate reranking thresholds."*

### 3. Relying on Anecdotal User Feedback
- ❌ **Inaccurate Candidate Statement:** *"Our CEO said the bot gave a bad answer to his query, so we tweaked the system prompt to fix it."*
- ⚠️ **Why It Is Inaccurate:** Prompt tweaks designed to satisfy one executive's query frequently cause silent regressions across hundreds of other query patterns.
- ✅ **Technically Rigorous Delivery:** *"Every reported failure is turned into a regression test case added to our Golden Dataset. We only deploy prompt adjustments if the overall benchmark score improves across the entire corpus."*

---

## J. Practical Exercise: Automated Failure Attribution Engine

### Scenario
Implement a Python diagnostic function `attribute_rag_failure(trace_data)` that analyzes an OpenTelemetry trace dictionary and programmatically classifies the root cause into one of the 7 stages.

---

### Benchmark Solution

```python
from typing import Dict, Any

def attribute_rag_failure(trace: Dict[str, Any]) -> str:
    """
    Diagnoses and attributes a RAG failure to its exact architectural stage.
    """
    user_query = trace.get("query", "")
    ground_truth_doc_id = trace.get("expected_doc_id")
    retrieved_chunks = trace.get("retrieved_chunks_in_prompt", [])
    top_50_candidates = trace.get("vector_db_top_50", [])
    raw_chunk_text = trace.get("raw_db_chunk_text", "")
    exact_knn_top_50 = trace.get("exact_knn_top_50", [])
    filter_applied = trace.get("metadata_filter_applied", {})
    llm_answer = trace.get("llm_answer", "")
    cosine_sim_ground_truth = trace.get("cosine_sim_ground_truth", 0.0)

    # Branch 1: Did the LLM receive the ground truth in its prompt?
    prompt_chunk_ids = [c["chunk_id"] for c in retrieved_chunks]
    
    if ground_truth_doc_id in prompt_chunk_ids:
        # Ground truth WAS present in prompt! Failure is in Generation.
        if trace.get("faithfulness_score", 1.0) < 0.70:
            return "STAGE_7A_LLM_HALLUCINATION: LLM ignored injected context or suffered parametric override."
        else:
            return "STAGE_7B_CONTEXT_POSITIONING: Fact was buried in context (Lost-in-the-Middle) or question was misinterpreted."

    # Branch 2: Ground truth was NOT in prompt. Failure is in Retrieval.
    # Check Stage 6: Was it in the top 50 before reranking?
    top_50_ids = [c["chunk_id"] for c in top_50_candidates]
    if ground_truth_doc_id in top_50_ids:
        return "STAGE_6_RERANKER_PRUNING: Document was found by vector DB but pruned by Cross-Encoder."

    # Check Stage 3: Was it excluded by metadata filter?
    if trace.get("excluded_by_filter", False):
        return f"STAGE_3_METADATA_FILTER_TRAP: Excluded by hard predicate: {filter_applied}"

    # Check Stage 5: Was it found by exact k-NN but missed by HNSW?
    if ground_truth_doc_id in exact_knn_top_50:
        return "STAGE_5_ANN_RECALL_LOSS: Exact k-NN found vector, but HNSW graph missed it. Increase efSearch."

    # Check Stage 4: Did the embedding model fail to compute high similarity?
    if cosine_sim_ground_truth < 0.60:
        return f"STAGE_4_EMBEDDING_SEMANTIC_GAP: Cosine similarity too low ({cosine_sim_ground_truth:.2f}). Needs BM25 or fine-tuning."

    # Check Stage 1 & 2: Ingestion / Chunking corruption
    if "<table>" in raw_chunk_text and "</td>" not in raw_chunk_text:
        return "STAGE_2_CHUNKING_BOUNDARY_SEVERED: Table was sliced mid-cell across chunk boundary."
    
    if len(raw_chunk_text.strip()) == 0 or "\ufffd" in raw_chunk_text:
        return "STAGE_1_PARSING_OCR_CORRUPTION: OCR character corruption or empty extraction."

    return "UNKNOWN_RETRIEVAL_FAILURE: Manual inspection required."

# Verification Run
if __name__ == "__main__":
    test_trace = {
        "query": "Euro transfer cutoff London Frankfurt",
        "expected_doc_id": "doc_euro_sepa_8.4",
        "retrieved_chunks_in_prompt": [{"chunk_id": "doc_usd_5.1"}],
        "vector_db_top_50": [{"chunk_id": "doc_usd_5.1"}, {"chunk_id": "doc_euro_sepa_8.4"}],
        "faithfulness_score": 0.95
    }
    
    diagnosis = attribute_rag_failure(test_trace)
    print("--- DIAGNOSTIC RESULT ---")
    print(diagnosis)
    assert "STAGE_6_RERANKER_PRUNING" in diagnosis
    print("\n[SUCCESS] Root cause accurately attributed to Cross-Encoder reranker.")
```

---

## K. Revision Notes (Rapid-Recall Deck)

### Key Takeaways
1. **The Binary Split:** Always determine first whether ground truth was inside or outside the prompt context.
2. **Retrieval vs. Generation:** If evidence was missing from prompt `->` Retrieval failure; if evidence was present `->` Generation failure.
3. **Isolate ANN from Embeddings:** Compare HNSW results with exact brute-force k-NN to separate graph indexing issues from vector representation issues.
4. **Never Tune in Production Without Golden Sets:** Automated regression tests are mandatory to prevent fixing one query while breaking ten others.

### Important Distinctions
- **Context Precision vs. Faithfulness:** Context Precision measures retrieval quality (are chunks relevant?); Faithfulness measures generation truthfulness (did the LLM stick to the context?).
- **Embedding Gap vs. ANN Loss:** Embedding Gap means vectors are far apart in coordinate space; ANN Loss means vectors are close, but graph search missed the path.

### Compact Mental Model
> *"Debugging RAG is distributed tracing: isolate the failing span (Parser `->` Chunker `->` Pre-Filter `->` Vector DB `->` Reranker `->` LLM) with binary search before writing a single line of remediation code."*

### 5 Rapid-Recall Questions

1. **Q: What is the very first diagnostic question you ask when a RAG query fails?**  
   *A:* "Was the ground-truth evidence present in the context payload sent to the LLM?"

2. **Q: How do you verify whether an answer error was caused by HNSW index recall loss?**  
   *A:* Run exact brute-force k-NN on the raw vectors. If exact search finds it but HNSW misses it, ANN recall is the failure.

3. **Q: What is the 'Lost-in-the-Middle' phenomenon?**  
   *A:* The tendency of LLMs to attend strongly to facts at the start and end of prompt context while ignoring facts located in the middle.

4. **Q: If a user query contains an exact serial number and vector search returns irrelevant documents, what is the fastest architectural fix?**  
   *A:* Implement Hybrid Search with BM25 lexical retrieval and Reciprocal Rank Fusion.

5. **Q: Why is updating the system prompt the WRONG first step for fixing a hallucinated answer?**  
   *A:* Because if the retriever failed to fetch the required evidence, no prompt phrasing can make the LLM know the missing facts.

### Spaced-Revision Checklist
- [ ] **24 Hours After Study:** Trace the 7-stage diagnostic decision tree on a blank sheet of paper.
- [ ] **3 Days After Study:** Deliver Section B (Short Spoken Answer) aloud in under 90 seconds.
- [ ] **7 Days After Study:** Review the Banking Incident forensic walkthrough in Section E.
- [ ] **30 Days After Study:** Run Mock Interview 01 and answer the troubleshooting scenario without notes.
