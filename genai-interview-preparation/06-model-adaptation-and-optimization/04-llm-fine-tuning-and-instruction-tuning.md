# Module 10: LLM Adaptation: Pretraining, SFT & Instruction Tuning

- **Track:** Round 2 (Embeddings & LLMs)
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 2.5 hours
- **Prerequisites:** Module 07 (Transformer & BERT Foundations), Module 01 (RAG Architecture)
- **Authoritative Resources:**
  - *Ouyang et al. (2022)* - [Training language models to follow instructions with human feedback (InstructGPT)](https://arxiv.org/abs/2203.02155) - Sections 1–3 (Verified: 2026-10-10)
  - *Wei et al. (2021)* - [Finetuned Language Models are Zero-Shot Learners (FLAN)](https://arxiv.org/abs/2109.01652) (Verified: 2026-10-10)
  - *Kaplan et al. (2020)* - [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) (Verified: 2026-10-10)

---

## A. Interview Question

> **"Differentiate Pretraining, Continual Pretraining, Supervised Fine-Tuning (SFT), Instruction Tuning, and Full Fine-Tuning from first principles. How do memory and hardware requirements scale under full fine-tuning with 16-bit AdamW, what is Catastrophic Forgetting, and when should an enterprise fine-tune an LLM versus injecting knowledge via RAG?"**

- **Difficulty Tier:** Senior / Lead Architect
- **Competency Evaluated:** Model Adaptation Lifecycle, GPU Memory Budgeting (AdamW state overhead), Data Formatting, Architectural Decision Framework (RAG vs Fine-Tuning).

---

## B. Short Interview-Ready Answer

### 1. 30-Second Spoken Pitch (The Opening Hook)
> "Model adaptation spans a spectrum from unsupervised **Pretraining** to **Supervised Fine-Tuning (SFT)** and **Preference Alignment (RLHF / DPO)**. The cardinal architectural rule is: **Fine-tuning teaches form, style, structured schema formatting, and task alignment; RAG injects dynamic, verifiable, access-controlled factual knowledge.** Fine-tuning does not turn an LLM into an up-to-date knowledge base."

### 2. 60-Second Architectural Deep-Dive (Unpack If Not Interrupted)
> "**Full Fine-Tuning** updates 100% of weights. Under standard 16-bit mixed-precision with the **AdamW optimizer**, memory scales at **16 to 18 bytes per parameter**:
> - 2 bytes model weights + 2 bytes gradients + 12 bytes Adam states (4-byte master FP32 weights, 4-byte momentum, 4-byte variance).
> - An 8B model requires **~128 GB VRAM** solely for static optimizer states, requiring multi-GPU nodes before even accounting for KV cache or activations.
> 
> Additionally, full fine-tuning risks **Catastrophic Forgetting**, where learning specialized medical or legal tasks erodes general reasoning. In enterprise architecture, we only fine-tune when prompting and RAG cannot enforce complex output schemas, domain tone, or classification distributions."

### 3. Senior Bottom-Line
> "Never fine-tune to teach facts that change monthly; use RAG for knowledge and fine-tuning for behavior."

---

## C. First-Principles Explanation

### 1. The Model Adaptation Continuum

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart LR
    P["🔤 1. Pretraining\n(Trillions of Unlabeled Tokens)\nSelf-Supervised Causal Loss"] --> CP["⚙️ 2. Continual Pretraining\n(Domain Raw Corpus)\nUnsupervised Vocabulary Shift"]
    CP --> IT["📄 3. SFT / Instruction Tuning\n(Prompt-Response Pairs)\nTask & Behavioral Alignment"]
    IT --> AL["⚙️ 4. Preference Alignment\n(DPO / RLHF)\nSafety & Tone Optimization"]

    style P fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style CP fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style IT fill:#fff3e0,stroke:#e65100,color:#e65100
    style AL fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
```

#### Stage 1: Pretraining (Raw Base Model)
- **Objective:** Causal Language Modeling (CLM) minimizing cross-entropy loss over next-token prediction:
  `Loss_CLM = -sum log P(w_t | w_1, ..., w_t-1)`
- **Output:** A "Base Model" (e.g., LLaMA-3-Base). It is an autocomplete engine, not an assistant. If prompted with *"What is the capital of France?"*, it might complete with *"What is the capital of Germany? What is the capital of Spain?"* because it is completing a list from a geography worksheet.

#### Stage 2: Supervised Fine-Tuning (SFT) & Instruction Tuning
- **The Shift from Completion to Instruction:** Converts base models into assistants by training on formatted dialogue pairs:
  ```json
  {
    "instruction": "Summarize the customer complaint and extract the policy number.",
    "input": "Customer text: My water heater leaked on Oct 2nd. Policy #POL-99214...",
    "output": "Summary: Water heater leak on Oct 2nd.\nPolicy Number: POL-99214"
  }
  ```
- **Masked Target Loss:** During SFT, loss is calculated **strictly on the response tokens**, not on the prompt tokens. The model learns: *Given this instruction format, emit this structured response.*

#### Stage 3: Preference Alignment (RLHF / DPO)
- **RLHF (Reinforcement Learning from Human Feedback):** Trains a reward model on human comparisons, then updates the LLM using PPO (Proximal Policy Optimization).
- **DPO (Direct Preference Optimization):** Modern alternative that mathematically bypasses the separate reward model, optimizing the policy directly on `(Prompt, Chosen_Response, Rejected_Response)` triplets via a closed-form implicit reward loss.

---

### 2. Full Fine-Tuning GPU Memory Budgeting (The AdamW Math)

Why can't a senior engineer simply run full fine-tuning on a desktop GPU or single cloud instance?
Let us calculate the exact memory required to train a 16-bit model (FP16 or BF16) using the standard **AdamW optimizer**:

```
VRAM PER PARAMETER BREAKDOWN (16-Bit AdamW Training):
1. Model Parameters (FP16/BF16):         2 Bytes
2. Gradients (FP16/BF16):                2 Bytes
3. Optimizer States (AdamW):
   ├─ Master Weights Copy (FP32):        4 Bytes (Maintained in FP32 to prevent underflow)
   ├─ Momentum (1st moment, FP32):       4 Bytes
   └─ Variance (2nd moment, FP32):       4 Bytes
Total Static State Memory:               16 Bytes per parameter!
```

#### Real-World Model Memory Calculations:
- **7 Billion Parameter Model (e.g. LLaMA-3-8B):**
  - Static States: `8 * 10^9 params * 16 bytes ~= 128 GB VRAM`.
  - Plus Activations & KV cache (depending on batch size and sequence length): ~20–30 GB.
  - **Minimum Hardware:** `2 *` NVIDIA A100 (80GB) GPUs.
- **70 Billion Parameter Model (LLaMA-3-70B):**
  - Static States: `70 * 10^9 params * 16 bytes ~= 1,120 GB (1.12 TB) VRAM`.
  - Plus Activations: ~250 GB.
  - **Minimum Hardware:** An 8-GPU node of A100/H100 (80GB) provides `8 * 80GB = 640GB`—**insufficient for full fine-tuning!** Full fine-tuning of a 70B model requires **two 8-GPU nodes (16x A100 80GB GPUs)** linked via InfiniBand using DeepSpeed ZeRO-3 or Megatron-LM tensor parallelism.

---

### 3. Catastrophic Forgetting

**Catastrophic Forgetting** is the phenomenon where fine-tuning a model on a narrow domain dataset causes it to **unlearn foundational general reasoning, grammar, or coding capabilities** acquired during pretraining.

```
THE FORGETTING DYNAMICS:
[Pretrained Weights: High General Reasoning, Broad Math, Multi-Lingual Knowledge]
                       │
                       ▼ Fine-tuned on 10,000 Medical Insurance Claims
[Adapted Weights: High Insurance Claim Accuracy, but 40% Drop in Math & Coding]
```

#### Engineering Mitigations:
1. **Replay Buffers / Data Mixing:** Mix in 10%–20% of general instruction data (e.g. ShareGPT, OpenHermes) into the domain dataset.
2. **Parameter-Efficient Fine-Tuning (PEFT / LoRA):** Freeze the base model weights completely, training only small low-rank adapter matrices. Because base weights are frozen, catastrophic forgetting of foundational features is substantially reduced.

---

## D. Mental Model & Architecture

### The Corporate Enterprise Analogy: Educating vs. Briefing an Employee
- **Fine-Tuning is Med School / Law School:**
  - You take a bright candidate and send them to school for 3 years. They learn medical vocabulary, clinical reasoning, professional jargon, and diagnosis formatting.
  - However, Med School does **not** teach them what medications Patient John Doe took yesterday afternoon. If they try to guess John Doe's prescription from memory, they will hallucinate.
- **RAG is Handing the Doctor the Patient's Chart:**
  - When the doctor enters the room, the nurse hands them the updated, real-time medical chart (retrieved context).
  - The doctor uses their fine-tuned clinical reasoning to interpret the chart and deliver a diagnosis.

```
┌────────────────────────────────────────────────────────────────────────┐
│                        RAG VS. FINE-TUNING MATRIX                      │
├───────────────────────────────────┬────────────────────────────────────┤
│ CRITERIA                          │ PREFERRED ARCHITECTURE             │
├───────────────────────────────────┼────────────────────────────────────┤
│ Dynamic, frequently changing data │ RAG (Instant DB update)            │
│ Strict access control / Multi-RBAC│ RAG (Filter before retrieval)      │
│ Auditable citations / Page numbers│ RAG (Verifiable provenance)        │
│ Complex proprietary JSON output   │ Fine-Tuning (Enforce exact schema) │
│ Specialized domain jargon/tone    │ Fine-Tuning (Style & alignment)    │
│ Low-latency classification edge   │ Fine-Tuning (Small distilled model)│
└───────────────────────────────────┴────────────────────────────────────┘
```

---

## E. Concrete Enterprise Scenario: Banking Customer Service Agent

### The Scenario
A retail bank wants to build an automated assistant for customer balance inquiries and dispute filing.

### The Naive Mistake: Fine-Tuning on Customer Account Data
The bank fine-tunes LLaMA-3-8B on 500,000 customer transcripts, including real account balances and dispute notes.
- **Catastrophe 1 (Data Privacy Breach):** A customer asks: *"Tell me about unusual transactions on checking accounts."* The model's parametric weights recall a training transcript and leak John Smith's real balance and transaction history.
- **Catastrophe 2 (Stale Knowledge):** Mary had $5,000 in her account when the model was trained last month. She spent $4,800 yesterday. The fine-tuned model tells Mary her balance is $5,000.
- **Catastrophe 3 (Hallucinated Fees):** The bank changes its overdraft fee from $35 to $25. The fine-tuned weights continuously quote $35.

### The Senior Architectural Solution: Hybrid Architecture
1. **Fine-Tuning Role:** Fine-tune a lightweight model on 2,000 synthetic dialogue pairs to strictly master the bank's **Tone, Empathy, and Tool-Calling JSON Schema**:
   `emit_tool_call({"action": "fetch_balance", "account_id": "..."})`
2. **RAG / API Role:** At query time, the tool fetches the live, auditable balance from the core banking SQL database and injects it into the prompt.
3. **Result:** Perfect stylistic adherence, zero parametric privacy leaks, real-time dynamic accuracy, and zero stale balance hallucinations.

---

## F. Trade-offs and Architectural Alternatives

| Dimension | Prompt Engineering | RAG (Retrieval-Augmented) | Parameter-Efficient (LoRA) | Full Model Fine-Tuning |
|---|---|---|---|---|
| **GPU / Training Cost** | Zero (\`0) | Low (\`100s for vector DB) | Low (\`10–\`50 on 1 GPU) | Extreme ($10,000s in GPU clusters) |
| **Data Freshness** | Bounded by prompt context | **Real-Time (`O(1)` DB update)** | Static (Requires re-training) | Static (Requires long re-training) |
| **Factual Veracity** | Moderate | **Highest (Verifiable citations)** | Low (Parametric hallucinations) | Low (Parametric hallucinations) |
| **Output Format / Style** | Moderate (Prompt drift) | Moderate | **High (Deterministic JSON/style)**| **Highest** |
| **Access Control (RBAC)** | Application logic | **Strict (Pre-retrieval filters)** | Impossible | Impossible |

---

## G. Senior-Engineer Perspective: Architecture & Training Safeguards

### 1. The Dataset Quality Invariant: Quality >> Quantity
In modern instruction tuning, **LIMA (Less Is More for Alignment, Zhou et al., 2023)** proved that:
- 1,000 meticulously curated, diverse, human-audited instruction pairs consistently outperform 50,000 noisy, synthetically scraped web pairs.
- **Engineering Action:** Invest engineering budget in **data cleaning and deduplication** (Near-dedup via MinHash, schema validation, toxicity filtering) rather than blindly scraping massive raw text.

### 2. Prompt Loss Masking Implementation
When training an instruction model, **never compute cross-entropy loss on the user prompt tokens**:
- If you compute loss on the user's prompt, the model expends capacity learning to predict the user's question grammar rather than learning to generate the solution.
- In PyTorch / Hugging Face, set `labels = -100` for all token positions corresponding to the system prompt and user input. The PyTorch CrossEntropyLoss function ignores index `-100`, backpropagating gradients strictly through the response tokens.

---

## H. Common Interview Follow-ups

### Follow-up 1: "Calculate the exact GPU memory required to fine-tune a 13B parameter model using full 16-bit AdamW. Can it fit on an 80GB A100?"
- **Interviewer's Goal:** Testing memory calculation rigor under pressure.
- **Candidate Delivery:**
  > "Let's calculate the static states for 13B parameters:
  > - Model weights (16-bit): `13 * 2 = 26 GB`
  > - Gradients (16-bit): `13 * 2 = 26 GB`
  > - AdamW optimizer states (FP32 master weights, momentum, variance = 12 bytes/param): `13 * 12 = 156 GB`
  > Total static state memory = `26 + 26 + 156 = 208 GB`.
  > Adding activation memory (~30 GB), total VRAM required is **~238 GB**.
  > Therefore, **it cannot fit on a single 80GB A100**. It requires at least **four 80GB A100 GPUs** using DeepSpeed ZeRO-3 or FSDP to shard optimizer states across devices."

### Follow-up 2: "What is the difference between SFT and RLHF, and why can't SFT alone produce a fully aligned assistant?"
- **Interviewer's Goal:** Probing boundaries of supervised learning vs reinforcement learning.
- **Candidate Delivery:**
  > "SFT uses teacher-forcing on positive examples: the model learns to mimic the provided text.
  > SFT has two core limitations:
  > 1. **Distribution Drift at Inference:** During generation, the model's own sampled tokens deviate from the training distribution; SFT provides no mechanism to recover from errors.
  > 2. **Lack of Negative Guidance:** SFT teaches the model what to say, but cannot easily teach it what *not* to say across diverse edge cases.
  > RLHF / DPO introduces comparative preferences (Chosen vs Rejected responses), training the policy to actively steer away from dangerous or unhelpful paths."

### Follow-up 3: "How do you detect whether an instruction-tuned model has suffered from Catastrophic Forgetting?"
- **Interviewer's Goal:** Testing CI/CD model evaluation and benchmarking.
- **Candidate Delivery:**
  > "We run an automated evaluation battery before and after fine-tuning across two orthogonal benchmark suites:
  > 1. **Domain Benchmarks:** Measuring performance on the target enterprise task (e.g. contract extraction accuracy).
  > 2. **Standard Foundation Benchmarks (Anchor Benchmarks):** We test on **MMLU** (general knowledge reasoning), **GSM8K** (math reasoning), and **HumanEval** (coding logic).
  > If domain accuracy improves by 20%, but MMLU drops by more than 3–5%, the model is suffering from catastrophic forgetting, signaling that we must increase data replay or switch to LoRA."

### Follow-up 4: "Why is fine-tuning generally ineffective at eliminating hallucinations when answering questions about internal enterprise facts?"
- **Interviewer's Goal:** Checking if the candidate understands the limits of parametric memory.
- **Candidate Delivery:**
  > "Parametric memory is fundamentally **statistical and lossy**. Neural networks compress knowledge into continuous weights through matrix multiplications; they do not store relational database records.
  > When fine-tuning on enterprise facts, the model memorizes statistical associations between entities. When queried on edge cases or slight phrasing variations, autoregressive decoding can still sample alternative high-probability tokens, producing plausible hallucinations. RAG provides deterministic grounded context, shifting the model's role from memory recall to reading comprehension."

### Follow-up 5: "What is Direct Preference Optimization (DPO) and why is it replacing PPO in modern enterprise alignment pipelines?"
- **Interviewer's Goal:** Testing knowledge of modern post-training techniques.
- **Candidate Delivery:**
  > "Traditional RLHF with PPO is notoriously complex: it requires maintaining **four separate models in GPU memory** concurrently (Actor model, Critic/Value model, Reference model, and Reward model), along with unstable reinforcement learning policy gradient tuning.
  > DPO mathematically derives an exact closed-form equivalence between the reward function and the optimal policy. It optimizes the LLM directly on `(Prompt, Chosen, Rejected)` pairs using binary cross-entropy loss, completely eliminating the need for a separate reward model or PPO training loop. It is stable, uses 50% less VRAM, and matches or exceeds PPO performance."

---

## I. Common Mistakes and Misconceptions

### 1. Fine-Tuning to Inject Knowledge
- ❌ **Inaccurate Candidate Statement:** *"Our policy documents change every quarter, so we fine-tune our LLM every three months to keep its knowledge up to date."*
- ⚠️ **Why It Is Inaccurate:** Fine-tuning on changing documents is expensive, slow, cannot guarantee 100% factual recall, lacks access control, and cannot provide verified page citations.
- ✅ **Technically Rigorous Delivery:** *"We use RAG for dynamic, changing knowledge. Fine-tuning is reserved for invariant domain behaviors, specialized schemas, or classification tasks."*

### 2. The Free VRAM Assumption in Full Fine-Tuning
- ❌ **Inaccurate Candidate Statement:** *"A 7B model in 16-bit is 14GB, so it will easily fit on a 24GB RTX 4090 for fine-tuning."*
- ⚠️ **Why It Is Inaccurate:** 14GB is the memory for **inference only**. Full fine-tuning requires 16 bytes per parameter for weights, gradients, and AdamW optimizer states (112 GB static VRAM minimum).
- ✅ **Technically Rigorous Delivery:** *"Inference requires 2 bytes/param (14GB); full AdamW training requires 16 bytes/param (112GB+), requiring parameter-efficient methods like LoRA to run on consumer or single enterprise GPUs."*

### 3. Computing Loss on User Prompts
- ❌ **Inaccurate Candidate Statement:** *"We format our instruction dataset as one continuous text string and compute standard cross-entropy loss across all tokens."*
- ⚠️ **Why It Is Inaccurate:** Computing loss on prompt tokens wastes model capacity teaching it to autocomplete user questions rather than learning instruction compliance.
- ✅ **Technically Rigorous Delivery:** *"We apply prompt loss masking (setting label to -100 for all input prompt tokens), ensuring gradients backpropagate exclusively through target response tokens."*

---

## J. Practical Exercise: Instruction Dataset Formatting & Masked Loss Preprocessor

### Scenario
Build a production-grade data preprocessor in Python for instruction tuning:
1. Formats raw records into a standardized prompt-response template.
2. Identifies the boundary between the Prompt and the Target Response.
3. Produces the `input_ids` and the `labels` array, setting `labels = -100` for all prompt tokens so loss is computed strictly on response tokens.

---

### Benchmark Solution

```python
from typing import List, Dict

class InstructionDataProcessor:
    IGNORE_INDEX = -100  # PyTorch CrossEntropyLoss ignore constant

    def __init__(self, tokenizer_vocab: Dict[str, int]):
        self.vocab = tokenizer_vocab
        self.inv_vocab = {v: k for k, v in tokenizer_vocab.items()}

    def tokenize(self, text: str) -> List[int]:
        # Simple whitespace tokenizer for simulation
        return [self.vocab.get(w, 0) for w in text.split()]

    def format_and_mask_record(self, instruction: str, user_input: str, response: str) -> Dict[str, List[int]]:
        """
        Formats record into an Alpaca-style prompt and masks prompt tokens with -100 in labels.
        """
        # 1. Construct Structured Prompt
        prompt_text = (
            f"### Instruction:\n{instruction}\n\n"
            f"### Input:\n{user_input}\n\n"
            f"### Response:\n"
        )
        full_text = prompt_text + response + " <EOS>"

        prompt_tokens = self.tokenize(prompt_text)
        full_tokens = self.tokenize(full_text)

        # 2. Construct Labels: Mask prompt tokens with -100
        labels = list(full_tokens)
        prompt_len = len(prompt_tokens)

        for i in range(prompt_len):
            labels[i] = self.IGNORE_INDEX

        return {
            "input_ids": full_tokens,
            "labels": labels,
            "prompt_token_count": prompt_len,
            "target_token_count": len(full_tokens) - prompt_len
        }

# Verification Run
if __name__ == "__main__":
    # Toy vocabulary
    toy_vocab = {
        "<UNK>": 0, "###": 1, "Instruction:": 2, "Extract": 3, "claim": 4, "number.": 5,
        "Input:": 6, "Customer": 7, "filed": 8, "POL-101.": 9, "Response:": 10,
        "Claim:": 11, "POL-101": 12, "<EOS>": 13
    }

    processor = InstructionDataProcessor(toy_vocab)

    record = {
        "instruction": "Extract claim number.",
        "input": "Customer filed POL-101.",
        "response": "Claim: POL-101"
    }

    processed = processor.format_and_mask_record(
        record["instruction"], record["input"], record["response"]
    )

    print("--- PROCESSED INSTRUCTION RECORD ---")
    print("Input IDs: ", processed["input_ids"])
    print("Labels:    ", processed["labels"])
    print(f"Prompt Tokens (Masked): {processed['prompt_token_count']}")
    print(f"Target Tokens (Loss Active): {processed['target_token_count']}")

    # Verify that all prompt tokens are masked to -100
    for idx in range(processed["prompt_token_count"]):
        assert processed["labels"][idx] == -100, "Prompt token must be masked!"
    # Verify that response tokens are NOT masked
    for idx in range(processed["prompt_token_count"], len(processed["labels"])):
        assert processed["labels"][idx] != -100, "Response token must NOT be masked!"
    print("\n[SUCCESS] Prompt loss masking verified: loss computes strictly on target response.")
```

---

## K. Revision Notes (Rapid-Recall Deck)

### Key Takeaways
1. **Pretraining vs. Instruction Tuning:** Pretraining learns grammar and facts via raw text completion; Instruction Tuning teaches task-following via formatted dialogue pairs.
2. **The 16-Byte Rule of AdamW:** Full fine-tuning requires 16 bytes per parameter (2 bytes weight, 2 bytes gradient, 12 bytes optimizer states) + activations.
3. **Form vs. Facts Invariant:** Fine-tune for style, tone, format, and task alignment; use RAG for dynamic, verifiable, access-controlled facts.
4. **Prompt Loss Masking:** Always set `labels = -100` on prompt tokens to focus model learning entirely on generating the output response.

### Important Distinctions
- **SFT vs. Preference Alignment (DPO/RLHF):** SFT learns by imitating positive demonstrations; DPO steers the model by comparing chosen vs. rejected responses.
- **Continual Pretraining vs. SFT:** Continual Pretraining is unsupervised on raw text; SFT is supervised on prompt-response pairs.

### Compact Mental Model
> *"Pretraining is teaching a student to read every book in the library; Instruction Tuning is training them to answer exam questions; RAG is letting them take the exam open-book with the latest reference manual."*

### 5 Rapid-Recall Questions

1. **Q: Why does 16-bit AdamW fine-tuning require 16 bytes per parameter instead of 2 bytes?**  
   *A:* 2 bytes for weights, 2 bytes for gradients, and 12 bytes for Adam optimizer states (4 bytes FP32 master weight, 4 bytes momentum, 4 bytes variance).

2. **Q: How much static VRAM is required to full fine-tune a 70B parameter model in FP16?**  
   *A:* `70 * 10^9 * 16 bytes ≈ 1,120 GB (1.12 TB) VRAM`, requiring a cluster of multi-node A100 GPUs.

3. **Q: What is Catastrophic Forgetting?**  
   *A:* The tendency of a neural network to unlearn foundational general reasoning and language capabilities when fine-tuned aggressively on a narrow domain dataset.

4. **Q: What is the primary difference between DPO and RLHF (PPO)?**  
   *A:* DPO mathematically bypasses the separate reward model and reinforcement learning loop, optimizing policy directly on preferred/rejected pairs with cross-entropy loss.

5. **Q: Why should an enterprise NOT fine-tune an LLM to inject daily changing product prices?**  
   *A:* Fine-tuning is static, expensive, prone to parametric hallucinations, lacks access control, and cannot provide auditable source citations.

### Spaced-Revision Checklist
- [ ] **24 Hours After Study:** Derive the 16-bytes-per-parameter AdamW memory equation on paper.
- [ ] **3 Days After Study:** Deliver Section B (Short Spoken Answer) aloud in under 90 seconds.
- [ ] **7 Days After Study:** Review Section D (RAG vs. Fine-Tuning Matrix).
- [ ] **30 Days After Study:** Run the InstructionDataProcessor exercise in Section J.
