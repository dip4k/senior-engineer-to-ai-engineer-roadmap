# Module 09: Embedding Model Fine-Tuning & Triplet Loss

- **Track:** Round 2 (Embeddings & LLMs)
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 3.0 hours
- **Prerequisites:** Module 04 (Vector Geometry), Module 08 (Bi-Encoders vs. Cross-Encoders)
- **Authoritative Resources:**
  - *Schroff, Kalenichenko, Philbin (2015)* - [FaceNet: A Unified Embedding for Face Recognition and Clustering (Triplet Loss)](https://arxiv.org/abs/1503.03832) - Section 3.2 (Verified: 2026-10-10)
  - *Karpukhin et al. (2020)* - [Dense Passage Retrieval for Open-Domain Question Answering (DPR / In-Batch Negatives)](https://arxiv.org/abs/2004.04906) (Verified: 2026-10-10)
  - *Hugging Face Documentation* - [Sentence Transformers: Training Overview](https://sbert.net/docs/sentence_transformer/training_overview.html) (Verified: 2026-10-10)

---

## A. Interview Question

> **"When and why do general-purpose off-the-shelf embedding models fail in enterprise domains, and how do you design an embedding fine-tuning pipeline? Derive Triplet Loss from first principles, explain the mathematical role of the margin parameter, and explain why hard-negative mining is critical while avoiding false-negative corruption."**

- **Difficulty Tier:** Senior / Lead
- **Competency Evaluated:** Metric Learning, Contrastive Loss Formulations, Hard-Negative Mining Pipelines, Evaluation on Unseen Query Distributions.

---

## B. Short Interview-Ready Answer

### 1. 30-Second Spoken Pitch (The Opening Hook)
> "Off-the-shelf embedding models fail in specialized enterprise domains because of **semantic distribution shift**: they cannot distinguish subtle domain distinctions like covered vs excluded insurance clauses. We adapt them using **Triplet Loss**, training on tuples of `(Anchor, Positive, Negative)` to bring positive documents closer to the query while pushing negatives away by a minimum safety margin."

### 2. 60-Second Architectural Deep-Dive (Unpack If Not Interrupted)
> "The objective is defined as:
> `Loss = max(0, Distance(Anchor, Positive) - Distance(Anchor, Negative) + Margin)`
> 
> The **Margin (`alpha`)** enforces a geometric buffer so the network does not settle for merely placing the negative equidistant to the positive.
> 
> **Hard-Negative Mining** is the critical engine of metric learning: random (easy) negatives are already far from the anchor, producing zero loss and zero gradient updates. We mine hard negatives—chunks that share lexical keywords or high baseline vector similarity with the query but are factually irrelevant. To avoid model corruption, mined hard negatives must be verified by a cross-encoder or human rubric to ensure we never penalize false negatives (unlabeled true positives)."

### 3. Senior Bottom-Line
> "Without hard-negative mining, embedding fine-tuning generates zero gradient updates; with unverified negatives, it penalizes correct answers."

---

## C. First-Principles Explanation

### 1. Why General Embedding Models Fail on Enterprise Text
Commercial models (like OpenAI `text-embedding-3-small` or general open-source encoders) are trained to capture broad world knowledge. In specialized enterprise domains, they fail on three fronts:
1. **Domain Vocabulary Blindness:** Proprietary acronyms, medical diagnostic codes (ICD-10 `E11.9`), or legal clause identifiers are split into fragmented subwords, scattering their semantic vectors.
2. **Semantic Inversion:** In general English, the phrases *"loan approved"* and *"loan denied"* are semantically similar (both refer to loan application outcomes). In a commercial underwriting pipeline, they are **diametrically opposed**. General models place them at cosine similarity `>0.85`.
3. **Task-Specific Alignment:** A query like *"migraine treatment"* should retrieve clinical pharmacology guidelines, not patient chat forums complaining about headaches.

Fine-tuning adjusts the encoder's internal weights to warp the high-dimensional manifold, pulling domain-specific related concepts together and pushing confusing distractors apart.

---

### 2. Triplet Loss Deconstructed

Triplet Loss operates on three vectors projected into the embedding space:
- **Anchor (`A`):** The query vector (e.g. *"What is the deductible for out-of-network MRI?"*).
- **Positive (`P`):** The relevant document chunk containing the answer.
- **Negative (`N`):** An irrelevant or distractor document chunk.

```
THE TRIPLET LOSS GEOMETRY:
         Before Training:                      After Training (Triplet Loss):
           [Negative]                                      [Negative]
              ▲                                                ▲
              │ Distance(A, N) = 0.5                           │
              │                                                │ Distance(A, N) >= D(A,P) + Margin
           [Anchor]                                            │
              │                                             [Anchor]
              │ Distance(A, P) = 0.8                           │ Distance(A, P) <= 0.2
              ▼                                                ▼
           [Positive]                                      [Positive]
   (Anchor is closer to Negative!)                 (Anchor is much closer to Positive!)
```

#### The Mathematical Formulation:
`L(A, P, N) = max(0, D(A, P) - D(A, N) + alpha)`
Where:
- `D(x, y)` is the distance metric (typically squared Euclidean distance `||x - y||^2` or cosine distance `1 - cos(x, y)`).
- `alpha` is the **Margin parameter** (a strictly positive constant, e.g. `0.2` or `0.5`).

#### Deconstructing the Three Operating Conditions:
1. **Easy Triplets:**
   `D(A, N) > D(A, P) + alpha`
   - The negative is already safely farther from the anchor than the positive by more than the margin.
   - `D(A, P) - D(A, N) + alpha < 0` `=>` `Loss = 0`.
   - **Gradient = 0:** The model learns absolutely nothing.
2. **Hard Triplets:**
   `D(A, N) < D(A, P)`
   - The negative is actually *closer* to the anchor than the positive! The model is making an active ranking error.
   - `Loss > alpha`: Strong positive gradient update pushes `A` and `P` together and repels `N`.
3. **Semi-Hard Triplets:**
   `D(A, P) < D(A, N) < D(A, P) + alpha`
   - The negative is farther than the positive, but the margin buffer is violated.
   - `0 < Loss < alpha`: Moderate gradient update continues fine-tuning separation.

#### The Role of the Margin (`alpha`):
- **If `alpha` is too small (e.g. 0.01):** The model only needs to place the negative slightly behind the positive. The learned representations lack robustness, leading to high error rates on unseen test queries.
- **If `alpha` is too large (e.g. 2.0 on unit vectors):** The loss can never reach 0. Gradients remain massive, distorting the pre-existing linguistic structure of the encoder and causing **representation collapse** (all vectors collapse into a tight degenerate cluster).

---

### 3. Hard-Negative Mining & The False-Negative Hazard

If you train a model by pairing an anchor query with a random passage from another document as the negative, **99.9% of pairs will be Easy Triplets**.
- *Anchor:* *"What is the deductible for out-of-network MRI?"*
- *Easy Negative:* *"The cafeteria on floor 3 serves lunch from 11 AM to 2 PM."*
- The model easily separates these; the loss immediately hits 0, and weights stop updating after 10 batches.

#### Mining Hard Negatives:
We must explicitly mine documents that share vocabulary, topic, and context with the query, but do not satisfy the answer:
1. **Lexical Mining (BM25):** Search the corpus using the anchor query via BM25. Take high-scoring BM25 documents that are *not* in the labeled positive set.
2. **Dense Vector Mining:** Use the current (or baseline) embedding model to find top-20 nearest neighbors. Filter out known positives; the remaining hits are hard negatives.

```
┌────────────────────────────────────────────────────────────────────────┐
│                   THE FALSE NEGATIVE CATASTROPHE                       │
├────────────────────────────────────────────────────────────────────────┤
│ Query: "How do I file an auto accident claim?"                         │
│ Labeled Positive: Document A (Claims Filing Guide 2024, Page 2)        │
│                                                                        │
│ Mined Negative: Document B (Mobile App Claim Submission FAQ)           │
│                                                                        │
│ TRAP: Document B is ALSO a valid answer, but was unannotated!          │
│                                                                        │
│ If trained as a Negative:                                              │
│ Triplet Loss forces: Distance(Anchor, Document B) -> FAR APART!        │
│ The model actively unlearns valid semantic retrieval!                  │
└────────────────────────────────────────────────────────────────────────┘
```

#### Sanitizing Mined Negatives:
To prevent false negatives, run candidate mined negatives through a **high-precision Cross-Encoder**.
If `CrossEncoder(Query, Candidate_Negative) > 0.60`, **discard the candidate**—it is likely an unannotated true positive!

---

### 4. MultipleNegativesRankingLoss (MNRL) & In-Batch Negatives
While Triplet Loss requires explicitly mining and constructing `(A, P, N)` tuples, modern enterprise fine-tuning commonly uses **MultipleNegativesRankingLoss (MNRL)** with in-batch negatives (similar to InfoNCE):

- Input: A batch of `B` pairs of `(Query_i, Positive_i)`.
- For each query `Q_i`, its positive is `P_i`.
- **The Invariant:** All other `B - 1` positive documents in the same mini-batch (`P_j` where `j != i`) serve as **negatives** for `Q_i`!
- **Computational Efficiency:** A batch of size `B = 64` automatically yields **1 positive and 63 negatives per query** with zero extra forward passes (`64 * 64 = 4096` contrastive comparisons).

---

## D. Mental Model & Architecture

### The Physical Analogy: Springs and Magnets
Think of embedding fine-tuning as a system of **Springs and Magnets on a Sphere**:
- An **Anchor** and its **Positive** are connected by an attractive **spring**: whenever they are separated, the spring pulls them together.
- The **Anchor** and a **Hard Negative** are like two **matching magnetic north poles**: when pushed too close together (within the Margin zone), they violently repel each other until they are at least `alpha` distance apart.
- **Easy Negatives** are magnets already 10 miles away: their magnetic field is 0; they exert no force on the system.

---

## E. Concrete Enterprise Scenario: Oil & Gas Engineering Standards

### The Scenario
An energy firm maintains 500,000 pages of pipeline maintenance specifications:
> **User Query:** *"Subsea flange bolt torque specifications for API 6A valves"*

### The Baseline Failure (Off-the-shelf Embedding Model)
- **Top Hit Retrieved by Baseline:** An overview article discussing general API 6A valve casing designs (similarity `0.88`).
- **Ground Truth Passage:** Deep inside Appendix G: *"Table G.4: Metric Bolt Torque Requirements for Subsea Flange Make-Up on API 6A Class 5000 Valves"* (similarity `0.74` - ranked #42, completely missed).
- **Why it failed:** The off-the-shelf model treats "torque specifications" and "valve casing design" as interchangeable engineering terms because both appear in the context of "API 6A valves".

### The Fine-Tuned Pipeline
1. **Dataset Creation:** 5,000 domain query-positive pairs extracted from historical engineer search logs and maintenance tickets.
2. **Hard-Negative Mining:** For each query, mined top-10 BM25 passages that did not reference the specific Appendix G table.
3. **Cross-Encoder Filter:** Filtered out 450 false negatives where torque was mentioned in alternative specifications.
4. **Training:** Fine-tuned `bge-base-en-v1.5` using MultipleNegativesRankingLoss with hard negatives for 3 epochs on a single GPU.
5. **Outcome:** On unseen test queries:
   - Appendix G Table G.4 jumps to **Rank 1** (similarity `0.94`).
   - Generic valve casing text drops to similarity `0.61`.
   - MRR@10 increases from 0.54 to 0.91.

---

## F. Trade-offs and Architectural Alternatives

| Loss Function / Approach | Training Data Required | Negatives Required? | Memory / Batch Scaling | Ingestion Invariant Changed? | Best Workload Fit |
|---|---|---|---|---|---|
| **Triplet Loss** | `(A, P, N)` explicitly labeled | Yes (Must mine hard negatives) | Low (Fixed 3 items per triplet) | Yes (Entire corpus must be re-embedded) | Precision fine-tuning when specific confusions exist |
| **MultipleNegativesRankingLoss (MNRL)** | `(A, P)` pairs only | No (Formed automatically in-batch) | High (Requires large batch size `B >= 64`) | Yes (Corpus must be re-embedded) | **Universal Enterprise Standard** for fast domain adaptation |
| **Cosine Similarity Loss** | `(Text_A, Text_B, Score in [0, 1])` | No (Continuous regression) | Low | Yes | Training semantic textual similarity (STS) scoring |
| **Domain-Adaptive Pretraining (DAPT)** | Unlabeled raw text | No (MLM on domain text) | High GPU compute | Yes | Initial vocabulary alignment before contrastive tuning |

---

## G. Senior-Engineer Perspective: Architecture, Corpus Invalidation & Rollout

### 1. The Corpus Re-Embedding Mandate (The Hidden Cost)
A staff engineer must never authorize embedding fine-tuning without calculating the **re-indexing blast radius**:
- If you fine-tune an embedding model, the **entire mathematical coordinate space changes**.
- Vectors produced by `Model_v1` cannot be compared with vectors produced by `Model_v2`.
- **Mandate:** Fine-tuning an embedding model requires **re-embedding 100% of your production corpus** and rebuilding all HNSW indices!
- If your corpus contains 50,000,000 chunks, re-embedding takes hundreds of GPU hours and requires a blue-green index swap.

### 2. Guarding Against Overfitting on Training Queries
- **The Failure Mode:** The model memorizes training queries and performs flawlessly on them, but its ability to embed general English text degrades (Catastrophic Forgetting of general language).
- **The Defense:**
  1. Always evaluate on **strictly held-out, unseen query sets**.
  2. Mix in 10%–20% general-domain contrastive pairs (e.g. from MS MARCO) during fine-tuning to regularize the embedding manifold.

---

## H. Common Interview Follow-ups

### Follow-up 1: "How do you evaluate an embedding model fine-tuning run on unseen queries?"
- **Interviewer's Goal:** Probing knowledge of information retrieval evaluation metrics (MTEB).
- **Candidate Delivery:**
  > "We evaluate on a held-out test split of queries that were never seen during training:
  > 1. **Mean Reciprocal Rank (MRR@K):** Evaluates where the first relevant document ranks: `MRR = (1/|Q|) * sum(1 / rank_i)`.
  > 2. **NDCG@K (Normalized Discounted Cumulative Gain):** Measures ranking quality with graded relevance penalties.
  > 3. **Recall@K:** Percentage of queries where the true positive appears in the top-K candidates.
  > If MRR@10 increases from 0.62 to 0.88 on unseen queries while general benchmark scores remain stable, the fine-tuning run is certified for production deployment."

### Follow-up 2: "Why does MultipleNegativesRankingLoss (MNRL) benefit from large batch sizes, and how do you achieve large batches on limited GPU VRAM?"
- **Interviewer's Goal:** Testing understanding of contrastive learning batch dynamics and memory optimization.
- **Candidate Delivery:**
  > "MNRL uses all other documents in the mini-batch as negative samples. In a batch of size `B`, each query sees `B - 1` negatives.
  > As `B` increases from 16 to 256, the task becomes harder and gradients become more informative, directly improving representation quality.
  > To achieve large batch sizes on memory-constrained GPUs:
  > 1. **Gradient Cache (GCA):** Decouples the representation computation from gradient calculation, allowing effective batch sizes of 1024 on a single GPU.
  > 2. **Mixed Precision (FP16 / BF16):** Cuts activation memory in half.
  > 3. **Distributed Data Parallel (DDP) with Cross-Device Negative Gathering:** Gathers negative embeddings across all cluster GPUs."

### Follow-up 3: "What happens if you accidentally include identical duplicate documents in an MNRL training batch?"
- **Interviewer's Goal:** Testing understanding of contrastive loss edge cases.
- **Candidate Delivery:**
  > "If two identical (or near-identical) documents appear in the same batch as positive for Query A and positive for Query B, the model is forced to treat Document B as a **negative** for Query A.
  > Because the text is identical, the network tries to pull the representation toward Query A while simultaneously repelling it from Query A.
  > This causes **gradient instability, loss spikes, and representation collapse**. In production, we run **MinHash / LSH deduplication** on our training corpus to ensure that no semantically duplicate passages ever co-occur in the same training batch."

### Follow-up 4: "Why should you evaluate embedding models with both Dense and Sparse retrieval after fine-tuning?"
- **Interviewer's Goal:** Checking if the candidate understands hybrid search interplay.
- **Candidate Delivery:**
  > "Fine-tuning dense embeddings improves semantic matching, but can sometimes degrade the model's sensitivity to exact alphanumeric strings.
  > We evaluate:
  > 1. Dense retrieval alone (measuring semantic gains).
  > 2. Hybrid Dense + BM25 retrieval.
  > If hybrid retrieval does not improve, or if exact code lookups regress, we recalibrate the fusion weights (RRF `k`) or adjust the hard-negative mining balance."

### Follow-up 5: "What is Matryoshka Representation Loss and how is it integrated during embedding fine-tuning?"
- **Interviewer's Goal:** Testing awareness of modern state-of-the-art embedding training techniques.
- **Candidate Delivery:**
  > "Matryoshka Representation Loss computes the contrastive loss across **multiple prefix dimension slices simultaneously** (e.g., at dimensions 64, 128, 256, 512, and 768).
  > The total loss is the weighted sum of losses across all sliced dimensions:
  > `L_total = sum( w_d * L(vectors[:, :d]) )`.
  > This forces the model to pack the highest-entropy semantic variance into the earliest dimensions, enabling downstream vector databases to truncate vectors to 256 dimensions at query time while preserving 97%+ of full-dimension accuracy."

---

## I. Common Mistakes and Misconceptions

### 1. Training with Only Easy Negatives
- ❌ **Inaccurate Candidate Statement:** *"We trained our embedding model using random document pairs as negatives, and our training loss dropped to zero in 2 epochs!"*
- ⚠️ **Why It Is Inaccurate:** Loss dropped to zero because random negatives are trivially easy to separate. The gradients were zero, and the model learned almost no new domain knowledge.
- ✅ **Technically Rigorous Delivery:** *"Near-zero loss with easy negatives indicates training stagnation. Enterprise fine-tuning requires hard-negative mining to force the model to learn fine-grained boundary distinctions."*

### 2. Forgetting that Embedding Fine-Tuning Invalidates the Vector Database
- ❌ **Inaccurate Candidate Statement:** *"We fine-tuned our embedding model in staging; tonight we will push the new model weights to the query API service."*
- ⚠️ **Why It Is Inaccurate:** If the query service embeds queries with `Model_v2` while the vector database contains vectors generated by `Model_v1`, the cosine similarities will be completely corrupted nonsense.
- ✅ **Technically Rigorous Delivery:** *"Model deployment must be coordinated with a complete re-embedding of the document store and an atomic blue-green index alias swap."*

### 3. Confusing Sentence-BERT with Full LLM Fine-Tuning
- ❌ **Inaccurate Candidate Statement:** *"We fine-tuned LLaMA-70B using Triplet Loss to improve our vector search."*
- ⚠️ **Why It Is Inaccurate:** Generative decoders like LLaMA-70B are not embedding models; they are autoregressive token generators. Embedding fine-tuning is performed on bidirectional encoder architectures (e.g. BGE, ModernBERT, MiniLM).
- ✅ **Technically Rigorous Delivery:** *"Embedding fine-tuning applies metric learning to encoder models for search representations. Generative LLMs are adapted using instruction tuning or LoRA for conversational synthesis."*

---

## J. Practical Exercise: Triplet Loss Implementation & Margin Mechanics

### Scenario
Implement a vectorized PyTorch/NumPy Triplet Loss function with configurable margin `alpha`. Demonstrate:
1. Zero loss on Easy Triplets.
2. Moderate loss on Semi-Hard Triplets.
3. High loss on Hard Triplets.

---

### Benchmark Solution

```python
import numpy as np

class TripletLossCalculator:
    def __init__(self, margin: float = 0.5):
        self.margin = margin

    def euclidean_distance_sq(self, u: np.ndarray, v: np.ndarray) -> float:
        """Computes squared L2 distance: ||u - v||^2"""
        return float(np.sum((u - v) ** 2))

    def compute_loss(self, anchor: np.ndarray, positive: np.ndarray, negative: np.ndarray) -> dict:
        """
        Computes Triplet Loss: max(0, D(A, P) - D(A, N) + margin)
        """
        d_ap = self.euclidean_distance_sq(anchor, positive)
        d_an = self.euclidean_distance_sq(anchor, negative)

        raw_loss = d_ap - d_an + self.margin
        loss = max(0.0, raw_loss)

        # Classify triplet category
        if d_an > d_ap + self.margin:
            category = "EASY (Loss = 0, No Gradients)"
        elif d_an < d_ap:
            category = "HARD (Negative is closer than Positive!)"
        else:
            category = "SEMI-HARD (Negative violates safety margin)"

        return {
            "d_ap": round(d_ap, 4),
            "d_an": round(d_an, 4),
            "margin": self.margin,
            "loss": round(loss, 4),
            "category": category
        }

# Verification Run
if __name__ == "__main__":
    calc = TripletLossCalculator(margin=0.5)

    anchor = np.array([1.0, 0.0, 0.0])
    positive = np.array([0.9, 0.1, 0.0])  # Close to anchor: D(A,P) = (0.1)^2 + (0.1)^2 = 0.02

    # Case 1: Easy Negative (Far away)
    easy_negative = np.array([0.0, 1.0, 0.0])  # D(A,N) = 1.0 + 1.0 = 2.0
    res_easy = calc.compute_loss(anchor, positive, easy_negative)
    print("--- CASE 1: EASY NEGATIVE ---")
    print(res_easy)
    assert res_easy["loss"] == 0.0

    # Case 2: Semi-Hard Negative (D(A,P) < D(A,N) < D(A,P) + margin)
    # D(A,P) = 0.02. Margin = 0.5. We need D(A,N) between 0.02 and 0.52.
    semi_negative = np.array([0.7, 0.3, 0.0])  # D(A,N) = 0.09 + 0.09 = 0.18
    res_semi = calc.compute_loss(anchor, positive, semi_negative)
    print("\n--- CASE 2: SEMI-HARD NEGATIVE ---")
    print(res_semi)
    assert res_semi["loss"] > 0.0 and res_semi["loss"] < calc.margin

    # Case 3: Hard Negative (D(A,N) < D(A,P) -> closer than positive!)
    hard_negative = np.array([0.95, 0.05, 0.0])  # D(A,N) = 0.0025 + 0.0025 = 0.005
    res_hard = calc.compute_loss(anchor, positive, hard_negative)
    print("\n--- CASE 3: HARD NEGATIVE ---")
    print(res_hard)
    assert res_hard["loss"] > calc.margin
    print("\n[SUCCESS] Triplet loss mechanics and gradient zones verified.")
```

---

## K. Revision Notes (Rapid-Recall Deck)

### Key Takeaways
1. **Domain Distribution Shift:** Off-the-shelf models fail on proprietary acronyms and domain distinctions; fine-tuning warps the embedding manifold.
2. **Triplet Loss Equation:** `Loss = max(0, D(A, P) - D(A, N) + margin)`. Margin forces a geometric safety buffer.
3. **Easy Negatives Cause Stagnation:** Random negatives produce 0 loss and 0 gradients; hard-negative mining is mandatory.
4. **Sanitize Mined Negatives:** Use a cross-encoder to filter out unannotated true positives (false negatives).
5. **Re-Embedding Invariant:** Fine-tuning an embedding model invalidates 100% of existing vector indices.

### Important Distinctions
- **Triplet Loss vs. MultipleNegativesRankingLoss:** Triplet uses explicit `(A, P, N)` tuples; MNRL forms negatives dynamically from other batch items in a single pass.
- **Semi-Hard vs. Hard Negatives:** Semi-hard negatives are farther than positives but inside the margin; Hard negatives are closer than positives.

### Compact Mental Model
> *"Contrastive learning is a system of springs and magnets: the positive is tied to the anchor by an attractive spring; hard negatives are opposing magnets that violently repel when they enter the margin zone."*

### 5 Rapid-Recall Questions

1. **Q: What happens mathematically if you train Triplet Loss with only easy negatives?**  
   *A:* `D(A, N) > D(A, P) + margin`, resulting in `Loss = 0` and zero gradient updates, halting model learning.

2. **Q: What is a False Negative in negative mining and why is it dangerous?**  
   *A:* An unannotated passage that is actually a valid answer. Training against it forces the model to push valid answers away from the query.

3. **Q: What is the primary advantage of MultipleNegativesRankingLoss (MNRL) over traditional Triplet Loss?**  
   *A:* It uses in-batch negatives (`B-1` negatives per query), eliminating the need for explicit negative tuple construction and maximizing GPU tensor efficiency.

4. **Q: Why must you re-embed the entire vector database after fine-tuning an embedding model?**  
   *A:* Fine-tuning changes the neural weights, creating a completely new coordinate space. Vectors from different models cannot be compared.

5. **Q: What is the risk of setting the Triplet margin `alpha` too high (e.g. 2.0)?**  
   *A:* The loss cannot be satisfied, causing continuous massive gradient updates that lead to representation collapse.

### Spaced-Revision Checklist
- [ ] **24 Hours After Study:** Derive Triplet Loss formula and draw the 3 distance zones on paper.
- [ ] **3 Days After Study:** Deliver Section B (Short Spoken Answer) aloud in under 90 seconds.
- [ ] **7 Days After Study:** Review the False Negative Sanitization pipeline in Section C.
- [ ] **30 Days After Study:** Re-run the TripletLossCalculator exercise in Section J.
