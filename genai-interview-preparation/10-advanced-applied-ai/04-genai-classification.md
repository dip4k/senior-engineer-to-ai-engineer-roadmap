# Module 18: High-Reliability GenAI Classification Systems

- **Track:** Round 3 (GenAI System Optimization)
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 3.0 hours
- **Prerequisites:** Module 07 (Transformer Foundations), Module 10 (LLM Adaptation), Probability & Statistics (Confusion Matrices, Precision/Recall)
- **Authoritative Resources:**
  - *Guo et al. (2017)* - [On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599) - Sections 1–3 (Verified: 2026-10-10)
  - *Geifman & El-Yaniv (2017)* - [Selective Classification for Deep Neural Networks (Abstention)](https://arxiv.org/abs/1705.08500) (Verified: 2026-10-10)
  - *He & Garcia (2009)* - [Learning from Imbalanced Data](https://ieeexplore.ieee.org/document/5128907) (Verified: 2026-10-10)

---

## A. Interview Question

> **"You are tasked with designing an enterprise insurance claims triage classifier processing 250,000 incoming claims per day into three categories: Standard Auto-Approval (96%), Incomplete Documentation (3%), and Suspected Fraud (1%). Why is a model with 97% raw accuracy completely useless for this business, how do you handle extreme class imbalance, how do you calibrate confidence scores, and how do you design an automated selective abstention policy to route edge cases to human adjusters?"**

- **Difficulty Tier:** Senior / Staff Architect
- **Competency Evaluated:** Cost-Sensitive Classification, Metric Invariants under Class Imbalance, Probability Calibration (ECE/Brier), Selective Abstention (Reject Option), Production Drift Observability.

---

## B. Short Interview-Ready Answer

### 1. 30-Second Spoken Pitch (The Opening Hook)
> "In skewed enterprise distributions, raw Accuracy is a vanity metric: a dummy model predicting 'Standard Approval' 100% of the time gets **96% accuracy** while catching **zero fraud**, bankrupting the business. We evaluate using **Per-Class Precision, Recall, and an Asymmetric Cost Matrix**, calibrating model logits with Platt Scaling so confidence reflects true empirical probability before routing."

### 2. 60-Second Architectural Deep-Dive (Unpack If Not Interrupted)
> "To engineer high-reliability enterprise classification:
> 1. **Model Architecture:** Benchmark a fine-tuned encoder (DeBERTa-v3) against an LLM. An encoder delivers sub-20ms latency and stable logits at 1/50th the hosting cost of an LLM.
> 2. **Probability Calibration:** Deep networks are notoriously overconfident. We calibrate logits using **Platt Scaling (Temperature Scaling)** on held-out validation data to minimize Expected Calibration Error (ECE).
> 3. **Selective Abstention (The Reject Option):** When calibrated confidence falls in the uncertainty band (0.40 to 0.75), or when financial liability exceeds $25,000, the system automatically **abstains** and dispatches the claim to a human adjuster.
> 4. **Drift Observability:** Track Population Stability Index (PSI) to detect input feature drift and concept drift in production."

### 3. Senior Bottom-Line
> "In mission-critical classification, an AI system that knows when to abstain to a human expert is infinitely more valuable than an overconfident model that guesses."

---

## C. First-Principles Explanation

### 1. The Accuracy Paradox & The Cost Matrix

Consider an insurance intake pipeline with `N = 100,000` daily claims:
- **Class A (Standard Approval):** 96,000 claims (96%)
- **Class B (Incomplete Docs):** 3,000 claims (3%)
- **Class C (Suspected Fraud):** 1,000 claims (1%)

```
THE DEGENERATE NAIVE PREDICTOR:
Predicts "Class A: Standard Approval" for 100% of claims.
├─ Accuracy: 96,000 / 100,000 = 96.0% (Looks amazing to non-technical executives!)
├─ Fraud Caught (Recall): 0 / 1,000 = 0.0%
└─ Financial Impact: 1,000 fraudulent claims approved without review!
```

#### The Asymmetric Business Cost Matrix (`C`):
In enterprise systems, errors do not have equal financial costs:

```
BUSINESS COST MATRIX ($ Loss per Decision):
                       Actual: Standard    Actual: Incomplete    Actual: Fraud
Predicted: Standard    $0                  $250 (Rework cost)    $50,000 (Loss!)
Predicted: Incomplete  $50 (Customer delay)$0                    $50,000 (Loss!)
Predicted: Fraud       $100 (Adjuster rev) $100 (Adjuster rev)   $0 (Loss averted!)
```
- **False Negative on Fraud (Predicting Standard when Fraudulent):** `Cost = $50,000`.
- **False Positive on Fraud (Predicting Fraud when Standard):** `Cost = $100` (one hour of adjuster review).
- Therefore, the optimal decision boundary must be heavily shifted to prioritize **Fraud Recall over Fraud Precision**.

---

### 2. Probability Calibration: Why Softmax Output != True Confidence

In modern deep neural networks and LLMs, the output of Softmax is **uncalibrated**:
- If an LLM outputs a probability of `0.95` for the `Fraud` label, does that mean that across 100 such predictions, 95 are actually fraudulent?
- **Empirical Reality (Guo et al., 2017):** Modern networks are **severely overconfident**. A model outputting `0.95` confidence is often right only 70% of the time due to over-parameterization and cross-entropy loss minimization.

```
RELIABILITY DIAGRAM (CALIBRATION CURVE):
1.0 ┌                                       / (Perfect Calibration: Conf == Acc)
    │                                     /
A   │                                   /  * <-- Overconfident Model
C   │                                 /     (Outputs 0.90, but Accuracy is 0.65!)
C   │                               /
    │                             /
0.0 └────────────────────────────┴────────────────
    0.0                     CONFIDENCE        1.0
```

#### Expected Calibration Error (ECE):
Partitions predictions into `M` confidence bins (e.g. 10 bins of width 0.1):
`ECE = sum_{m=1}^M (|B_m| / N) |acc(B_m) - conf(B_m)|`
A production system requires `ECE < 0.05`.

#### Post-Processing Calibration (Platt Temperature Scaling):
To calibrate probabilities without retraining model weights:
1. Divide logits by a single learned positive scalar `T_cal`:
   `P_i = exp(z_i / T_cal) / sum(exp(z_j / T_cal))`
2. Fit `T_cal` on a held-out validation set to minimize negative log-likelihood (NLL).
3. If `T_cal > 1`, the model was overconfident; temperature scaling softens the distribution, aligning confidence with true empirical frequency.

---

### 3. Selective Classification (The Abstention / Reject Option)

In mission-critical enterprise systems, the model does not have to make a decision on 100% of inputs (Geifman & El-Yaniv, 2017):

```
SELECTIVE CLASSIFICATION RULE:
            ┌── Standard Classification (if Confidence >= τ_high)
Decision =  ├── Immediate Fraud Escalation (if P(Fraud) >= τ_fraud_low)
            └── ABSTAIN / Route to Human Review (if τ_low <= Confidence < τ_high)
```

- **Coverage (`C`):** The percentage of incoming traffic classified automatically by the model.
- **Selective Risk (`R`):** The error rate on the automated portion of traffic.
- **The Senior Trade-off:** By allowing the model to **abstain on the most ambiguous 15% of traffic**, the error rate on the remaining 85% automated traffic drops from 8% to under 0.4%!

---

## D. Mental Model & Architecture

### The Airport Security Metaphor (TSA PreCheck vs. Secondary Screening)
- **Class A (Standard Approval - 96%):** The **TSA PreCheck line**: 96% of travelers walk through the metal detector with zero manual friction; high throughput.
- **The Model is the Initial Scanner:** It makes instant automated passes on clear cases.
- **Selective Abstention is the Swab / Bag Search (Secondary Screening):** Whenever the scanner detects ambiguous density (calibrated confidence below threshold), it does **not** arrest the traveler or let them board blindly. It shunts the bag to a human TSA officer (Human Adjuster Queue).
- **Class C (Suspected Fraud - 1%):** An immediate red alert requiring supervisor escalation.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    Claim["📄 Incoming Claim Record"] --> Model["⚙️ Fine-Tuned Classifier\n(DistilBERT / LLaMA-LoRA)"]
    Model --> Calib["📐 Temperature Calibration\n(Platt Scaling: z / T_cal)"]
    
    Calib --> Check{"⚖️ Decision Logic & Cost Gate"}
    
    Check -->|"P(Std) >= 0.95 & Amt < $10k"| Auto["✅ Path 1: Auto-Approve\n(85% of volume | sub-50ms)"]
    Check -->|"P(Fraud) >= 0.30"| Fraud["🚨 Path 2: Fraud Investigation Unit\n(Immediate freeze & audit)"]
    Check -->|Ambiguous: 0.30 < Conf < 0.95\nOR Dollar Amount > $25k| Abstain["👤 Path 3: Human Adjuster Queue\n(Selective Abstention)"]

    style Claim fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style Model fill:#fff3e0,stroke:#e65100,color:#e65100
    style Auto fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style Fraud fill:#ffebee,stroke:#c62828,color:#b71c1c
    style Abstain fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
```

---

## E. Concrete Enterprise Scenario: Commercial Insurance Intake

### The Scenario
A nationwide auto insurer handles 250,000 glass and collision repair claims per day:
- **Fraud Ring Attack:** Organized rings submit digitally altered photos of windshield cracks with forged repair shop invoices.

### Step 1: Baseline Architecture Comparison
- **Option A (Prompting GPT-4o):**
  - Latency: 1,400ms per claim.
  - Cost: 250,000 claims * 800 tokens * $5.00 / 1M tokens ~= **$1,000/day -> $365,000/year** in API bills!
- **Option B (Fine-Tuned DeBERTa-v3-Large on 2x A10G GPUs):**
  - Latency: **18ms per claim**.
  - Cost: 2 cloud GPUs = **$1,500/month -> $18,000/year**.
  - **Decision:** Fine-Tuned DeBERTa selected on latency, cost, and output calibration.

### Step 2: Imbalanced Training & Asymmetric Cost Thresholding
During training on 100,000 historical claims:
1. Applied **Focal Loss** (`gamma = 2.0`) to penalize hard-to-classify rare fraud cases.
2. Calibrated probabilities on 10,000 validation cases (`T_cal = 1.42`).
3. **Threshold Calibration:**
   - Standard threshold of 0.50 missed 35% of fraud cases.
   - Using the cost matrix (\`50,000 loss vs`100 review), we lower the **Fraud Trigger Threshold to `P(Fraud) >= 0.18`**.
   - If `P(Fraud) >= 0.18`, the claim is automatically flagged for adjuster review.
4. **Outcome:** Caught **94% of fraud attempts** (Fraud Recall = 0.94) while maintaining an automated straight-through processing rate of 88% on legitimate claims.

---

## F. Trade-offs and Architectural Alternatives

| Classification Architecture | Inference Latency | Infrastructure Cost (250k Req/Day) | Calibration Quality | Handling Class Imbalance | Handling Complex Unstructured Text |
|---|---|---|---|---|---|
| **Heuristic Regex / Rule Engine** | **<1ms** | Negligible | Poor (Binary 0/1) | Manual weighting | Very Poor (Brittle) |
| **Traditional ML (XGBoost on Tabular)**| 2ms–5ms | Low (CPU instances) | Good (Tree calibration)| High (Scale pos weight) | Fails on unstructured text narratives |
| **Fine-Tuned Small Encoder (DeBERTa)**| **15ms–25ms** | Low (1–2 GPUs: ~$1.5k/mo) | **Highest (Platt scaling)**| **High (Focal loss / class weights)**| **Excellent** |
| **LLM + Prompt Engineering (GPT-4o)** | 800ms–2000ms | Extreme (~$30k/mo) | Poor (Uncalibrated logprobs)| Moderate | Highest (Broad contextual reasoning) |
| **LLM with Constrained JSON Output** | 400ms–800ms | High (Self-hosted 8B: ~$4k/mo)| Moderate | Moderate | High |

---

## G. Senior-Engineer Perspective: Production Drift & Observability

### 1. The Two Faces of Drift in Production
A classifier deployed in production degrades over time due to two distinct phenomena:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        DATA DRIFT VS. CONCEPT DRIFT                    │
├───────────────────────────────────┬────────────────────────────────────┤
│ DATA DRIFT (P(X) Shifts)          │ CONCEPT DRIFT (P(Y | X) Shifts)    │
├───────────────────────────────────┼────────────────────────────────────┤
│ The input text distributions      │ The relationship between input text│
│ change, but real-world rules hold.│ and true business label changes.   │
│                                   │                                    │
│ Example: A hailstorm hits Texas;  │ Example: Fraud rings adopt a new   │
│ claims spike with words like      │ invoice forgery format that        │
│ "roof", "golf ball", "dent".      │ previously looked legitimate.      │
│                                   │                                    │
│ Detection: Population Stability   │ Detection: Human audit discrepancy │
│ Index (PSI) on input embeddings.  │ in manual review queues.           │
└───────────────────────────────────┴────────────────────────────────────┘
```

### 2. Operational Monitoring Dashboard
- **Population Stability Index (PSI):** Alert if PSI `> 0.2` on weekly token distributions.
- **Abstention Rate Telemetry:** If human queue routing spikes from 12% to 28%, a data distribution shift has occurred (triggering automated retraining alerts).
- **Brier Score Tracking:** On claims audited by human senior adjusters, track empirical Brier score:
  `Brier = (1 / N) sum (P_pred - Y_actual)^2`.

---

## H. Common Interview Follow-ups

### Follow-up 1: "Why is Focal Loss superior to standard Cross-Entropy Loss for training imbalanced text classifiers?"
- **Interviewer's Goal:** Probing loss function mathematical mechanics.
- **Candidate Delivery:**
  > "Standard Cross-Entropy loss sums errors equally across all samples: `Loss = -log(p_t)`.
  > When 96% of samples are easy standard claims, thousands of tiny gradient updates from easy samples overwhelm the total loss, drowning out the signal from the 1% rare fraud class.
  > **Focal Loss (Lin et al., 2017)** adds a modulating factor `(1 - p_t)^gamma`:
  > `Loss_Focal = -(1 - p_t)^gamma log(p_t)`.
  > When a sample is well-classified (`p_t = 0.98`), the factor `(1 - 0.98)^2 = 0.0004` scales its loss contribution to near zero.
  > This dynamically down-weights easy examples during training, focusing 95%+ of the model's gradient capacity on ambiguous and rare fraud cases."

### Follow-up 2: "How do you calculate the optimal decision threshold `tau` given an explicit financial cost matrix?"
- **Interviewer's Goal:** Testing bridge between machine learning math and business economics.
- **Candidate Delivery:**
  > "Under binary classification between Normal (`Y=0`) and Fraud (`Y=1`):
  > Let `C_FP` be the cost of a False Positive ($100 manual review cost).
  > Let `C_FN` be the cost of a False Negative ($50,000 unrecovered fraud loss).
  > By Bayesian Decision Theory, to minimize expected financial loss, we classify as Fraud whenever the expected loss of predicting Normal exceeds the expected loss of predicting Fraud:
  > `P(Fraud) * C_FN >= (1 - P(Fraud)) * C_FP`.
  > Solving for threshold `tau`:
  > `tau = C_FP / (C_FP + C_FN) = 100 / (100 + 50,000) ~= 0.00199`.
  > If the calibrated probability of fraud exceeds **0.2%**, the economically optimal decision is to flag the claim for review!"

### Follow-up 3: "Why can't you calibrate LLM probabilities using raw output token logprobs?"
- **Interviewer's Goal:** Testing deep awareness of autoregressive logprob behavior.
- **Candidate Delivery:**
  > "When prompting an LLM for classification (e.g. *'Output YES or NO'*):
  > 1. Token logprobs reflect the next-token probability conditioned on the specific prompt phrasing, not the true posterior distribution over classes.
  > 2. LLMs suffer from **Token Normalization Artifacts**: the token `Yes` vs `YES` vs `yes` splits probability mass across multiple vocabulary IDs.
  > 3. Verbalized confidence (*'I am 95% confident'* ) suffers from sycophancy and training RLHF bias.
  > In production, if using an LLM, we sum logprobs over all synonym token variations, apply temperature calibration against a held-out set, or train a dedicated classification head on top of the encoder."

### Follow-up 4: "What is Isotonic Regression and when is it preferred over Platt Temperature Scaling for calibration?"
- **Interviewer's Goal:** Probing knowledge of parametric vs non-parametric calibration.
- **Candidate Delivery:**
  > "Platt Scaling is a **parametric method**: it fits a sigmoid curve using a single parameter `T_cal`. It assumes the uncalibrated error is monotonic and sigmoid-shaped.
  > **Isotonic Regression** is a **non-parametric method**: it fits a piecewise constant non-decreasing step function.
  > - We use **Platt Scaling** when the validation set is small (<1,000 samples) because it prevents overfitting.
  > - We use **Isotonic Regression** when we have large calibration datasets (>10,000 samples) and the calibration curve has non-sigmoid distortions."

### Follow-up 5: "How do you detect Concept Drift in a production claims classifier when ground truth labels take 60 days to settle?"
- **Interviewer's Goal:** Testing real-world delayed-feedback loop engineering.
- **Candidate Delivery:**
  > "In insurance, fraud labels are often verified months later after investigation, creating a 60-day ground-truth feedback delay.
  > To detect drift without waiting 60 days:
  > 1. **Monitor Input Data Drift (Proxy):** Track embedding distribution shifts using Maximum Mean Discrepancy (MMD) or Kolmogorov-Smirnov tests on claim features.
  > 2. **Monitor Model Output Stability:** Track daily class prediction ratios. If the model suddenly starts predicting 4% fraud instead of 1%, drift has occurred.
  > 3. **Accelerated Human Audit Sampling:** Route a random 1% of claims to an express human audit team that verifies ground-truth labels within 48 hours, providing an early warning calibration indicator."

---

## I. Common Mistakes and Misconceptions

### 1. Optimizing for Accuracy on Imbalanced Data
- ❌ **Inaccurate Candidate Statement:** *"Our classification model is production-ready because it achieved 98% accuracy on the test set."*
- ⚠️ **Why It Is Inaccurate:** If the positive class represents 1% of the data, a model with 98% accuracy could have a **0% Recall on the critical class**, rendering it a total business failure.
- ✅ **Technically Rigorous Delivery:** *"We evaluate imbalanced systems using Per-Class Precision, Recall, Macro-F1, and business cost matrices, completely disregarding overall accuracy."*

### 2. Assuming Softmax Output is Calibrated Probability
- ❌ **Inaccurate Candidate Statement:** *"The model outputted 0.90 for Class B, so we can be 90% sure it's Class B."*
- ⚠️ **Why It Is Inaccurate:** Modern deep neural networks minimize cross-entropy loss by pushing logits to extreme values, producing severely overconfident probabilities that do not reflect empirical likelihood.
- ✅ **Technically Rigorous Delivery:** *"Raw Softmax outputs are uncalibrated scores. We apply Platt Temperature Scaling on validation data to align model confidence with true empirical accuracy."*

### 3. Forcing Every Input to Have a Hard Prediction
- ❌ **Inaccurate Candidate Statement:** *"Every incoming claim must be classified as either Standard, Incomplete, or Fraud."*
- ⚠️ **Why It Is Inaccurate:** High-liability edge cases with ambiguous text will result in catastrophic misclassifications if forced into a hard bucket.
- ✅ **Technically Rigorous Delivery:** *"We implement Selective Classification: ambiguous predictions and high-value claims are routed to an automated human review queue."*

---

## J. Practical Exercise: Cost-Sensitive Calibrated Classifier with Abstention

### Scenario
Build a complete Python triage engine:
1. Implements Temperature Scaling calibration: `P_i = Softmax(z_i / T_cal)`.
2. Evaluates the calibrated probabilities against an Asymmetric Financial Cost Matrix.
3. Implements an **Abstention Policy**: routes ambiguous cases to `HUMAN_ADJUSTER_QUEUE`.

---

### Benchmark Solution

```python
import numpy as np
from typing import Dict, List, Any

class EnterpriseTriageClassifier:
    def __init__(self, t_cal: float = 1.45, high_value_threshold: float = 25000.0):
        self.t_cal = t_cal  # Learned Platt temperature scalar
        self.high_value_threshold = high_value_threshold
        # Classes: 0 = Standard, 1 = Incomplete, 2 = Suspected Fraud
        self.class_names = ["STANDARD_APPROVAL", "INCOMPLETE_DOCUMENTATION", "SUSPECTED_FRAUD"]

    def _softmax(self, logits: np.ndarray) -> np.ndarray:
        scaled = logits / self.t_cal
        exp_z = np.exp(scaled - np.max(scaled))
        return exp_z / np.sum(exp_z)

    def classify_claim(self, raw_logits: np.ndarray, claim_amount: float) -> Dict[str, Any]:
        """
        Executes calibrated classification with selective abstention.
        """
        probs = self._softmax(raw_logits)
        p_standard, p_incomplete, p_fraud = probs[0], probs[1], probs[2]
        max_prob = float(np.max(probs))
        predicted_idx = int(np.argmax(probs))

        # --- RULE 1: HIGH FINANCIAL VALUE OVERRIDE ---
        if claim_amount >= self.high_value_threshold:
            return {
                "decision": "HUMAN_ADJUSTER_QUEUE",
                "reason": f"High claim amount (${claim_amount:,.2f}) requires human audit.",
                "calibrated_probabilities": {self.class_names[i]: round(float(probs[i]), 4) for i in range(3)},
                "coverage_automated": False
            }

        # --- RULE 2: ASYMMETRIC FRAUD SENSITIVITY ---
        # If calibrated fraud probability >= 0.18, escalate immediately!
        if p_fraud >= 0.18:
            return {
                "decision": "FRAUD_INVESTIGATION_UNIT",
                "reason": f"Fraud probability ({p_fraud:.2%}) exceeds risk threshold (18%).",
                "calibrated_probabilities": {self.class_names[i]: round(float(probs[i]), 4) for i in range(3)},
                "coverage_automated": True
            }

        # --- RULE 3: SELECTIVE ABSTENTION ON AMBIGUITY ---
        # If model confidence is below 0.80, abstain!
        if max_prob < 0.80:
            return {
                "decision": "HUMAN_ADJUSTER_QUEUE",
                "reason": f"Ambiguous prediction: max confidence ({max_prob:.2%}) below 80% SLA.",
                "calibrated_probabilities": {self.class_names[i]: round(float(probs[i]), 4) for i in range(3)},
                "coverage_automated": False
            }

        # --- RULE 4: HIGH-CONFIDENCE AUTOMATED STRAIGHT-THROUGH ---
        return {
            "decision": self.class_names[predicted_idx],
            "reason": f"High-confidence automated triage ({max_prob:.2%}).",
            "calibrated_probabilities": {self.class_names[i]: round(float(probs[i]), 4) for i in range(3)},
            "coverage_automated": True
        }

# Verification Run
if __name__ == "__main__":
    triage = EnterpriseTriageClassifier(t_cal=1.45, high_value_threshold=25000.0)

    # Case 1: Clear Standard Claim ($800 amount)
    # Logits strongly favor Standard (Index 0)
    res_1 = triage.classify_claim(raw_logits=np.array([4.5, 0.5, -2.0]), claim_amount=800.0)
    print("--- CASE 1: STANDARD CLAIM ---")
    print(res_1["decision"], "| Reason:", res_1["reason"])
    assert res_1["decision"] == "STANDARD_APPROVAL"
    assert res_1["coverage_automated"] is True

    # Case 2: Subtle Fraud Signal (Fraud logit moderate, but crosses 18% calibrated threshold)
    # Logits: Standard = 2.0, Incomplete = 1.0, Fraud = 1.8
    res_2 = triage.classify_claim(raw_logits=np.array([2.0, 1.0, 1.8]), claim_amount=4500.0)
    print("\n--- CASE 2: FRAUD SENSITIVITY ---")
    print(res_2["decision"], "| Reason:", res_2["reason"])
    assert res_2["decision"] == "FRAUD_INVESTIGATION_UNIT"

    # Case 3: Ambiguous Claim (Confused between Standard and Incomplete)
    # Logits: Standard = 2.0, Incomplete = 1.9, Fraud = -1.0
    res_3 = triage.classify_claim(raw_logits=np.array([2.0, 1.9, -1.0]), claim_amount=1200.0)
    print("\n--- CASE 3: AMBIGUOUS ABSTENTION ---")
    print(res_3["decision"], "| Reason:", res_3["reason"])
    assert res_3["decision"] == "HUMAN_ADJUSTER_QUEUE"
    assert res_3["coverage_automated"] is False

    # Case 4: High Value Override ($45,000 claim, even with 99% confident standard logits)
    res_4 = triage.classify_claim(raw_logits=np.array([6.0, -1.0, -2.0]), claim_amount=45000.0)
    print("\n--- CASE 4: HIGH-VALUE OVERRIDE ---")
    print(res_4["decision"], "| Reason:", res_4["reason"])
    assert res_4["decision"] == "HUMAN_ADJUSTER_QUEUE"
    assert res_4["coverage_automated"] is False

    print("\n[SUCCESS] Cost-sensitive classification, Platt calibration, and selective abstention verified.")
```

---

## K. Revision Notes (Rapid-Recall Deck)

### Key Takeaways
1. **The Accuracy Trap:** On 96% imbalanced data, predicting the majority class yields 96% accuracy with 0% utility; evaluate with Per-Class Precision, Recall, and Macro-F1.
2. **Business Asymmetric Costs:** False negatives on high-risk classes (fraud, cancer, security leaks) are hundreds of times more expensive than false positives.
3. **Platt Calibration:** Softmax probabilities are overconfident; use temperature scaling on validation data to ensure confidence equals true accuracy.
4. **Selective Abstention:** Route low-confidence (<80%) or high-financial-value cases to human review, dropping automated error rates to near zero.

### Important Distinctions
- **Data Drift vs. Concept Drift:** Data drift = inputs change (`P(X)`); Concept drift = the relationship between inputs and outputs changes (`P(Y | X)`).
- **Coverage vs. Selective Risk:** Coverage is the % of traffic automated; Selective Risk is the error rate strictly on the automated traffic.

### Compact Mental Model
> *"A production classifier is a TSA airport scanner: clear standard travelers walk through automatically; suspicious baggage triggers alarms; and ambiguous bags are shunted to human officers for manual inspection."*

### 5 Rapid-Recall Questions

1. **Q: Why is raw Accuracy a misleading metric for imbalanced classification?**  
   *A:* A model predicting the majority class 100% of the time can achieve high accuracy while completely failing to detect rare, high-value classes.

2. **Q: What is Expected Calibration Error (ECE)?**  
   *A:* The weighted average difference between the model's predicted confidence and its empirical accuracy across discrete confidence bins.

3. **Q: How does Platt Temperature Scaling calibrate probabilities without changing model accuracy?**  
   *A:* It divides all logits by a single positive scalar `T_cal` before Softmax. Because `T_cal` is monotonic, it alters probability steepness without changing the argmax ranking order.

4. **Q: What is Selective Abstention (the Reject Option)?**  
   *A:* The ability of a classification model to refuse to make an automated prediction on ambiguous samples, routing them to human review.

5. **Q: How does Focal Loss prevent easy majority samples from dominating training?**  
   *A:* It adds a modulating factor `(1 - p_t)^gamma` that scales the loss contribution of well-classified easy samples to near zero, focusing gradients on rare hard cases.

### Spaced-Revision Checklist
- [ ] **24 Hours After Study:** Derive the Bayesian decision threshold formula given `C_FP` and `C_FN` on paper.
- [ ] **3 Days After Study:** Deliver Section B (Short Spoken Answer) aloud in under 90 seconds.
- [ ] **7 Days After Study:** Review Section C (Expected Calibration Error) and Section G (Data vs. Concept Drift).
- [ ] **30 Days After Study:** Re-run the `EnterpriseTriageClassifier` exercise in Section J.
