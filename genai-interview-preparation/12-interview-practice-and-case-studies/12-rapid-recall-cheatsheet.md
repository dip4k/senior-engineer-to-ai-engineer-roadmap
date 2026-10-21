# The 48-Hour Rapid-Recall & Formula Cheatsheet for AI Platform Engineers

- **Track:** Track 12: Interview Practice, System Design & Case Studies
- **Target Persona:** Senior Software Engineer / Lead / Staff AI Platform Architect
- **Focus:** High-Density 80/20 Revision Guide for the Final 48 Hours Before Tech Screens and Whiteboard Loops
- **Learning Priority:** P0: Essential
- **Depth Tier:** D1/D2/D3 Rapid Recall Synthesis
- **Interview Relevance:** Immediate Technical Memory & Mathematical Recall across All Domains

---

## 1. Critical Equations & Complexity Bounds

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           CORE FORMULA AT-A-GLANCE                          │
├───────────────────────┬─────────────────────────────────────────────────────┤
│ Attention Complexity  │ Time: O(N^2 · d)  |  Memory: O(N^2) (Flash: O(N))    │
├───────────────────────┼─────────────────────────────────────────────────────┤
│ KV-Cache Size (Bytes) │ 2 * n_layers * n_heads_kv * d_head * seq_len * B * P│
├───────────────────────┼─────────────────────────────────────────────────────┤
│ AdamW Training Footpr.│ 16 Bytes / Parameter (Weights + Grads + Moments)    │
├───────────────────────┼─────────────────────────────────────────────────────┤
│ LoRA Weight Update    │ W = W0 + (α / r) · (B · A)                          │
├───────────────────────┼─────────────────────────────────────────────────────┤
│ Unit-Norm Geometry    │ ||u||=||v||=1  →  cos(θ) = u · v = 1 - 0.5·||u-v||^2│
├───────────────────────┼─────────────────────────────────────────────────────┤
│ Reciprocal Rank Fusion│ RRF_Score(d) = Σ [ 1 / (60 + rank_m(d)) ]           │
├───────────────────────┼─────────────────────────────────────────────────────┤
│ Triplet Loss (Margin) │ L = max(0, D(Anchor, Positive) - D(Anchor, Neg) + m)│
└───────────────────────┴─────────────────────────────────────────────────────┘
```

---

### 1.1 Self-Attention Computational & Memory Complexity

For input token sequence of length `N` and model hidden dimension `d` (where `d = n_heads · d_head`):
- Projections: `Q = X · W_Q`, `K = X · W_K`, `V = X · W_V` (all of dimension `N × d`).
- Raw Attention Scores: `S = (Q · K^T) / sqrt(d_k)` → Matrix multiplication of `(N × d) × (d × N)` produces an `N × N` matrix. FLOPs: `2 · N^2 · d`.
- Attention Probabilities: `P = softmax(S)` → Evaluated over `N × N` elements.
- Context Matrix: `O = P · V` → Matrix multiplication of `(N × N) × (N × d)` produces an `N × d` matrix. FLOPs: `2 · N^2 · d`.

#### Complexity Totals:
- **Time Complexity:** `O(N^2 · d)` operations per attention layer.
- **Memory Complexity (Standard Attention):** Materializes the full `N × N` attention score matrix in GPU High Bandwidth Memory (HBM) for backpropagation: `O(N^2)` memory.
  - *Numerical Example:* At sequence length `N = 128,000` tokens, storing an FP16 `N × N` matrix requires:
    `128,000 * 128,000 * 2 bytes = 32.768 GB` of VRAM per attention head per layer. Standard attention causes immediate Out-Of-Memory (OOM).

#### The FlashAttention Optimization:
- **Mechanism:** FlashAttention (Dao et al.) tiles the `Q`, `K`, and `V` matrices into SRAM blocks (20 TB/s bandwidth) and computes softmax incrementally using the **Online Softmax Trick** without materializing the full `N × N` intermediate attention matrix in HBM (1.5–3.3 TB/s bandwidth).
- **Complexity Impact:**
  - Memory complexity drops from `O(N^2)` to **`O(N)`**.
  - Runtime speedup: 2x to 4x faster by reducing IO-bound HBM read/write traffic.

---

### 1.2 KV-Cache Sizing Formula & Worked Examples

During autoregressive generation, past Key and Value activation vectors are cached to avoid recomputing attention over preceding tokens.

#### The Exact Formula:
```text
KV_Cache_Bytes = 2 * n_layers * n_heads_kv * d_head * seq_len * batch_size * precision_bytes
```
- `2`: Factor for storing both Key (`K`) and Value (`V`) tensors.
- `n_layers`: Number of Transformer decoder layers.
- `n_heads_kv`: Number of Key-Value attention heads.
  - In Multi-Head Attention (MHA): `n_heads_kv = n_heads_q`.
  - In Grouped-Query Attention (GQA): `n_heads_kv = n_heads_q / group_ratio` (e.g., LLaMA-3-8B has 32 query heads, 8 KV heads → ratio 4:1).
  - In Multi-Query Attention (MQA): `n_heads_kv = 1`.
- `d_head`: Dimension of each attention head (`d_model / n_heads_q`).
- `seq_len`: Total context length (prompt tokens + generated tokens).
- `batch_size`: Number of concurrent requests being processed.
- `precision_bytes`: 2 bytes for FP16/BF16; 1 byte for FP8/INT8.

#### Worked Example A: LLaMA-3-8B (FP16, GQA)
- `n_layers = 32`, `n_heads_kv = 8`, `d_head = 128`, `precision = 2 bytes (FP16)`
- KV bytes per token per request:
  `2 * 32 * 8 * 128 * 1 * 1 * 2 = 131,072 bytes = 128 KB / token`
- At sequence length `seq_len = 8,192` tokens and `batch_size = 16`:
  `128 KB * 8,192 * 16 = 16,777,216 KB ≈ 16.78 GB of VRAM`

#### Worked Example B: LLaMA-3-70B (FP16, GQA)
- `n_layers = 80`, `n_heads_kv = 8`, `d_head = 128`, `precision = 2 bytes (FP16)`
- KV bytes per token per request:
  `2 * 80 * 8 * 128 * 1 * 1 * 2 = 327,680 bytes = 320 KB / token`
- At sequence length `seq_len = 8,192` tokens and `batch_size = 16`:
  `320 KB * 8,192 * 16 = 41,943,040 KB ≈ 41.94 GB of VRAM`
- *Comparison Note:* If LLaMA-3-70B used standard MHA with 64 KV heads instead of GQA (8 KV heads), the KV cache would require **335.5 GB of VRAM** for the same batch!

---

### 1.3 AdamW Optimizer 16-Byte Parameter Breakdown (Full Fine-Tuning)

When fine-tuning a model with mixed-precision (FP16/BF16) AdamW, memory consumption is governed by 5 distinct state components per parameter:

```text
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ADAMW 16-BYTE MEMORY FOOTPRINT BREAKDOWN                 │
├──────────────────────────────────────┬──────────┬───────────────────────────┤
│ Component                            │ Precision│ Bytes per Parameter       │
├──────────────────────────────────────┼──────────┼───────────────────────────┤
│ 1. Model Weights (Forward Pass)      │ FP16/BF16│ 2 Bytes                   │
│ 2. Gradients (Backward Pass)         │ FP16/BF16│ 2 Bytes                   │
│ 3. Adam First Momentum Vector (m_t)  │ FP32     │ 4 Bytes                   │
│ 4. Adam Second Momentum Vector (v_t) │ FP32     │ 4 Bytes                   │
│ 5. Master Model Weights Copy         │ FP32     │ 4 Bytes                   │
├──────────────────────────────────────┼──────────┼───────────────────────────┤
│ TOTAL OPTIMIZER & WEIGHT STATIC VRAM │          │ 16 Bytes / Parameter      │
└──────────────────────────────────────┴──────────┴───────────────────────────┘
```

#### Rule of Thumb:
- **Full Parameter Fine-Tuning VRAM Minimum:**
  `Static VRAM = Parameter Count * 16 Bytes`
- *7B Parameter Model:* `7 * 10^9 * 16 bytes = 112 GB VRAM` (requires 2x A100-80GB GPUs).
- *70B Parameter Model:* `70 * 10^9 * 16 bytes = 1,120 GB VRAM` (requires at least 16x A100-80GB GPUs with ZeRO-3 / FSDP sharding).

---

### 1.4 LoRA (Low-Rank Adaptation) Parameter Mechanics

LoRA freezes the pre-trained base model weights `W0` (`d_out × d_in`) and constrains the parameter update `ΔW` by representing it as a low-rank matrix decomposition:
```text
W = W0 + ΔW = W0 + (α / r) · (B · A)
```
- `W0`: Frozen base weights of shape `(d_out × d_in)`.
- `A`: Down-projection matrix of shape `(r × d_in)`, initialized from a Gaussian distribution `N(0, σ^2)`.
- `B`: Up-projection matrix of shape `(d_out × r)`, initialized to zero (ensuring `ΔW = 0` at iteration 0).
- `r`: Rank of decomposition (typically `r ∈ {8, 16, 32, 64}`).
- `α`: Constant scaling hyperparameter (typically `α = 2r`).

#### Parameter Count Comparison:
- Original Full Weight Matrix: `Params_orig = d_out * d_in`
- LoRA Trainable Parameters: `Params_LoRA = r * (d_in + d_out)`
- *Example:* For hidden dimension `d_in = d_out = 4,096` and rank `r = 16`:
  - Full matrix: `4,096 * 4,096 = 16,777,216` parameters (33.5 MB in FP16).
  - LoRA adapter: `16 * (4,096 + 4,096) = 131,072` parameters (0.26 MB in FP16) → **99.2% parameter reduction**.
- **Zero-Latency Serving Fold:**
  During deployment, the adapter can be folded directly into the base weights: `W_serving = W0 + (α/r) · (B · A)`. This introduces **0ms latency overhead** during inference.

---

### 1.5 Vector Metric Geometry: Cosine vs. Dot Product vs. Euclidean Distance

Let `u` and `v` be vectors in `R^d`.
- **Dot Product (Inner Product):** `u · v = Σ (u_i * v_i)`
- **Cosine Similarity:** `cos(θ) = (u · v) / (||u||_2 * ||v||_2)`
- **Euclidean (L2) Distance:** `||u - v||_2 = sqrt(Σ (u_i - v_i)^2)`

#### The Golden Unit-Norm Equivalence:
When embeddings are pre-normalized to unit length (`||u||_2 = 1` and `||v||_2 = 1`):
```text
cos(θ) = u · v
||u - v||_2^2 = ||u||^2 + ||v||^2 - 2(u · v) = 1 + 1 - 2(u · v) = 2 - 2·cos(θ)
```
- **Consequence:** Dot Product, Cosine Similarity, and Euclidean Distance produce the **exact same ranking order** of nearest neighbors.
- **Production Advantage:** Dot Product requires only fused Multiply-Accumulate (MAC) instructions without computing square roots or vector norms, executing up to 3x faster in SIMD/GPU kernels.

---

### 1.6 BM25 Okapi Scoring & TF Saturation Formula

BM25 scores document `D` against query tokens `Q = {q_1, q_2, ..., q_m}`:
```text
BM25(D, Q) = Σ [ IDF(q_i) * (TF(q_i, D) * (k1 + 1)) / (TF(q_i, D) + k1 * (1 - b + b * (|D| / avgDL))) ]
```
Where:
```text
IDF(q_i) = ln( (N - n(q_i) + 0.5) / (n(q_i) + 0.5) + 1 )
```
- `N`: Total documents in corpus; `n(q_i)`: Number of documents containing token `q_i`.
- `TF(q_i, D)`: Frequency of term `q_i` in document `D`.
- `|D|`: Token count of document `D`; `avgDL`: Average document length across corpus.
- `k1`: Term frequency saturation parameter (standard: `k1 = 1.2` to `1.5`).
- `b`: Document length normalization factor (standard: `b = 0.75`).

#### Why BM25 Outperforms Standard TF-IDF:
- Standard TF-IDF scales term frequency linearly (`TF`) or logarithmically (`1 + ln(TF)`), allowing repeated keyword spam to artificially inflate scores.
- In BM25, as `TF → ∞`, the term score saturates asymptotically at `(k1 + 1) · IDF`. Repeating a keyword 100 times yields virtually the same score as repeating it 5 times.

---

### 1.7 Reciprocal Rank Fusion (RRF) Formula

Combines ranked search results from `M` distinct retrieval engines (e.g., BM25 lexical + Dense vector + Splade):
```text
RRF_Score(d) = Σ_(m ∈ M) [ 1 / (k + rank_m(d)) ]
```
- `rank_m(d)`: The 1-based ordinal rank of document `d` in retriever `m`. If document `d` is not retrieved by system `m`, its contribution from that system is 0.
- `k`: Ranking smoothing constant (standard constant: `k = 60`).
- **Why RRF is the Production Standard:** Dense vector cosine scores (`[0.0, 1.0]`) and BM25 scores (`[0.0, 50.0+]`) occupy entirely different mathematical distributions. Normalizing raw scores causes severe calibration drift. RRF uses purely ordinal ranks, making it immune to distribution shifts.

---

### 1.8 Triplet Loss Margin Equation

Used to train dense embedding models (e.g., Sentence-BERT, BGE):
```text
Loss(a, p, n) = max(0, D(Anchor, Positive) - D(Anchor, Negative) + margin)
```
- `Anchor (a)`: Query vector.
- `Positive (p)`: Ground-truth relevant document vector.
- `Negative (n)`: Irrelevant document vector.
- `D(x, y)`: Distance metric (e.g., `1 - cos(x, y)` or `||x - y||_2^2`).
- `margin`: Minimum geometric separation distance enforced between positive and negative pairs (typically `0.2` to `0.4`).
- **Hard Negative Mining:**
  - Easy Negatives (`D(a, n) > D(a, p) + margin`): Loss = 0. Zero gradient; model learns nothing.
  - Semi-Hard Negatives (`D(a, p) < D(a, n) < D(a, p) + margin`): Within margin; provides steady gradient.
  - Hard Negatives (`D(a, n) < D(a, p)`): False positive closer than true positive; yields maximum gradient update.

---

## 2. Hardware Memory & Sizing Rules of Thumb

### 2.1 Model VRAM Sizing Table Across Precision Formats

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                          MODEL VRAM ALLOCATION & HARDWARE REQUIREMENTS                      │
├────────────┬──────────┬──────────┬──────────┬──────────────┬───────────────┬────────────────┤
│ Model Size │ FP16     │ INT8     │ INT4     │ Min VRAM     │ Full SFT VRAM │ Min GPU        │
│ Parameters │ (2 B/p)  │ (1 B/p)  │ (0.5 B/p)│ Inference    │ (16 B/param)  │ Hardware       │
├────────────┼──────────┼──────────┼──────────┼──────────────┼───────────────┼────────────────┤
│ 7B / 8B    │ 16 GB    │ 8 GB     │ 4.5 GB   │ 20 GB (FP16) │ 128 GB        │ 1x RTX 4090 /  │
│            │          │          │          │ 10 GB (INT4) │ (2x A100-80G) │ 1x A10G (24G)  │
├────────────┼──────────┼──────────┼──────────┼──────────────┼───────────────┼────────────────┤
│ 13B / 14B  │ 28 GB    │ 14 GB    │ 7.5 GB   │ 36 GB (FP16) │ 224 GB        │ 1x A100-40G or │
│            │          │          │          │ 16 GB (INT4) │ (4x A100-80G) │ 2x RTX 4090    │
├────────────┼──────────┼──────────┼──────────┼──────────────┼───────────────┼────────────────┤
│ 70B        │ 140 GB   │ 70 GB    │ 38 GB    │ 160 GB (FP16)│ 1,120 GB      │ 2x A100-80GB or│
│            │          │          │          │ 48 GB (INT4) │(16x A100-80G) │ 4x A100 (FP16) │
├────────────┼──────────┼──────────┼──────────┼──────────────┼───────────────┼────────────────┤
│ 405B       │ 810 GB   │ 405 GB   │ 215 GB   │ 920 GB (FP16)│ 6,480 GB      │ 16x H100-80G or│
│            │          │          │          │ 260 GB (INT4)│(128x H100-80G)│ 8x H200 (INT4) │
└────────────┴──────────┴──────────┴──────────┴──────────────┴───────────────┴────────────────┘
```

#### Production Inference VRAM Watermark Rule:
```text
Total_VRAM = Weights_VRAM + KV_Cache_VRAM + Activation_VRAM + CUDA_Context (~1.5 GB)
```
- Always allocate at least **20% to 25% VRAM headroom** above static model weights to accommodate KV cache expansion and batch concurrency bursts without triggering CUDA OOMs.

---

### 2.2 Token, Word, and Speed Conversion Multipliers

- **Token-to-Word Conversion (English Prose):**
  - `1 token ≈ 0.75 English words`
  - `1,000 tokens ≈ 750 words`
  - `1 page of single-spaced text ≈ 500 words ≈ 650–700 tokens`
- **Code & Technical Notation:**
  - `1 code token ≈ 0.5 words` (code has dense whitespace, brackets, punctuation).
- **Human Reading vs. LLM Processing Speeds:**
  - Average human reading speed: `250 words/min ≈ 5.5 tokens/sec`.
  - Acceptable streaming generation speed (TPOT): `25–40 tokens/sec` (feels instantaneous to human reader).
  - Fast interactive voice agent speed: `50–80 tokens/sec`.

---

### 2.3 GPU Hardware Specifications & Bandwidth Ceiling

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                           PRODUCTION GPU HARDWARE COMPARISON MATRIX                         │
├────────────────────┬──────────┬──────────────┬───────────────┬──────────────┬───────────────┤
│ GPU Architecture   │ VRAM     │ Memory Bandw.│ FP16/BF16     │ Interconnect │ Primary       │
│                    │ Capacity │ (HBM / GDDR) │ Tensor TFLOPS │ Bandwidth    │ Use Case      │
├────────────────────┼──────────┼──────────────┼───────────────┼──────────────┼───────────────┤
│ NVIDIA RTX 4090    │ 24 GB    │ 1.00 TB/s    │ 165 TFLOPS    │ PCIe Gen4    │ Dev / Protot. │
│                    │ GDDR6X   │              │ (Dense)       │ (64 GB/s)    │ Small Models  │
├────────────────────┼──────────┼──────────────┼───────────────┼──────────────┼───────────────┤
│ NVIDIA A10G        │ 24 GB    │ 0.60 TB/s    │ 125 TFLOPS    │ PCIe Gen4    │ Cost-Effect.  │
│                    │ GDDR6    │              │               │ (64 GB/s)    │ Encoders/7B   │
├────────────────────┼──────────┼──────────────┼───────────────┼──────────────┼───────────────┤
│ NVIDIA L40S        │ 48 GB    │ 0.86 TB/s    │ 366 TFLOPS    │ PCIe Gen4    │ High-compute  │
│                    │ GDDR6    │              │               │ (64 GB/s)    │ Fine-Tuning   │
├────────────────────┼──────────┼──────────────┼───────────────┼──────────────┼───────────────┤
│ NVIDIA A100 SXM4   │ 80 GB    │ 2.03 TB/s    │ 312 TFLOPS    │ NVLink 3     │ Production    │
│                    │ HBM2e    │              │               │ (600 GB/s)   │ Enterprise    │
├────────────────────┼──────────┼──────────────┼───────────────┼──────────────┼───────────────┤
│ NVIDIA H100 SXM5   │ 80 GB    │ 3.35 TB/s    │ 989 TFLOPS    │ NVLink 4     │ Frontier Scale│
│                    │ HBM3     │              │               │ (900 GB/s)   │ Low Latency   │
├────────────────────┼──────────┼──────────────┼───────────────┼──────────────┼───────────────┤
│ NVIDIA H200 SXM5   │ 141 GB   │ 4.80 TB/s    │ 989 TFLOPS    │ NVLink 4     │ Ultra-Large   │
│                    │ HBM3e    │              │               │ (900 GB/s)   │ Models / 70B  │
└────────────────────┴──────────┴──────────────┴───────────────┴──────────────┴───────────────┘
```

#### The Arithmetic Intensity Boundary (Prefill vs. Decoding):
```text
Arithmetic Intensity = Total FLOPs / Total Memory Access Bytes
```
- **Prefill Phase (Prompt Processing):**
  - Processes `N` prompt tokens in parallel via matrix-matrix multiplication (`GEMM`).
  - High Arithmetic Intensity: ~100–300 FLOPs/byte.
  - **Compute-Bound:** GPU Tensor Cores are fully saturated. Time-to-First-Token (TTFT) scales with prompt token length.
- **Decoding Phase (Autoregressive Generation):**
  - Generates 1 token per forward pass via matrix-vector multiplication (`GEMV`).
  - Low Arithmetic Intensity: < 1 FLOP/byte.
  - **Memory-Bandwidth Bound:** For every single generated token, all model weights must be transferred from HBM into SRAM caches.
  - Theoretical Maximum Generation Speed (Single-Stream):
    ```text
    Max Tokens / Sec = GPU Memory Bandwidth (Bytes/sec) / Model Weight Footprint (Bytes)
    ```
    *Example:* A 70B model in FP16 (140 GB footprint) on an A100-SXM4 (2.03 TB/s bandwidth):
    `Max Tokens/sec = 2,030 GB/s / 140 GB = 14.5 tokens/sec` (Single request ceiling!).

---

## 3. Key Architectural Trade-Off Tables

### Table 1: Retrieval Paradigms: Dense vs. Sparse vs. Hybrid

| Dimension | Dense Vector Retrieval | Sparse BM25 Retrieval | Hybrid Fusion (BM25 + Dense + RRF) |
|---|---|---|---|
| **Mechanism** | Cosine similarity on dense embedding vectors | Inverted index token matching with TF-IDF saturation | Dual retrieval combined via Reciprocal Rank Fusion |
| **Strengths** | Understands semantic intent, synonyms, paraphrasing | Exact keyword matches, part numbers, statutory IDs | Best-in-class recall across both semantic and exact terms |
| **Weaknesses** | Fails on exact product codes, acronyms, rare names | Zero semantic generalization; vulnerable to vocabulary mismatch | Higher query latency; requires maintaining two indices |
| **Index Footprint** | Large (600 GB+ for 200M chunks); requires RAM | Compact (50–100 GB); easily memory-mapped from SSD | Moderate (Vector RAM + Lucene SSD storage) |
| **Search Latency** | 15ms – 40ms (HNSW graph traversal) | 5ms – 15ms (Inverted index lookup) | 25ms – 55ms (Parallel lookup + RRF scoring) |
| **Production Fit** | Conversational queries, conceptual discovery | Catalog search, legal case citations, medical codes | Enterprise enterprise search, compliance, finance |

---

### Table 2: Reranking & Retrieval Topologies

| Dimension | Bi-Encoder (Embedding) | Cross-Encoder (Reranker) | Late-Interaction (ColBERT) |
|---|---|---|---|
| **Architecture** | Dual independent encoders: `sim(E(q), E(d))` | Single encoder cross-attention: `E([q; d])` | Multi-vector max-similarity: `Σ max(E(q)_i · E(d)_j)` |
| **Computational Cost**| Low (pre-computed document embeddings) | High (evaluates all tokens jointly per pair) | Medium (token-level bag-of-embeddings) |
| **Latency per 100 Docs**| Sub-5ms (vector inner product) | 80ms – 250ms (full transformer forward pass) | 20ms – 40ms (vector gathering + reduction) |
| **Recall / Precision** | Moderate (information compressed to 1 vector)| Exceptional (full token-to-token cross-attention)| Very high (preserves granular token alignment) |
| **Scalability** | Scales to billions of documents | Max 50–100 candidate documents | Scales to millions of documents |
| **Production Placement**| First-Stage Retrieval (Top-100 candidates) | Second-Stage Reranking (Top-10 candidates) | High-accuracy first-stage replacement |

---

### Table 3: Model Adaptation Strategies: The 5 Options

| Strategy | When to Choose | Cost & Infra | Latency Impact | Data Requirement | Primary Risk |
|---|---|---|---|---|---|
| **1. Prompt Engineering / ICL** | Rapid prototyping, zero training data | Lowest (API token costs only) | Increases TTFT (longer prompt) | 0 to 10 examples | Context overflow, brittle formatting |
| **2. Retrieval-Augmented Gen (RAG)** | Dynamic knowledge, real-time facts, citations | Moderate (Vector DB + Embedding pipeline) | Adds 50ms – 150ms retrieval latency | Unstructured raw text documents | Outdated index, retrieval noise |
| **3. LoRA / QLoRA Adaptation** | Domain style, complex schema enforcement | Low-Medium (1–2 GPUs, 2–8 hours training) | Zero inference latency overhead | 1,000 – 10,000 curated input/output pairs | Catastrophic forgetting on general tasks |
| **4. Full Parameter SFT** | Deep behavior shift, novel language mastery | High (Multi-GPU clusters, days of compute) | Zero inference latency overhead | 50,000 – 500,000 verified pairs | Model divergence, high training cost |
| **5. Continual Pre-Training** | Proprietary domain corpus (legal, bio, telecom)| Massive ($100k+, hundreds of GPUs) | Zero inference latency overhead | 10B – 100B raw domain tokens | Catastrophic forgetting, loss divergence |

---

### Table 4: MCP Deployment Topologies (Model Context Protocol)

| Dimension | Local Stdio Process | Remote Server-Sent Events (SSE) / HTTP | In-Process Embedded SDK |
|---|---|---|---|
| **Transport** | Standard Input / Output (`stdin`/`stdout`) | HTTP POST + SSE (`text/event-stream`) | Direct function call / Memory heap |
| **Network Boundary** | Local host only; zero network latency | Distributed across VPC, microservices, cloud | Same process address space |
| **Security Model** | Host-level process isolation (UID / cgroups) | Mutual TLS, OAuth2, ABAC policy gateways | Internal memory security boundaries |
| **Concurrency** | 1 client per child process instance | High concurrency (thousands of agent sessions) | Bounded by host language threading |
| **Operational Scaling**| Difficult to scale horizontally | Standard container scaling (K8s pods, ALBs) | Scales with application monolith |
| **Use Case** | Local desktop tools (Claude Desktop, IDEs) | Enterprise microservice agent platforms | High-performance monolithic agent runtimes |

---

### Table 5: Inference Serving Engines: vLLM vs. TGI vs. TensorRT-LLM

| Dimension | vLLM | HuggingFace TGI | NVIDIA TensorRT-LLM | SGLang |
|---|---|---|---|---|
| **Core Innovation** | PagedAttention (zero memory waste) | Production-ready router & token streaming | Custom FP8 Tensor Core kernel compilation | RadixAttention (automatic KV cache reuse) |
| **Serving Throughput** | High (Industry standard) | Moderate-High | Maximum (Lowest latency, highest QPS) | Ultra-High for complex multi-turn/agents |
| **Compilation Overhead**| Instant (eager PyTorch + Triton) | Fast start | Slow (requires Ahead-of-Time TRT compilation)| Fast |
| **Hardware Portability**| NVIDIA GPUs, AMD ROCm, Intel Gaudi | NVIDIA GPUs, AWS Inferentia | NVIDIA GPUs exclusively | NVIDIA GPUs |
| **Quantization Support**| AWQ, GPTQ, FP8, INT4 | AWQ, GPTQ, BitsAndBytes | FP8, FP4, INT8 SmoothQuant, AWQ | AWQ, GPTQ, FP8 |
| **Best Used For** | General enterprise LLM microservices | Fast Hugging Face hub deployments | Mission-critical low-latency SLAs (<20ms) | Complex structured agents, tree-search |

---

## 4. The 10 Invariant Rules of Production AI Systems

These ten engineering principles represent non-negotiable fundamentals that Senior and Staff candidates must articulate when designing production architectures:

1. **The Invariant of Arithmetic Intensity:**
   *Autoregressive token decoding is memory-bandwidth bound; prompt prefill is compute bound.* Never attempt to scale decoding throughput by adding GPU compute cores without expanding memory bus bandwidth.

2. **The Principle of Bounded Context & Progressive Decay:**
   *Never allow conversation history or agent scratchpads to grow unbounded.* Enforce strict token budgets with sliding-window compaction, recursive summarization, and explicit FIFO message eviction to prevent exponential latency degradation.

3. **The Hybrid Retrieval Imperative:**
   *Never rely solely on dense embeddings for enterprise search.* Dense vector search fails catastrophically on exact part numbers, statutory citations, and alphanumeric identifiers. Production search must be hybrid (BM25 + Dense fused via RRF).

4. **The Zero-Trust Model Boundary:**
   *Instructions inside context windows are untrusted data, not security policies.* Never rely on system prompts or instruction following to enforce authorization, data isolation, or safety invariants. Security must be enforced outside the model via deterministic gateways.

5. **Deterministic State Guards Probabilistic Execution:**
   *Every stateful agent loop must be bounded by a finite state machine and an append-only Write-Ahead Log (WAL).* Probabilistic models must never mutate database records directly; they propose structured payloads to be validated and committed by deterministic policy engines.

6. **The Memory Expansion Law of Vector Indices:**
   *In-memory vector indices grow far beyond raw float storage.* HNSW graph edges add 60% to 100% memory overhead on top of raw vector storage. Systems at scale must enforce Scalar Quantization (SQ8) or Product Quantization (PQ) to avoid memory exhaustion.

7. **The Idempotency Contract of External Actions:**
   *Every side-effecting agent tool call must carry a deterministic idempotency key.* In distributed networks, transient timeouts trigger automated retries; without idempotency keys, payment and booking actions risk duplicate execution.

8. **Cryptographic Multi-Tenant Isolation:**
   *Multi-tenant vector search must enforce pre-filtering with index-level logical or cryptographic separation.* Post-filtering retrieved nearest neighbors exposes the system to starvation attacks and cross-tenant leakage.

9. **Statistical CI/CD Quality Gating:**
   *Prompts, chunking parameters, and embedding models must be gated by automated regression suites in CI/CD.* Model upgrades must prove non-regression across Faithfulness, Context Recall, and Answer Relevance against curated golden benchmarks before hitting production.

10. **Abstention Over Hallucination:**
    *A calibrated "I don't know" is always cheaper than a confident hallucination.* In high-liability domains (banking, legal, medicine), the system must enforce strict confidence thresholds and abstention fallbacks when retrieval relevance falls below safety barriers.

---

## 5. 20 Rapid-Fire Definition Cards

Use these flashcard-style cards for high-density rapid review of easily confused concepts.

---

#### Card 1: Temperature vs. Top-p (Nucleus Sampling)
- **Temperature (`T`):** Scales the raw logit values before applying softmax: `P_i = softmax(z_i / T)`. High temperature flattens the distribution (higher diversity, more random); low temperature sharpens the peak (near-deterministic greedy selection).
- **Top-p (Nucleus):** Dynamically filters the vocabulary to the smallest subset of tokens whose cumulative probability exceeds threshold `p` (e.g., `p = 0.90`), dynamically expanding candidate token sets for ambiguous contexts and contracting them for obvious completions.
- **Production Rule:** Never tune both aggressively at once; keep `Top-p = 0.90` and adjust `Temperature` between `0.0` (classification/extraction) and `0.7` (creative prose).

---

#### Card 2: Bi-Encoder vs. Cross-Encoder
- **Bi-Encoder:** Encodes query and document independently into fixed-dimensional vectors: `score = cos(E(q), E(d))`. Extremely fast (sub-5ms via ANN index), but misses token-level interaction. Used for first-stage retrieval.
- **Cross-Encoder:** Concatenates query and document into a single sequence: `score = Model([q; d])`. Allows every query token to attend to every document token via full cross-attention. Extremely accurate, but slow (100ms+). Used for second-stage reranking.

---

#### Card 3: Pre-LN vs. Post-LN vs. RMSNorm
- **Post-LN (Original Transformer):** Normalization occurs on the residual path after attention/MLP. Gradients vanish or explode near input layers, requiring delicate learning rate warmups.
- **Pre-LN:** Normalization occurs before the attention/MLP blocks inside the residual stream. Stabilizes training gradients and allows deep architectures to train reliably without warmup.
- **RMSNorm (LLaMA/Mistral):** Simplifies LayerNorm by calculating Root Mean Square without subtracting the mean: `x_norm = x / sqrt(mean(x^2) + ε) * γ`. Saves 7% computational overhead with zero accuracy loss.

---

#### Card 4: RoPE (Rotary Position Embedding) vs. Absolute Sinusoidal
- **Absolute Sinusoidal:** Adds a static positional vector to token embeddings at the input layer. Degrades when extrapolating beyond training context length.
- **RoPE:** Encodes relative position by multiplying Query and Key vectors by a 2D rotation matrix in the complex plane. Inner product `Q · K^T` naturally depends only on the relative token distance `m - n`. Enables context length extension via interpolation (YaRN).

---

#### Card 5: FlashAttention vs. Standard Multi-Head Attention
- **Standard Attention:** Writes the intermediate `N × N` attention score matrix to slow GPU High Bandwidth Memory (HBM), resulting in `O(N^2)` memory consumption and memory bus bottlenecks.
- **FlashAttention:** Uses SRAM tiling and the online softmax algorithm to fuse projection, softmax, and reduction kernels into a single GPU pass, reducing memory from `O(N^2)` to `O(N)` and speeding up inference by 2x to 4x.

---

#### Card 6: Multi-Query Attention (MQA) vs. Grouped-Query Attention (GQA) vs. MHA
- **Multi-Head Attention (MHA):** `N` query heads, `N` key heads, `N` value heads. Maximum capacity, but massive KV-cache memory footprint.
- **Multi-Query Attention (MQA):** `N` query heads share a single (`1`) key head and value head. Slashes KV cache by `N`x, but can cause quality degradation.
- **Grouped-Query Attention (GQA):** Compromise where `N` query heads are partitioned into `G` groups sharing `G` key/value heads (e.g., LLaMA-3: 32 Q-heads, 8 KV-heads). Retains MHA accuracy while cutting KV-cache size by 75%.

---

#### Card 7: PagedAttention vs. Contiguous Virtual Memory
- **Contiguous Allocation:** Allocates contiguous VRAM chunks for the KV cache of a request based on maximum sequence length. Suffers from severe internal and external memory fragmentation (60% to 80% wasted VRAM).
- **PagedAttention (vLLM):** Partitions KV cache into non-contiguous physical memory blocks managed by a page table (analogous to virtual memory in operating systems), driving memory waste below 4% and enabling 2x to 4x higher batch concurrency.

---

#### Card 8: Continuous (Iteration-Level) Batching vs. Static Batching
- **Static / Dynamic Request Batching:** Batches incoming requests together; all requests in the batch must wait for the slowest, longest generation to finish before exiting, causing GPU underutilization.
- **Continuous (Iteration-Level) Batching:** Batches at the token iteration level. As soon as a request emits an end-of-sequence (`<EOS>`) token, it is evicted from the batch and a new incoming request is inserted into the next iteration pass immediately.

---

#### Card 9: Speculative Decoding vs. Standard Greedy Decoding
- **Standard Decoding:** Target large model generates 1 token per forward pass, bottlenecked by memory bandwidth.
- **Speculative Decoding:** A small, fast draft model (e.g., 1B parameter) speculatively generates `K` candidate tokens. The large target model verifies all `K` tokens simultaneously in a single compute-bound forward pass. Increases throughput by 2x to 3x with zero mathematical loss in target distribution fidelity.

---

#### Card 10: HNSW vs. IVF-PQ Indexing
- **HNSW (Hierarchical Navigable Small World):** Multi-layer graph traversal. Extremely high recall (98%+) and ultra-low query latency, but high memory footprint (requires storing graph edges in RAM).
- **IVF-PQ (Inverted File Product Quantization):** Partitions space into Voronoi clusters (IVF) and compresses vectors into byte-code centroids (PQ). Slashes memory by 80% to 90%, but requires index retraining and offers lower recall.

---

#### Card 11: Reciprocal Rank Fusion (RRF) vs. Score Normalization
- **Score Normalization:** Re-scales raw scores from disparate systems to `[0, 1]` via min-max or z-score normalization. Fails when score distributions shift across query difficulty.
- **RRF:** Re-ranks documents using purely ordinal ranks: `Score = Σ 1 / (60 + rank_i)`. Completely invariant to underlying score distributions and outlier scores.

---

#### Card 12: Context Precision vs. Context Recall (Ragas Triad)
- **Context Precision:** Measures the signal-to-noise ratio in retrieved context: *Are the relevant chunks ranked at the very top of the retrieved context window?* High precision avoids diluting LLM attention with irrelevant distractors.
- **Context Recall:** Measures statutory evidence coverage: *Did the retriever fetch all facts required to answer the question completely?* Low recall forces the LLM to either abstain or hallucinate missing facts.

---

#### Card 13: Faithfulness vs. Answer Relevance (Ragas Triad)
- **Faithfulness:** Measures claim entailment against context: *Can every factual assertion in the generated answer be directly inferred from the retrieved context?* Low faithfulness indicates ungrounded hallucination.
- **Answer Relevance:** Measures query alignment: *Does the generated response directly answer the user's inquiry without extraneous digressions?* An answer can be 100% faithful to context but completely irrelevant to the user prompt.

---

#### Card 14: LoRA vs. QLoRA
- **LoRA:** Trains low-rank adapter matrices `B` and `A` while base weights remain frozen in FP16/BF16.
- **QLoRA:** Quantizes frozen base model weights to NormalFloat4 (NF4) and introduces Double Quantization and Paged Optimizers. Slashes VRAM requirements so that a 70B parameter model can be fine-tuned on a single 48GB GPU.

---

#### Card 15: Direct Preference Optimization (DPO) vs. PPO (RLHF)
- **PPO-based RLHF:** Trains a separate Reward Model, then uses actor-critic reinforcement learning to optimize the policy model against the reward model while penalizing KL divergence. Complex, unstable, and requires maintaining 4 distinct models in GPU memory.
- **DPO:** Mathematically proves that the policy loss can be optimized directly on paired preference data `(y_w, y_l)` using an implicit reward function, eliminating the need for a separate reward model or RL training loop.

---

#### Card 16: Model Context Protocol (MCP) vs. Traditional REST API Calling
- **Traditional REST Tool Calling:** Hardcoded API specs, ad-hoc JSON schemas per provider, tightly coupled to application logic, difficult to share tools across agents.
- **Model Context Protocol (MCP):** Open JSON-RPC standard developed by Anthropic. Decouples client applications from tool providers, standardizing tool discovery (`tools/list`), structured execution (`tools/call`), prompt templates, and resource URI streaming across ecosystems.

---

#### Card 17: Write-Ahead Logging (WAL) vs. Ephemeral Agent Memory
- **Ephemeral Agent Memory:** State is stored in memory or transient message lists. If a network blip or pod crash occurs mid-execution, entire agent state is lost or operations are re-run without idempotency, causing duplicate external mutations.
- **Write-Ahead Logging (WAL):** Every state transition, tool call proposal, and result is appended to an immutable event store before execution. Enables deterministic crash recovery, state replay, and human-in-the-loop pause/resume.

---

#### Card 18: TTFT (Time-to-First-Token) vs. TPOT (Time-Per-Output-Token)
- **TTFT (Prefill Latency):** Duration between user request submission and arrival of the first output token. Dominated by prompt length, retrieval latency, and compute-bound prefill GEMM operations.
- **TPOT (Decoding Latency / Inter-Token Latency):** Duration required to generate each subsequent token. Dominated by memory-bandwidth bound GEMV operations and KV-cache fetch speeds.

---

#### Card 19: Indirect Prompt Injection vs. Direct Jailbreaking
- **Direct Jailbreaking:** Adversary interacts directly with the model, crafting adversarial prompts (e.g., roleplay, DAN) to bypass system safety guardrails.
- **Indirect Prompt Injection:** Adversary smuggles malicious instructions into third-party data sources (web pages, PDFs, emails) that the AI system retrieves and ingests during RAG or tool execution, hijacking agent actions without user awareness.

---

#### Card 20: Platt Scaling / Temperature Scaling vs. Raw Softmax Confidence
- **Raw Softmax Confidence:** Modern deep neural networks and LLMs are notoriously uncalibrated: an output with `softmax = 0.99` often has an empirical accuracy of only 80%.
- **Platt / Temperature Scaling:** Post-processing calibration technique that divides raw logits by an empirical validation temperature scalar `T_cal` before softmax: `P = softmax(z / T_cal)`. Transforms raw logits into mathematically calibrated probabilities suitable for risk gating and abstention.
