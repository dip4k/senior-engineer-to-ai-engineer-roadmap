# Case Study CS-03: Production High-Throughput Financial Dispute Classifier

- **System Scope:** Automated Banking Transaction Dispute & Fraud Intake Triage
- **Throughput:** 250,000 Inquiries / Day (~50 QPS Peak)
- **Target SLA:** Sub-50ms Classification Latency
- **Cost Envelope:** < $2,500 / Month Total Infrastructure Budget
- **Primary Operational Goal:** Maximize straight-through auto-processing on standard disputes while guaranteeing zero missed high-liability fraud rings through calibrated human abstention.

---

## 1. Executive Summary & Problem Framing

A Tier-1 commercial retail bank processes 250,000 card transaction disputes, chargeback inquiries, and suspected fraudulent transfers daily.
- **Class Distribution:**
  - `CLASS_0: STANDARD_MERCHANT_DISPUTE` (96.0% - 240,000 claims/day): e.g., double billing, merchandise not received, canceled subscription.
  - `CLASS_1: INCOMPLETE_DOCUMENTATION` (3.0% - 7,500 claims/day): Missing receipt, vague timeline, unverified transaction ID.
  - `CLASS_2: SUSPECTED_FRAUD_OR_TAKEOVER` (1.0% - 2,500 claims/day): Stolen credentials, unauthorized wire, organized fraud syndicate signature.

### The Business Mandate:
- **Financial Risk:** An undetected fraud dispute (False Negative on Class 2) costs the bank an average of **$15,000 in unrecoverable liability**.
- **Operational Cost:** A manual review by a human fraud investigator costs **$75 per case**.
- **Constraint:** Human review capacity is capped at **25,000 cases/day**. The model must automate at least 85% of traffic while keeping error rates on automated claims below 0.2%.

---

## 2. Model Selection & TCO Benchmarking

```
┌────────────────────────────────────────────────────────────────────────┐
│                   TCO & LATENCY BENCHMARK MATRIX (250K REQ/DAY)         │
├────────────────────┬────────────────────┬──────────────┬───────────────┤
│ CANDIDATE ARCH     │ INFERENCE LATENCY  │ MONTHLY COST │ ACCURACY / F1 │
├────────────────────┼────────────────────┼──────────────┼───────────────┤
│ Option A: GPT-4o   │ 1,200ms – 1,800ms  │ $33,750 / mo │ Macro-F1: 0.88│
│ (Commercial API)   │ (Violates 50ms SLA)│ (Prohibitive)│ (Uncalibrated)│
│                    │                    │              │               │
│ Option B: LLaMA-8B │ 180ms – 350ms      │ $6,000 / mo  │ Macro-F1: 0.91│
│ (LoRA Self-Hosted) │ (Exceeds SLA)      │ (4x A10G)    │ (Moderate)    │
│                    │                    │              │               │
│ Option C: DeBERTa  │ **14ms – 22ms**    │ **$1,500/mo**│ **Macro-F1:   │
│ (Fine-Tuned v3-L)  │ **(Satisfies SLA)**│ **(2x A10G)**│ **0.95 (Best)│
└────────────────────┴────────────────────┴──────────────┴───────────────┘
```
- **Architectural Decision:** **Fine-Tuned DeBERTa-v3-Large**. An encoder architecture processes inputs bidirectionally, outputs deterministic logit arrays, runs at sub-20ms latency, and costs 95% less than commercial LLMs.

---

## 3. End-to-End Classification System Architecture

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    In["📄 Incoming Dispute Text\n(Web Form, Mobile App, Email)"] --> Pre["🧹 Feature Extraction & PII Scrubbing\n(Regex + Named Entity Recognition)"]
    Pre --> Model["⚙️ Fine-Tuned DeBERTa-v3-Large\n(Exported to TensorRT / ONNX Runtime)"]
    
    Model --> Logits["📊 Raw Logits Output\n#91;z_std, z_inc, z_fraud#93;"]
    Logits --> Calib["📐 Platt Temperature Scaling\nP_i = Softmax(z_i / 1.38)"]
    
    Calib --> CostGate{"⚖️ Asymmetric Cost Gate\n& Selective Abstention"}
    
    CostGate -->|"P(Fraud) >= 0.12"| FraudQueue["🚨 High-Risk Fraud Queue\n(Immediate Account Freeze)"]
    CostGate -->|Dispute Amount > $10,000| HighValQueue["💰 High-Value Adjuster Queue\n(Mandatory Human Review)"]
    CostGate -->|"Max Conf < 0.85\n(Ambiguous)"| HumanQueue["👤 Standard Adjuster Queue\n(Selective Abstention)"]
    CostGate -->|"P(Std) >= 0.85 & Amt <= $10k"| AutoApprove["✅ Straight-Through Processing\n(Auto-Refund Issued in 35ms)"]

    style In fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style Model fill:#fff3e0,stroke:#e65100,color:#e65100
    style Calib fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style AutoApprove fill:#c8e6c9,stroke:#1b5e20,color:#003300
    style FraudQueue fill:#ffebee,stroke:#c62828,color:#b71c1c
    style HumanQueue fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
```

---

## 4. Engineering Deep Dive: Imbalance & Calibration Mechanics

### 1. Training with Focal Loss
To prevent 240,000 standard disputes from drowning out the 2,500 fraud cases during training:
- **Loss Objective:** Multi-Class Focal Loss with `gamma = 2.0` and class weighting:
  `alpha = [0.1, 0.3, 0.6]`.
- Down-weights easy majority examples; forces gradients to focus on subtle syntactical differences between legitimate and fraudulent merchant claims.

### 2. Platt Scaling Calibration
Raw Softmax outputs exhibited an **Expected Calibration Error (ECE) of 0.14** (severe overconfidence).
- We fit a temperature parameter `T_cal = 1.38` on a held-out validation set of 10,000 audited disputes.
- Post-calibration, **ECE dropped to 0.024**, guaranteeing that a 0.85 confidence score reflects an empirical 85% true positive rate.

### 3. Asymmetric Decision Thresholding
Given:
- `C_FN(Fraud) = $15,000` (Unrecovered loss)
- `C_FP(Fraud) = $75` (Adjuster review cost)
- Optimal theoretical threshold:
  `tau = (75 / 75 + 15,000) ~= 0.005`
- In practice, to bound human queue volume within our 25,000 cases/day capacity, we set the operational **Fraud Escalation Threshold at `P(Fraud) >= 0.12`**. Any claim with `>= 12%` calibrated fraud likelihood is flagged for investigation.

---

## 5. Production Performance & Financial Outcomes

```
PRODUCTION AUDIT SCORECARD (AFTER 90 DAYS IN PRODUCTION):
├─ Total Claims Processed:       22,500,000
├─ Straight-Through Automated:   19,800,000 (88.0% Coverage)
├─ Routed to Human Review:       2,700,000 (12.0% Abstention)
│
├─ Selective Risk on Auto:       0.12% (Far below 0.20% ceiling!)
├─ Fraud Detection Recall:       96.2% of all fraud caught!
├─ p95 Service Latency:          21.4 milliseconds
└─ Net Operational Savings:      $8.4 Million / Quarter
```

---

## 6. Continuous Observability & Drift Monitoring

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart LR
    Traffic["🌐 Live Production Stream"] --> Shadow["🔍 Shadow Telemetry Collector"]
    
    Shadow --> KS["📊 Population Stability Index (PSI)\nTrigger Alert if PSI > 0.20"]
    Shadow --> Brier["📉 Brier Score Monitor\nTrack on Human-Audited Batches"]
    Shadow --> Queue["📈 Queue Inflow Telemetry\nAlert if Abstention > 16%"]
    
    KS --> Retrain["🔄 Automated Retraining Pipeline"]
    Brier --> Retrain
    Queue --> Retrain

    style Traffic fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style Shadow fill:#fff3e0,stroke:#e65100,color:#e65100
    style Retrain fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
```

- **PSI Alerting:** Daily checks on word embedding distributions. An influx of holiday scams triggered an automated alert on Day 48, initiating a fine-tuning run with recent data within 6 hours.
- **Delayed-Feedback Alignment:** Randomly sample 0.5% of straight-through approved claims for retrospective human audit after 30 days to verify that automated error rates remain sub-0.2%.
