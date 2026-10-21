# Module 07: Transformer & BERT Foundations (MLM & NSP)

- **Track:** Round 2 (Embeddings & LLMs)
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 3.0 hours
- **Prerequisites:** Module 04 (Vector Geometry), basic matrix multiplication, Softmax function
- **Authoritative Resources:**
  - *Vaswani et al. (2017)* - [Attention Is All You Need](https://arxiv.org/abs/1706.03762) - Section 3: Model Architecture (Verified: 2026-10-10)
  - *Devlin et al. (2018)* - [BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding](https://arxiv.org/abs/1810.04805) - Sections 3.1 & 3.2 (Verified: 2026-10-10)
  - *Liu et al. (2019)* - [RoBERTa: A Robustly Optimized BERT Pretraining Approach](https://arxiv.org/abs/1907.11692) - Section 4: Training with/without NSP (Verified: 2026-10-10)

---

## A. Interview Question

> **"Deconstruct the Transformer Self-Attention mechanism from first principles. Why is BERT an Encoder-only architecture, what were its two original pretraining objectives (MLM and NSP), why did subsequent research (RoBERTa) discard Next Sentence Prediction, and why are bidirectional encoders architecturally superior for classification and retrieval while autoregressive decoders dominate text generation?"**

- **Difficulty Tier:** Senior / Lead
- **Competency Evaluated:** Attention Matrix Mechanics, Transformer Topologies, Pretraining Objective Formulations, Bidirectional vs Causal Masking.

---

## B. Short Interview-Ready Answer (4-Step Senior Delivery)

### 1. Executive Definition & Invariant
> "The Transformer's core computation is **Scaled Dot-Product Self-Attention**: tokens project into Query, Key, and Value spaces, computing pairwise compatibility matrices scaled by `1/sqrt(d_k)` to preserve gradient variance. **BERT is an Encoder-only architecture** with unconstrained **bidirectional self-attention**—every token attends to all previous and subsequent tokens in the sequence simultaneously, creating rich semantic representations without causal blind spots."

### 2. Architectural & Hardware Mechanism
> "BERT pretraining optimized two self-supervised objectives:
> 1. **Masked Language Modeling (MLM):** 15% of tokens are sampled under an **80/10/10 schedule** (80% replaced with `[MASK]`, 10% random token, 10% identity), forcing the hidden states to reconstruct missing tokens using surrounding context while eliminating pretrain-finetune distribution mismatch.
> 2. **Next Sentence Prediction (NSP):** Classifying whether sentence `B` follows `A`. Subsequent research (**RoBERTa**) proved NSP introduces topic-level noise and degrades performance; removing NSP and training purely on longer contiguous sequences yielded superior downstream embeddings.
>
> In contrast to BERT's full `N x N` attention matrix, **autoregressive decoders (GPT, Llama)** enforce an upper-triangular **causal attention mask** (`-inf`), forbidding tokens from attending to future positions. This causal invariant is mathematically necessary for sequential token-by-token generation."

### 3. Production Latency & Cost Trade-Offs
> "For search reranking and document classification, **bidirectional encoders process the entire sequence in a single parallel matrix multiplication** (`O(N^2)` prefill compute), avoiding the sequential decode loop. However, they cannot generate text autoregressively without quadratic cost per token. Conversely, causal decoders maintain a KV-cache for generation, requiring `O(1)` compute per step but doubling memory footprint."

### 4. Staff Bottom Line & Failure Mitigation
> "Default to bidirectional encoders (or bi-encoder embeddings + cross-encoder rerankers) for classification, search, and retrieval pipelines where all text is available upfront. Restrict causal decoders to open-ended generation, reasoning, and conversational synthesis."

---

## C. First-Principles Explanation

### 1. The Core Limitation of Pre-Transformer Architectures
Before Transformers (2017), sequence modeling relied on **Recurrent Neural Networks (RNNs)** and **LSTMs**:
- RNNs process tokens sequentially: `h_t = f(h_t-1, x_t)`.
- **Two Fatal Bottlenecks:**
  1. **Non-Parallelizable:** Processing token `t` requires waiting for token `t-1`. GPU hardware could not be saturated during training.
  2. **Catastrophic Forgetting / Vanishing Gradient:** In a 500-word paragraph, the information from word 1 is compressed through 499 sequential hidden states, resulting in severe information loss over long distances.

The **Transformer** (Vaswani et al., 2017) eliminated recurrence entirely, computing direct token-to-token interactions across the entire sequence in parallel using **Self-Attention**.

---

### 2. Scaled Dot-Product Self-Attention: The `Q, K, V` Mechanics

Every input token vector `x_i in R^{d_model}` is multiplied by three learned projection weight matrices:
- **Query Matrix (`W_Q`):** `Q = X W_Q` ("What information am I searching for?")
- **Key Matrix (`W_K`):** `K = X W_K` ("What information do I contain?")
- **Value Matrix (`W_V`):** `V = X W_V` ("What content do I deliver if matched?")

```text
THE ATTENTION FORMULA:
Attention(Q, K, V) = Softmax( (Q * K^T) / sqrt(d_k) ) * V
```

#### Step-by-Step Mechanical Walkthrough:
1. **Raw Alignment Scores (`Q * K^T`):** Computes the pairwise dot product between every query and every key. For a sequence of length `N`, this produces an `N * N` matrix where cell `(i, j)` represents the raw compatibility between token `i` and token `j`.
2. **The Scaling Factor (`sqrt(d_k)`):** Why divide by `sqrt(d_k)`?
   - As dimension `d_k` grows large (e.g. 64 or 128), the variance of the dot product grows linearly with `d_k`.
   - Large dot products push the Softmax function into regions with **infinitesimally small gradients** (vanishing gradients), halting neural network learning.
   - Dividing by `sqrt(d_k)` scales variance back to 1.0, preserving healthy gradients.
3. **Softmax Normalization:** Converts each row of raw alignment scores into a probability distribution summing to 1.0: `Softmax(z_i) = (exp(z_i) / sum_j exp(z_j))`.
4. **Value Aggregation (`* V`):** Multiplies the `N * N` attention probability weights by the Value matrix `V`, producing a context-enriched output matrix of dimension `N * d_v`.

---

### 3. Architecture & Attention Masking Visualizations

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph Bidirectional ["🧠 BERT: Full Bidirectional Attention Matrix"]
        direction TB
        B_Input["🔤 Input Tokens: #91;T1, T2, T3, T4#93;"]
        B_Mat["⚙️ Full Pairwise Attention N x N<br/>T1 attends to: T1, T2, T3, T4<br/>T2 attends to: T1, T2, T3, T4<br/>T3 attends to: T1, T2, T3, T4<br/>T4 attends to: T1, T2, T3, T4"]
        B_Out["📄 Context-Enriched Vectors<br/>(Every position observes entire sequence)"]
        B_Input --> B_Mat --> B_Out
    end

    subgraph Causal ["🧠 GPT / Llama: Causal Masked Attention Matrix"]
        direction TB
        C_Input["🔤 Input Tokens: #91;T1, T2, T3, T4#93;"]
        C_Mat["⚙️ Lower-Triangular Mask (Upper Tri = -inf)<br/>T1 attends to: T1 only<br/>T2 attends to: T1, T2<br/>T3 attends to: T1, T2, T3<br/>T4 attends to: T1, T2, T3, T4"]
        C_Out["🔤 Autoregressive Representations<br/>(Guarantees zero future-token leakage)"]
        C_Input --> C_Mat --> C_Out
    end

    subgraph Cross ["🧠 T5 / BART: Encoder-Decoder Cross Attention"]
        direction TB
        E_Tokens["🧠 Encoder Outputs (K, V)"]
        D_Tokens["🧠 Decoder Queries (Q)"]
        Cross_Mat["🧠 Decoder Queries cross-attend to ALL Encoder Keys/Values"]
        Cross_Out["⚙️ Generated Output Sequence"]
        E_Tokens & D_Tokens --> Cross_Mat --> Cross_Out
    end

    style Bidirectional fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style Causal fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style Cross fill:#fff3e0,stroke:#e65100,color:#bf360c
```

---

### 4. The 3 Transformer Architectures Compared

| Architectural Dimension | Encoder-Only (BERT, RoBERTa, DeBERTa) | Decoder-Only (GPT-4, Llama 3, Mistral) | Encoder-Decoder (T5, BART) |
| :--- | :--- | :--- | :--- |
| **Attention Visibility** | Full Bidirectional (All-to-All) | Causal Lower-Triangular (Past tokens only) | Bidirectional Encoder + Causal Decoder |
| **Masking Implementation** | Padding mask only (`pad_token = 0`) | Causal mask + Padding mask (`triu = -inf`) | Encoder: Pad mask; Decoder: Causal + Cross |
| **Pretraining Objective** | Masked Language Modeling (MLM 15%) | Causal Next-Token Prediction (NTP) | Span Corruption / Denoising Autoencoder |
| **Generation Capability** | None (Non-autoregressive) | Native Autoregressive Generation | Autoregressive generation conditioned on source |
| **Hardware Memory Profile** | Minimal: No KV-cache required | High: KV-cache scales `2 * B * L * n_kv * d_k` | Dual: Encoder hidden states + Decoder KV-cache |
| **Inference Latency** | Ultra-Fast: Single parallel forward pass | Sequential: TTFT fast, TPOT bound by bandwidth | Fast encoder pass, sequential decode steps |
| **Primary Production Workload** | Semantic Search, Cross-Encoder Reranking, NER | Code Generation, Multi-Turn Chat, Agents | Summarization, Translation, Structured Extraction |
| **Critical Failure Mode** | Representation collapse on long documents | Hallucination, Attention dilution at long context | Pipeline complexity, serving latency overhead |

#### Why Bidirectional Attention Cannot Generate Text Autoregressively:
In text generation, the model must predict token `t+1` given tokens `1 ... t`. If bidirectional attention were used during generation, the model would attend to future tokens that have not yet been produced, creating a circular training dependency. Decoders apply an upper-triangular **Causal Attention Mask** filled with `-inf` to forbid tokens from looking ahead.

---

### 4. BERT Pretraining: MLM and NSP

BERT (Devlin et al., 2018) is a bidirectional encoder trained on raw, unlabeled text using two self-supervised objectives:

#### Objective 1: Masked Language Modeling (MLM)
- **The Cloze Task:** Randomly select **15% of all input tokens**.
- For the selected 15%:
  - **80% of the time:** Replace with the special token `[MASK]`: *"The bank of the [MASK] was muddy."*
  - **10% of the time:** Replace with a random vocabulary token: *"The bank of the [car] was muddy."*
  - **10% of the time:** Keep the original token unchanged: *"The bank of the [river] was muddy."*
- **Why the 80/10/10 Rule?**
  - If BERT saw `[MASK]` 100% of the time, the model would never learn to produce high-quality representations for real, unmasked tokens during downstream fine-tuning (where `[MASK]` tokens never appear).
  - The 10% random replacement forces the model to maintain a contextual representation of every token because any token might be an error.
  - The 10% identity keeps the representation biased toward the actual observed word.

#### Objective 2: Next Sentence Prediction (NSP)
- **The Binary Task:** Given two sentence segments `A` and `B`, separated by a `[SEP]` token:
  `[CLS] Sentence A [SEP] Sentence B [SEP]`
  - 50% of the time, `B` is the actual sentence that followed `A` in the training corpus (`IsNext = 1`).
  - 50% of the time, `B` is a random sentence chosen from another document (`NotNext = 0`).
- The `[CLS]` token's final hidden state is passed through a linear classifier to predict `IsNext`.

---

### 5. Why RoBERTa Discarded NSP
In 2019, Facebook AI Research published **RoBERTa** (Robustly Optimized BERT Approach), proving that **NSP actively harmed downstream performance**:
1. When `B` is a random sentence from another document, the model easily learns to detect topic differences rather than sentence-level coherence.
2. Training with continuous contiguous text blocks across document boundaries (without the artificial sentence pair split) allows the attention mechanism to capture longer-range dependencies.
3. Modern encoder models (RoBERTa, DeBERTa, BGE) completely drop NSP, pretraining exclusively with improved variants of MLM.

---

## D. Mental Model & Architecture

### The Systems Analogy: Routing Switchboard vs. Token Autocomplete
- **BERT (Bidirectional Encoder) is an Enterprise Query Switchboard:** It reads an entire message all at once, analyzes the relationships between all participants, resolves homonyms ("apple" the company vs "apple" the fruit) by inspecting words before and after it, and outputs a complete, consolidated routing digest (embedding vector).
- **GPT (Autoregressive Decoder) is a High-Performance Command-Line Pipe:** It reads input left-to-right through a unidirectional pipe, predicting the next character or token in an iterative loop. It cannot look downstream into the pipe because downstream output hasn't been emitted yet.

```
BERT BIDIRECTIONAL ATTENTION MATRIX:       GPT CAUSAL (MASKED) ATTENTION MATRIX:
      T1   T2   T3   T4                         T1   T2   T3   T4
T1  [ 1    1    1    1 ]                  T1  [ 1    0    0    0 ]
T2  [ 1    1    1    1 ]                  T2  [ 1    1    0    0 ]
T3  [ 1    1    1    1 ]                  T3  [ 1    1    1    0 ]
T4  [ 1    1    1    1 ]                  T4  [ 1    1    1    1 ]
(Every token attends to all tokens)        (Tokens attend only to past tokens)
```

---

## E. Concrete Enterprise Scenario: Legal Contract Entity Disambiguation

### The Scenario
An automated contract review system needs to classify corporate clauses:
- **Sentence 1:** *"The borrower agreed to **secure** a credit line with real estate collateral."* (Verb: to obtain/guarantee).
- **Sentence 2:** *"The servers were housed in a **secure** data facility under 24/7 guard."* (Adjective: safe/protected).

### How BERT Resolves the Ambiguity (Bidirectional Encoding)
1. **Input:** In Sentence 1, the token `secure` has left-context `["The", "borrower", "agreed", "to"]` and right-context `["a", "credit", "line", "with", "collateral"]`.
2. **Self-Attention Execution:**
   - The Query vector for `secure` attends strongly to the Key vectors of `borrower`, `credit line`, and `collateral`.
   - The Value vectors of financial obligations blend into the hidden representation of `secure`.
3. **In Sentence 2:**
   - The Query vector for `secure` attends strongly to `data facility` and `guard`.
   - The resulting vector points in the direction of physical security.
4. **Outcome:** A linear classifier on top of BERT effortlessly assigns Sentence 1 to `Financial_Covenant` and Sentence 2 to `Facility_Specification`.
5. **Why a Unidirectional Model Struggles:** If processing left-to-right up to *"The borrower agreed to secure"*, the model has not yet seen *"credit line with collateral"*, creating ambiguity at the moment `secure` is processed.

---

## F. Trade-offs and Architectural Alternatives

| Architecture Paradigm | Representative Models | Attention Routing | Primary Downstream Tasks | Computational Scaling | Pretraining Objective |
|---|---|---|---|---|---|
| **Encoder-Only** | BERT, RoBERTa, DeBERTa, BGE | Fully Bidirectional (Unmasked) | Semantic embeddings, classification, NER, reranking | `O(N^2)` sequence length | Masked Language Modeling (MLM) |
| **Decoder-Only** | GPT-4o, Claude 3.5, LLaMA 3, Mistral | Causal (Lower-triangular masked) | Dialogue, code generation, creative writing, reasoning | `O(N^2)` training; `O(1)` inference with KV cache | Causal Next-Token Cross-Entropy Loss |
| **Encoder-Decoder** | T5, BART, UL2 | Bidirectional Encoder + Causal Decoder | Translation, document summarization, text-to-SQL | Higher parameter count; 2 distinct modules | Span corruption / Denoising objective |

---

## G. Senior-Engineer Perspective: Architecture, Embeddings & Rerankers

### 1. Why We Don't Use Raw BERT WordPiece Outputs Directly
A common junior mistake is taking BERT's last hidden layer and averaging token vectors to create sentence embeddings.
- In original BERT, raw token embeddings suffer from **Anisotropy**: embeddings occupy a narrow cone in vector space rather than spreading uniformly across the hypersphere.
- Two random, unrelated sentences will exhibit an artificially high cosine similarity of `0.60–0.80`.
- **Engineering Solution:** Use models fine-tuned with contrastive Siamese networks (like **Sentence-BERT / BGE**) that apply mean pooling over an explicitly regularized, isotropic metric space.

### 2. The `[CLS]` Token vs. Mean Pooling
- **`[CLS]` Token Embedding:** Originally designed as an aggregate sequence representation for classification heads. Without metric learning fine-tuning, `[CLS]` poorly represents the average semantic content of long passages.
- **Mean Pooling:** Averages the final hidden state vectors of all non-padding tokens across the sequence:
  `v_doc = (1 / L) * sum(h_i)` for `i = 1 ... L`.
- Mean pooling consistently outperforms `[CLS]` pooling for document retrieval tasks across standard benchmarks (MTEB).

---

## H. Common Interview Follow-ups

### Follow-up 1: "Why does Self-Attention have `O(N^2)` computational complexity with respect to sequence length `N`, and what modern architectures address this?"
- **Interviewer's Goal:** Testing computational profiling and modern efficiency optimizations.
- **Candidate Delivery:**
  > "Computing `Q * K^T` requires calculating the dot product between every token and every other token, producing an `N * N` attention matrix. Multiplied across `d` dimensions and `H` heads, the computational complexity is `O(N^2 * d)` and memory complexity is `O(N^2)` to store attention weights.
  > Modern architectures resolve this via:
  > 1. **FlashAttention (Dao et al.):** Fuses the softmax operation and tiles matrix multiplications in fast SRAM, reducing memory I/O from `O(N^2)` to `O(N)` without changing the exact mathematical result.
  > 2. **Linear Attention / State Space Models (Mamba):** Replaces `O(N^2)` all-to-all attention with selective recurrent state-space updates operating in `O(N)` linear time."

### Follow-up 2: "What is the purpose of Multi-Head Attention instead of a single massive attention matrix?"
- **Interviewer's Goal:** Probing internal representation theory of Transformers.
- **Candidate Delivery:**
  > "Single-head attention forces the model to average all semantic relationships into a single attention distribution.
  > Multi-Head Attention splits the `d_model` dimension into `h` subspaces (e.g. 12 heads of 64 dimensions each for 768 total dim).
  > This allows the model to **attend to multiple distinct relationships simultaneously**: Head 1 tracks grammatical syntax (subject-verb agreement), Head 2 tracks pronoun coreferences ('it' `->` 'company'), and Head 3 tracks negations ('not' `->` 'eligible')."

### Follow-up 3: "Why did the original BERT paper use the 80/10/10 schedule rather than replacing 100% of masked tokens with `[MASK]`?"
- **Interviewer's Goal:** Testing first-principles understanding of pretrain-finetune distribution mismatch.
- **Candidate Delivery:**
  > "If tokens were replaced by `[MASK]` 100% of the time:
  > 1. The special token `[MASK]` appears nowhere in real-world downstream tasks (classification, search, sentiment analysis). This creates a distribution mismatch between pretraining and inference.
  > 2. By replacing 10% with a random word, the network is forced to maintain contextual representation for every observed token, as any token might be a corrupted word.
  > 3. By keeping 10% unchanged, the network preserves a bias toward representing the true observed surface token."

### Follow-up 4: "Explain the difference between Absolute Positional Embeddings (BERT) and Rotary Position Embeddings (RoPE) used in modern LLMs."
- **Interviewer's Goal:** Testing knowledge of sequence representation evolution.
- **Candidate Delivery:**
  > "Transformers contain no intrinsic notion of token order because self-attention is permutation-invariant.
  > - **BERT (Absolute):** Learns a fixed position vector for positions `0 ... 511` and adds it to the token embedding (`x_i + p_i`). It cannot generalize to sequences longer than 512 tokens.
  > - **RoPE (Rotary):** Multiplies Query and Key vectors by a rotation matrix based on their absolute position. The dot product `q_m^T k_n` naturally encodes the **relative distance `(m - n)`** between tokens. RoPE enables context window extension and superior relative position modeling."

### Follow-up 5: "Why can't we use BERT directly to generate a multi-paragraph technical summary of a retrieved document?"
- **Interviewer's Goal:** Testing understanding of autoregressive generation constraints.
- **Candidate Delivery:**
  > "BERT is an encoder trained via bidirectional masked language modeling, not sequential next-token prediction.
  > Generating text with BERT requires either iteratively masking and unmasking individual tokens (extremely slow and non-convergent) or suffering from exposure bias. Decoder models (like GPT) are specifically trained via causal cross-entropy loss to emit tokens left-to-right, conditioning each step on previous tokens and leveraging KV-caching for efficient `O(1)` per-token generation."

---

## I. Common Mistakes and Misconceptions

### 1. Thinking BERT Generates Text
- ❌ **Inaccurate Candidate Statement:** *"We used BERT to generate the final response for our chatbot."*
- ⚠️ **Why It Is Inaccurate:** BERT does not generate text autoregressively. It outputs dense contextual representations of existing tokens for classification, extraction, or embedding.
- ✅ **Technically Rigorous Delivery:** *"BERT is an encoder used for representation, classification, and reranking. Generative synthesis is handled by autoregressive decoder models like LLaMA or GPT."*

### 2. Confusing Self-Attention with Cross-Attention
- ❌ **Inaccurate Candidate Statement:** *"In self-attention, the Query comes from the user prompt and the Key comes from the database document."*
- ⚠️ **Why It Is Inaccurate:** In **Self-Attention**, `Q, K`, and `V` all originate from the **exact same input sequence**. What the candidate described is **Cross-Attention** (used in encoder-decoder models like T5, where `Q` comes from the decoder and `K, V` come from the encoder).
- ✅ **Technically Rigorous Delivery:** *"Self-attention computes token-to-token interactions within a single sequence where Q, K, and V are linear projections of the same input."*

### 3. Claiming NSP is Essential for Modern Language Models
- ❌ **Inaccurate Candidate Statement:** *"BERT's Next Sentence Prediction is a critical pretraining task used by all modern foundation models to understand paragraphs."*
- ⚠️ **Why It Is Inaccurate:** RoBERTa proved in 2019 that NSP was noisy and unhelpful. Modern pretraining regimens have completely abandoned NSP in favor of contiguous sequence masking.
- ✅ **Technically Rigorous Delivery:** *"NSP was an original BERT objective discarded by RoBERTa and subsequent models because sentence-pair sampling introduced topic noise that degraded representations."*

---

## J. Practical Exercise: Self-Attention Matrix Walkthrough

### Scenario
Implement a minimal, pure-Python single-head Self-Attention function from scratch using NumPy to compute:
`Attention(Q, K, V) = Softmax( (Q * K^T) / sqrt(d_k) ) * V`

---

### Benchmark Solution

```python
import numpy as np

def scaled_dot_product_attention(Q: np.ndarray, K: np.ndarray, V: np.ndarray, mask: np.ndarray = None):
    """
    Computes Scaled Dot-Product Attention.
    Q: (seq_len, d_k)
    K: (seq_len, d_k)
    V: (seq_len, d_v)
    mask: Optional boolean matrix (seq_len, seq_len) where True indicates masked out tokens.
    """
    d_k = Q.shape[-1]
    
    # Step 1: Raw attention scores (Q * K^T)
    scores = np.matmul(Q, K.T)
    
    # Step 2: Scale by sqrt(d_k)
    scaled_scores = scores / np.sqrt(d_k)
    
    # Step 3: Apply mask if provided (e.g., causal mask for decoders)
    if mask is not None:
        scaled_scores = np.where(mask, -1e9, scaled_scores)
        
    # Step 4: Softmax along last dimension (row-wise)
    # Subtract max for numerical stability
    exp_scores = np.exp(scaled_scores - np.max(scaled_scores, axis=-1, keepdims=True))
    attention_weights = exp_scores / np.sum(exp_scores, axis=-1, keepdims=True)
    
    # Step 5: Weighted sum of values (Weights * V)
    output = np.matmul(attention_weights, V)
    
    return output, attention_weights

# Verification Run
if __name__ == "__main__":
    np.random.seed(42)
    seq_len = 3  # "The", "bank", "overflowed"
    d_k = 4      # Dimension of keys/queries
    d_v = 4      # Dimension of values

    # Simulated projected Q, K, V matrices
    Q = np.random.randn(seq_len, d_k)
    K = np.random.randn(seq_len, d_k)
    V = np.random.randn(seq_len, d_v)

    # 1. Unmasked Bidirectional Attention (BERT style)
    out_bert, weights_bert = scaled_dot_product_attention(Q, K, V)
    print("--- BERT BIDIRECTIONAL ATTENTION WEIGHTS ---")
    print(np.round(weights_bert, 3))
    # Each row sums to 1.0; all tokens attend to all tokens
    assert np.allclose(weights_bert.sum(axis=1), 1.0)

    # 2. Causal Masked Attention (GPT style)
    # Upper triangular mask where row i cannot attend to col j if j > i
    causal_mask = np.triu(np.ones((seq_len, seq_len), dtype=bool), k=1)
    out_gpt, weights_gpt = scaled_dot_product_attention(Q, K, V, mask=causal_mask)
    print("\n--- GPT CAUSAL ATTENTION WEIGHTS ---")
    print(np.round(weights_gpt, 3))
    # In causal attention, token 0 cannot attend to token 1 or 2
    assert weights_gpt[0, 1] == 0.0 and weights_gpt[0, 2] == 0.0
    print("\n[SUCCESS] Self-attention invariants and causal masking verified.")
```

---

## K. Revision Notes (Rapid-Recall Deck)

### Key Takeaways
1. **Self-Attention Computes Dynamic Token Interactions:** Replaces rigid RNN recurrence with parallel `O(1)` path length all-to-all attention.
2. **`sqrt(d_k)` Scaling Prevents Gradient Vanishing:** Keeps Softmax gradients healthy as vector dimensions scale.
3. **BERT is an Encoder:** Bidirectional attention allows every token to synthesize full past and future context; perfect for search and classification.
4. **RoBERTa Proved NSP Was Detrimental:** Dropping NSP and training purely with MLM on longer sequences improves downstream representation quality.

### Important Distinctions
- **Causal Masking vs. Bidirectional:** Causal (GPT) masks future tokens to enable text generation; Bidirectional (BERT) allows all tokens to see each other for semantic extraction.
- **`[CLS]` Token vs. Mean Pooling:** `[CLS]` is a classification head token; Mean Pooling averages all token vectors and is superior for document embeddings.

### Compact Mental Model
> *"Self-Attention is a soft database lookup: Query matches against Key to compute a similarity weight, which pulls the corresponding Value. BERT looks in all directions simultaneously; GPT looks only in the rearview mirror."*

### 5 Rapid-Recall Questions

1. **Q: What is the mathematical role of the `sqrt(d_k)` term in the attention equation?**  
   *A:* It prevents large dot products from pushing the Softmax function into saturation regions with near-zero gradients.

2. **Q: What was the 80/10/10 schedule in BERT's Masked Language Modeling?**  
   *A:* Of the 15% masked tokens: 80% replaced with `[MASK]`, 10% replaced with a random token, 10% kept unchanged to avoid distribution mismatch at inference.

3. **Q: Why was Next Sentence Prediction (NSP) removed in RoBERTa?**  
   *A:* Sentence-pair sampling introduced cross-document topic noise that harmed representation quality; MLM alone on continuous texts outperformed it.

4. **Q: Why does multi-head attention outperform a single large attention head?**  
   *A:* Multiple heads allow the model to attend simultaneously to different types of semantic relationships (syntax, coreference, negation).

5. **Q: What is the computational complexity of standard self-attention over sequence length `N`?**  
   *A:* `O(N^2)` time and memory complexity due to the `N * N` attention weight matrix.

### Spaced-Revision Checklist
- [ ] **24 Hours After Study:** Write down the attention formula and explain `Q, K, V` roles from memory.
- [ ] **3 Days After Study:** Deliver Section B (Short Spoken Answer) aloud in under 90 seconds.
- [ ] **7 Days After Study:** Re-read Section F (Transformer Families Table) and Section G (`[CLS]` vs. Mean Pooling).
- [ ] **30 Days After Study:** Run the Self-Attention implementation in Section J.
