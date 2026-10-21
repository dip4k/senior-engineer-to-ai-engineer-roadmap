# Module 13: RAG Evaluation Techniques (Ragas & Golden Sets)

- **Track:** Round 3 (GenAI System Optimization)
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 3.0 hours
- **Prerequisites:** Module 01 (RAG Architecture), Module 06 (RAG Troubleshooting)
- **Authoritative Resources:**
  - *Es et al. (2023)* - [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217) - Sections 1–4 (Verified: 2026-10-10)
  - *Ragas Official Documentation* - [Core Metrics Guide](https://docs.ragas.io/) (Verified: 2026-10-10)
  - *Zheng et al. (2023)* - [Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena](https://arxiv.org/abs/2306.05685) (Verified: 2026-10-10)

---

## A. Interview Question

> **"How do you evaluate an enterprise RAG pipeline in production? Deconstruct the Ragas metrics framework, explain why single aggregate scores like BLEU or ROUGE are useless for RAG diagnostics, and explain how to isolate retrieval regressions from generation hallucinations in a CI/CD automated test harness."**

- **Difficulty Tier:** Senior / Lead Architect
- **Competency Evaluated:** Component-Level Metric Decomposition, LLM-as-a-Judge Calibration, Golden Evaluation Dataset Design, CI/CD Quality Gating.

---

## B. Short Interview-Ready Answer (4-Step Senior Delivery)

### 1. Executive Definition & Invariant
> "Evaluating enterprise RAG with surface n-gram metrics like BLEU or ROUGE is fundamentally flawed because they measure syntactic overlap, not factual truth. We evaluate RAG by decoupling the pipeline into two orthogonal dimensions: **Retrieval Metrics** (Context Recall and Context Precision) and **Generation Metrics** (Faithfulness and Answer Relevancy), as formalized by the **Ragas framework**."

### 2. Architectural & Hardware Mechanism
> "This component-level breakdown isolates the exact failure domain:
> - **Context Recall:** Did retrieval fetch all facts needed to answer the question? (Ingestion/Retriever coverage).
> - **Context Precision:** Are the relevant chunks ranked near the top of the context window? (Cross-Encoder reranker quality).
> - **Faithfulness:** Are all atomic claims in the generated response logically entailed by the retrieved context? (Automated LLM-as-a-judge hallucination detector).
> - **Answer Relevancy:** Does the generated response directly answer the user's intent without superfluous drift?
>
> In our CI/CD pipeline, every pull request runs headless against a version-controlled **Golden Evaluation Dataset** of 200–500 curated test cases. A PR is blocked if Faithfulness drops below `0.95` or Context Recall falls below `0.90`."

### 3. Production Latency & Cost Trade-Offs
> "Running LLM-as-a-Judge over entire production traffic in real time adds 100% token cost and 500ms latency overhead. Therefore, we use a **two-tier evaluation strategy**: 100% of production queries are tracked with lightweight deterministic proxies (retrieval similarity scores, output length, citation density), while an asynchronous background worker samples 5% of traffic for deep Ragas LLM-as-a-judge scoring."

### 4. Staff Bottom Line & Failure Mitigation
> "Never treat RAG quality as a single aggregate metric. If **Faithfulness** is low, your generation prompt or temperature is broken; if **Context Recall** is low, your chunking strategy, embeddings, or retrieval thresholds are dropping facts."

---

## C. First-Principles Explanation

### 1. Why Traditional NLP Metrics (BLEU / ROUGE) Fail in RAG
For decades, machine translation used **BLEU** (precision of matching n-grams) and summarization used **ROUGE** (recall of matching n-grams):
- **Why they fail in enterprise RAG:**
  - *Ground Truth:* *"The deductible is $500 per individual."*
  - *Model Answer A:* *"Under this plan, an individual member pays a $500 deductible."* (Factually 100% accurate, but low BLEU score due to different syntax).
  - *Model Answer B:* *"The deductible is $5,000 per individual."* (Near-perfect 90% BLEU score, but a catastrophic, business-critical hallucination!).
- BLEU and ROUGE evaluate **syntactic surface overlap**, not **semantic factual veracity**.

---

### 2. The RAG Evaluation Triad & CI/CD Gate Architecture

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph Inputs ["📄 Input Artifacts"]
        direction TB
        Q["👤 User Query (Q)"]
        G["📄 Ground Truth Reference (G)<br/>(Curated in Golden Dataset)"]
    end

    subgraph Pipeline ["🔍 Production RAG Execution"]
        direction TB
        Retriever["🎯 Retriever + Reranker"]
        C["⚙️ Retrieved Chunks (C)"]
        Generator["🧠 Generation LLM"]
        A["⚙️ Generated Answer (A)"]
        
        Q --> Retriever --> C --> Generator --> A
    end

    subgraph RagasEval ["📊 Ragas Evaluation Framework: 4 Core Metrics"]
        direction TB
        M1["🔍 Context Recall<br/>(G entailed by C?)<br/>Evaluates: Retriever Coverage"]
        M2["🎯 Context Precision<br/>(Relevant C ranked at Top?)<br/>Evaluates: Reranker Quality"]
        M3["📊 Faithfulness<br/>(A claims entailed by C?)<br/>Evaluates: Hallucination Rate"]
        M4["⚙️ Answer Relevancy<br/>(A aligns to Q intent?)<br/>Evaluates: Output Conciseness"]
    end

    G & C --> M1
    Q & C --> M2
    C & A --> M3
    Q & A --> M4

    subgraph CICD ["⚖️ CI/CD Release Gate Decision"]
        direction TB
        Gate{"⚖️ Evaluation Gate<br/>Faithfulness >= 0.95<br/>Context Recall >= 0.90"}
        Gate -->|Pass| Deploy["🚀 Deploy / Merge PR"]
        Gate -->|Fail| Block["🚨 Block Release & Alert SRE"]
    end

    M1 & M2 & M3 & M4 --> Gate

    style Inputs fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style Pipeline fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style RagasEval fill:#fff3e0,stroke:#e65100,color:#bf360c
    style CICD fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
```

---

### Architectural Metric Comparison Matrix

| Evaluation Metric | Target Component | Required Inputs | Evaluation Mechanism | Target SLA | Production Action on Regression |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Context Recall** | Ingestion & Retrieval | Query + Context + Ground Truth | LLM entailment over ground truth | `>= 0.90` | Re-index with smaller chunk size, add HyDE or BM25 hybrid search |
| **Context Precision** | Reranker / ANN Index | Query + Context + Ground Truth | Weighted reciprocal rank of relevant chunks | `>= 0.85` | Tune cross-encoder threshold, increase top-K candidate pool |
| **Faithfulness** | Generation LLM | Context + Generated Answer | Atomic claim decomposition & entailment | `>= 0.95` | Lower temperature to 0.0, strengthen system prompt grounding constraints |
| **Answer Relevancy** | Prompt / Generation | Query + Generated Answer | Embedding cosine similarity of reverse questions | `>= 0.88` | Prune extraneous context, add negative output formatting rules |

---

### 3. Mathematical & Algorithmic Formulation of Ragas Metrics

#### Metric 1: Faithfulness (The Hallucination Detector)
Measures the factual consistency of the generated answer against the retrieved context:
`Faithfulness = Number of claims in Answer supported by Context / Total number of claims in Answer`
- **Algorithm (LLM-as-a-Judge):**
  1. **Claim Decomposition:** Break the generated answer `A` into atomic factual claims:
     `A -> [s_1, s_2, ..., s_n]`.
  2. **Entailment Verification:** For each claim `s_i`, the evaluation model verifies whether `s_i` is logically entailed by Context `C` (`Yes / No`).
  3. **Score:** `(sum 1[s_i in C] / n)`.
  - A score of `1.0` means **zero hallucinations**; every statement has verifiable backing in the retrieved chunks.

#### Metric 2: Context Precision (Retrieval Ranking Quality)
Measures whether the relevant chunks are placed at the top of the context list:
`Context_Precision@K = (1 / Total_Relevant_Chunks) * sum( Precision@k * v_k )`
Where:
- `v_k in \{0, 1\}` indicates whether chunk `k` is relevant to answering the query.
- `Precision@k = (Relevant chunks in top k / k)`.
- **Why it matters:** LLMs suffer from "Lost-in-the-Middle". A retriever that places the ground-truth chunk at Rank 1 achieves higher context precision and generation fidelity than a retriever that places it at Rank 5.

#### Metric 3: Context Recall (Retrieval Completeness)
Measures whether the retriever fetched all necessary evidence defined in the ground-truth answer:
`Context_Recall = Number of ground-truth sentences entailed by Context / Total sentences in Ground Truth`
- Evaluates whether the retriever dropped critical clauses or exceptions.

#### Metric 4: Answer Relevancy (Query Alignment)
Measures whether the answer addresses the user's intent without wandering or rambling:
- **Algorithm:**
  1. An LLM inspects the generated answer `A` and **reverse-generates** `M` potential questions that `A` would answer: `[q_1', q_2', ..., q_m']`.
  2. Compute embedding cosine similarity between the original query `Q` and each reverse-generated question `q_j'`.
  3. `Answer_Relevancy = (1 / M) * sum( cos(E(Q), E(q_j')) )`.
  - If the answer wanders into irrelevant tangential details, the reverse-generated questions diverge from `Q`, lowering the score.

---

## D. Mental Model & Architecture

### The Corporate Analogy: The Detective, The Evidence, and The Judge
- **The Retriever is the Detective:** Their job is to search the crime scene (document database) and deliver evidence bags to the court (context).
  - *Context Recall* measures: "Did the detective find all the weapons and fingerprints?"
  - *Context Precision* measures: "Did the detective put the murder weapon at the top of the file, or is it buried under 20 irrelevant coffee cups?"
- **The Generator (LLM) is the Witness:** Their job is to testify strictly to what the evidence shows.
  - *Faithfulness* measures: "Is the witness sticking strictly to the evidence bags, or are they making up stories on the stand (perjury/hallucination)?"
  - *Answer Relevancy* measures: "Did the witness answer the prosecutor's actual question, or did they give a speech about the weather?"

---

## E. Concrete Enterprise Scenario: Life Insurance Claim Evaluation

### The Scenario
A test query from a claims adjuster:
> **User Query:** *"What is the contestability period for life insurance death benefits in New York, and what are the suicide exclusions?"*
> **Ground Truth Reference:** *"Under NY Insurance Law, the contestability period is 2 years from policy issue. Suicide within the first 2 years limits benefits to a refund of paid premiums."*

### Evaluating Two Candidate RAG Deployments

```
TEST RUN 1: NAIVE VECTOR SEARCH + BASIC PROMPT
├─ Retrieved Chunks:
│  ├─ Chunk 1: "General Life Insurance Definitions." (Irrelevant)
│  ├─ Chunk 2: "California Contestability Guidelines." (Wrong State!)
│  └─ Chunk 3: "New York Policy Provisions: 2-year contestability clause."
├─ Generated Answer:
│  "In New York, the contestability period is 2 years. Suicide is generally 
│   excluded, but benefits are paid after 3 years in most states."
├─ RAGAS METRICS SCORECARD:
│  ├─ Context Precision: 0.33  (Relevant chunk buried at Rank 3)
│  ├─ Context Recall:    0.50  (Suicide refund exclusion was completely missed by retriever)
│  ├─ Faithfulness:      0.60  (Hallucinated: 'benefits paid after 3 years' not in context!)
│  └─ Answer Relevancy:  0.88  (Answered the question directly, but factually false)
└─ VERDICT: REJECTED BY CI/CD GATE.
```

```
TEST RUN 2: HYBRID SEARCH + RERANKER + GROUNDED PROMPT
├─ Retrieved Chunks:
│  ├─ Chunk 1: "NY Life Insurance Contestability Period (2 years) and Fraud Exceptions."
│  └─ Chunk 2: "NY Suicide Provision: Death by suicide within 2 years limits payment to premiums."
├─ Generated Answer:
│  "Under New York law, the contestability period is 2 years from the date of issue. 
│   If death occurs by suicide within the first 2 years, the company's liability 
│   is limited to a refund of premiums paid."
├─ RAGAS METRICS SCORECARD:
│  ├─ Context Precision: 1.00  (All retrieved chunks relevant and top-ranked)
│  ├─ Context Recall:    1.00  (Both contestability and suicide terms retrieved)
│  ├─ Faithfulness:      1.00  (Zero hallucinations; 100% claims entailed)
│  └─ Answer Relevancy:  0.98
└─ VERDICT: CERTIFIED FOR PRODUCTION.
```

---

## F. Trade-offs and Architectural Alternatives

| Evaluation Approach | Setup Cost | Evaluation Latency | Captures Semantic Nuance? | Reproducibility | CI/CD Automated? |
|---|---|---|---|---|---|
| **Human Expert Review** | Extreme (Very High) | Days to weeks | **Highest** | Low (Inter-annotator variance) | Impossible |
| **Traditional n-gram (BLEU/ROUGE)** | Negligible | Milliseconds | **Zero (Penalizes valid synonyms)**| 100% | Yes |
| **Semantic Embedding Similarity** | Low | Sub-second | Moderate (Blind to negation) | High | Yes |
| **Ragas (LLM-as-a-Judge Triad)** | Moderate (API token cost) | 2–5 seconds per sample | **High (Deconstructs atomic claims)** | High (With temperature=0) | **Yes (Industry Standard)** |

---

## G. Senior-Engineer Perspective: CI/CD Harness & Golden Datasets

### 1. Constructing the Golden Evaluation Dataset
Never build evaluation sets by letting developers write random toy questions.
A senior enterprise dataset consists of **200 to 500 validated cases**:
- **70% Canonical Traffic:** High-volume user questions mined from production search logs.
- **20% Edge Cases & Complex Queries:** Multi-condition queries, table lookups, and negative queries ("What services are *not* covered?").
- **10% Adversarial / Out-of-Scope Queries:** Questions for which the document corpus has no answer. Evaluates whether the system successfully executes **Grounded Refusal** rather than hallucinating.

### 2. Calibrating the LLM-as-a-Judge
Using an LLM to evaluate an LLM introduces known biases (Zheng et al., 2023):
- **Position Bias:** Judges prefer the first passage presented.
- **Verbosity Bias:** Judges favor longer, articulate answers over concise answers.
- **Self-Enhancement Bias:** GPT-4 tends to rate GPT-4 outputs higher than Claude or LLaMA outputs.
- **Mitigation Protocol:**
  1. Calibrate automated Ragas scores against a baseline of **100 human-annotated samples**. Compute **Cohen's Kappa (`kappa`)** or Pearson Correlation. If correlation `r < 0.85`, refine judge evaluation prompts.
  2. Always use a more capable model as the judge (e.g., use GPT-4o or Claude 3.5 Sonnet to evaluate a 7B LLaMA serving model).

---

## H. Common Interview Follow-ups

### Follow-up 1: "How do you distinguish whether a low Faithfulness score was caused by the retriever or the generator?"
- **Interviewer's Goal:** Testing component-level diagnostic precision.
- **Candidate Delivery:**
  > "By definition in the Ragas formulation, **Faithfulness evaluates generation independently of retrieval**.
  > - It extracts all atomic claims from the generated answer and checks if they are entailed by whatever text was inside the context window.
  > - If Faithfulness is low (<0.70), the generator made unsupported claims (hallucinated) beyond the supplied context.
  > - If the answer is wrong because the retriever fetched the wrong documents, Faithfulness can still be **1.0** (the LLM was 100% faithful to wrong information!).
  > - In that scenario, **Context Recall is 0.0**. This decoupling allows us to pinpoint exactly which half of the system failed."

### Follow-up 2: "How do you test that your RAG pipeline successfully abstains when an answer is not in the knowledge base?"
- **Interviewer's Goal:** Probing knowledge of negative evaluation and out-of-scope testing.
- **Candidate Delivery:**
  > "We include an **Adversarial Out-of-Scope Split** (e.g. 50 queries) in our Golden Dataset:
  > - Query: *'What is the policy reimbursement limit for dental implants in the Gold Health Plan?'* (where dental is completely excluded).
  > - Expected Ground Truth: *'This plan does not cover dental services.'*
  > We evaluate the **Abstention Rate**: the percentage of unanswerable queries where the model correctly outputs the standardized refusal string rather than attempting to guess."

### Follow-up 3: "How do you run automated Ragas regression testing in a GitHub Actions or GitLab CI/CD pipeline without spending $500 per PR in LLM API tokens?"
- **Interviewer's Goal:** Testing cost-conscious production DevOps engineering.
- **Candidate Delivery:**
  > "We tier our CI/CD evaluation into two stages:
  > 1. **PR Commit Tier (Fast / Smoke Test):** Runs on every PR commit across a **curated subset of 30 high-impact queries**. Uses a quantized local model (or fast API like Claude 3.5 Haiku / GPT-4o-mini) as the judge. Total cost <$0.50, finishes in 60 seconds.
  > 2. **Nightly / Release Merge Tier:** Runs the full 500-query Golden Dataset using GPT-4o as judge, computing all 4 Ragas metrics, latency benchmarks, and generating a regression scorecard before merging to `main`."

### Follow-up 4: "Why does Context Precision evaluate ranking order rather than a simple binary hit rate?"
- **Interviewer's Goal:** Connecting evaluation metrics to the 'Lost-in-the-Middle' phenomenon.
- **Candidate Delivery:**
  > "A simple binary hit rate only checks if the relevant chunk is somewhere in the top-5.
  > However, if the relevant chunk is placed at **Rank 5** behind 4 irrelevant chunks, the LLM is significantly more likely to suffer from attention dilution (Lost-in-the-Middle) and hallucinate.
  > Context Precision weights relevant chunks by the inverse of their rank position (`Precision@k`). It penalizes retrievers that bury relevant context deep in the prompt."

### Follow-up 5: "What operational telemetry metrics must accompany Ragas scores in a production observability dashboard?"
- **Interviewer's Goal:** Testing holistic systems engineering beyond academic metrics.
- **Candidate Delivery:**
  > "Quality metrics alone do not guarantee a healthy system. We monitor a 4-pillar dashboard:
  > 1. **Quality:** 7-day rolling Ragas scores (Context Precision, Recall, Faithfulness).
  > 2. **Latency:** Waterfall percentiles (p50, p95, p99) for Retrieval, TTFT, and Total End-to-End Latency.
  > 3. **Economics:** Token consumption per request and average cost per successful query.
  > 4. **User Feedback:** Thumbs up / down ratio, explicit user copy events, and downstream human escalation rates."

---

## I. Common Mistakes and Misconceptions

### 1. Using BLEU/ROUGE as the Primary RAG Metric
- ❌ **Inaccurate Candidate Statement:** *"We track our RAG pipeline's quality in CI/CD by asserting that ROUGE-L is greater than 0.70."*
- ⚠️ **Why It Is Inaccurate:** ROUGE penalizes valid paraphrases and can give high scores to factually false statements that share common n-grams.
- ✅ **Technically Rigorous Delivery:** *"We use ROUGE only as a secondary check for extractive summarization. RAG correctness is evaluated via claim entailment (Faithfulness) and retrieval sufficiency (Context Recall)."*

### 2. Believing Ragas Requires Ground Truth for All Metrics
- ❌ **Inaccurate Candidate Statement:** *"We can't use Ragas on live production traffic because we don't have human ground truth for user queries."*
- ⚠️ **Why It Is Inaccurate:** **Faithfulness** and **Answer Relevancy** require **zero ground-truth labels**! They evaluate solely on the dynamic relationship between Query, Context, and Generated Answer.
- ✅ **Technically Rigorous Delivery:** *"Faithfulness and Answer Relevancy are reference-free metrics that run continuously on live production logs. Ground-truth references are required only for Context Recall and Answer Correctness in offline test sets."*

### 3. Measuring Generation Quality Only
- ❌ **Inaccurate Candidate Statement:** *"Our automated tester evaluates the final generated response; if the response is good, the whole RAG system is good."*
- ⚠️ **Why It Is Inaccurate:** If you only evaluate final output, you cannot isolate regressions. A brilliant LLM might compensate for a degraded retriever using parametric knowledge, masking a critical data ingestion bug.
- ✅ **Technically Rigorous Delivery:** *"We decouple evaluation: an ingestion regression must be caught in retrieval metrics (Context Precision/Recall) before it contaminates generation."*

---

## J. Practical Exercise: Automated Ragas Faithfulness Evaluator

### Scenario
Implement a lightweight, standalone Python claim-extraction and Faithfulness verification engine.
1. Splits a generated answer into atomic claims.
2. Checks whether each claim is entailed by the provided context text.
3. Computes the Faithfulness score: `(Supported Claims / Total Claims)`.

---

### Benchmark Solution

```python
from typing import List, Dict

class FaithfulnessEvaluator:
    @staticmethod
    def extract_atomic_claims(answer: str) -> List[str]:
        """
        Deconstructs a complex answer into atomic factual sentences.
        (In production, this is executed by an LLM prompt).
        """
        # Simulated claim splitter based on sentence punctuation
        raw_sentences = [s.strip() for s in answer.split(".") if len(s.strip()) > 5]
        return raw_sentences

    @staticmethod
    def verify_claim_entailment(claim: str, context: str) -> bool:
        """
        Verifies if an atomic claim is supported by the context.
        (In production, this uses NLI or an LLM entailment prompt).
        """
        # Heuristic simulation for demonstration:
        # Check if key entities in claim exist in context
        claim_keywords = [w.lower().strip(".,") for w in claim.split() if len(w) > 3]
        if not claim_keywords:
            return True
        matches = sum(1 for kw in claim_keywords if kw in context.lower())
        overlap_ratio = matches / len(claim_keywords)
        return overlap_ratio >= 0.70

    def compute_faithfulness(self, context: str, answer: str) -> Dict[str, any]:
        claims = self.extract_atomic_claims(answer)
        if not claims:
            return {"faithfulness": 1.0, "claims_evaluated": 0, "hallucinated_claims": []}

        supported_count = 0
        hallucinations = []

        for claim in claims:
            is_supported = self.verify_claim_entailment(claim, context)
            if is_supported:
                supported_count += 1
            else:
                hallucinations.append(claim)

        score = supported_count / len(claims)
        return {
            "faithfulness": round(score, 3),
            "total_claims": len(claims),
            "supported_claims": supported_count,
            "hallucinated_claims": hallucinations
        }

# Verification Run
if __name__ == "__main__":
    evaluator = FaithfulnessEvaluator()

    context_evidence = (
        "Under Section 4.2 of the Gold Health Plan, outpatient physical therapy is covered "
        "at a maximum reimbursement of $75 per session, capped at 20 visits per calendar year."
    )

    # Test Case 1: 100% Faithful Answer
    truthful_answer = (
        "Outpatient physical therapy has a maximum reimbursement of $75 per session. "
        "It is capped at 20 visits per calendar year."
    )
    result_1 = evaluator.compute_faithfulness(context_evidence, truthful_answer)
    print("--- TEST CASE 1: FAITHFUL ANSWER ---")
    print(result_1)
    assert result_1["faithfulness"] == 1.0

    # Test Case 2: Hallucinated Answer (Contains unsupported claim)
    hallucinated_answer = (
        "Outpatient physical therapy has a maximum reimbursement of $75 per session. "
        "Members may request unlimited chiropractic adjustments without prior authorization."
    )
    result_2 = evaluator.compute_faithfulness(context_evidence, hallucinated_answer)
    print("\n--- TEST CASE 2: HALLUCINATED ANSWER ---")
    print(result_2)
    assert result_2["faithfulness"] < 1.0
    assert len(result_2["hallucinated_claims"]) > 0
    print("\n[SUCCESS] Faithfulness evaluator correctly detected hallucinated claim.")
```

---

## K. Revision Notes (Rapid-Recall Deck)

### Key Takeaways
1. **Decouple Retrieval from Generation:** Never evaluate RAG as a single monolithic black box; isolate retriever recall from LLM hallucination.
2. **The Ragas Triad:** Context Precision (ranking), Context Recall (completeness), Faithfulness (hallucination check), and Answer Relevancy (intent).
3. **Reference-Free vs. Reference-Based:** Faithfulness and Answer Relevancy run on live unannotated traffic; Context Recall requires golden ground truth.
4. **BLEU/ROUGE are Obsolete for RAG:** They test syntactic n-gram overlap, failing to detect factual hallucinations or semantic paraphrases.

### Important Distinctions
- **Faithfulness vs. Answer Correctness:** Faithfulness checks if claims match the *retrieved context*; Answer Correctness checks if claims match the *human ground-truth reference*.
- **Context Precision vs. Context Recall:** Precision checks if relevant chunks are ranked high; Recall checks if all necessary facts were retrieved.

### Compact Mental Model
> *"Evaluating RAG is a courtroom trial: Context Recall tests if the detective brought all the evidence; Context Precision tests if the evidence is on page 1; Faithfulness tests if the witness is committing perjury."*

### 5 Rapid-Recall Questions

1. **Q: What does the Ragas Faithfulness metric specifically measure?**  
   *A:* The percentage of atomic claims in the generated answer that are directly supported and entailed by the retrieved context.

2. **Q: Why does a high BLEU score fail to guarantee that a RAG answer is correct?**  
   *A:* BLEU measures n-gram word matches. An answer can share 90% of words with the ground truth while altering a critical number or adding a negation, reversing factual meaning.

3. **Q: Can Faithfulness be evaluated on live production queries without human-labeled answers?**  
   *A:* Yes. Faithfulness is a reference-free metric that only requires the retrieved context and the generated answer.

4. **Q: What is Position Bias in LLM-as-a-Judge evaluations?**  
   *A:* The tendency of evaluation models to favor whichever candidate document or answer is presented first in the prompt.

5. **Q: If Context Recall is 0.20 and Faithfulness is 1.00, what failed in the system?**  
   *A:* The retriever failed to fetch the required evidence, but the LLM was completely faithful to the irrelevant context it was provided (Retrieval Failure).

### Spaced-Revision Checklist
- [ ] **24 Hours After Study:** Draw the RAG evaluation triad diagram and label all 4 core metrics.
- [ ] **3 Days After Study:** Deliver Section B (Short Spoken Answer) aloud in under 90 seconds.
- [ ] **7 Days After Study:** Review Section G (Golden Dataset construction and judge bias mitigations).
- [ ] **30 Days After Study:** Re-run the FaithfulnessEvaluator exercise in Section J.
