# Module 02: Neural Weights, Precision Formats & GPU Memory Physics

- **Domain:** Domain 01: LLM and Machine Learning Foundations
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 2.5 hours
- **Learning Priority:** P0 (Essential Foundation)
- **Depth Tier:** D4 (Internal Mechanics & Hardware Limits)
- **Interview Relevance:** Foundational (Universal across Platform, Applied, and Staff screens)
- **Prerequisites:** Computer architecture (DRAM, cache hierarchies), IEEE-754 floating-point standards.
- **Authoritative Resources:**
  - *Micikevicius et al. (2017)* — [Mixed Precision Training](https://arxiv.org/abs/1710.03740) — Section 3: Implementation Techniques (Verified: 2026-10-10)
  - *Dettmers et al. (2022)* — [LLM.int8(): 8-bit Matrix Multiplication for Transformers at Scale](https://arxiv.org/abs/2208.07339) — Section 2 & 3 (Verified: 2026-10-10)

---

### 1. Interview Question and Difficulty Tier

- **Primary Question:** *"Calculate the exact GPU memory footprint required to serve inference for an 8-billion parameter model versus a 70-billion parameter model in FP16, INT8, and INT4. Then, explain the mathematical breakdown of memory required to full-fine-tune that same 8-billion parameter model using the AdamW optimizer. Where does the memory go, and why does training require 4x to 8x more memory than inference?"*
- **Difficulty Tier:** Senior / Staff AI Engineer
- **Competencies Evaluated:** Hardware Capacity Planning, Numerical Precision Formats (FP32, FP16, BF16, INT8, INT4), Optimizer State Overhead, KV-Cache and Activation Sizing.

---

### 2. Interviewer's Intent

The interviewer wants to establish whether the candidate possesses concrete systems-engineering competence regarding GPU hardware constraints or merely treats model hosting as an abstract cloud API:
- **What they are really testing:**
  1. Does the candidate know the exact byte multiplier for standard numerical representations (2 bytes for FP16/BF16, 1 byte for INT8, 0.5 bytes for INT4)?
  2. Can they break down the **four distinct memory pools** during training: Model Weights, Gradients, Optimizer States (AdamW momentum and variance), and Activations?
  3. Do they understand why Bfloat16 (BF16) has become the industry standard over Float16 (FP16) for training stability?
- **Red Flags:** Saying "70B model needs 70 GB of VRAM" without specifying byte precision; confusing inference memory (weights + KV cache) with training memory (weights + gradients + optimizer states + activations); claiming 8-bit quantization reduces compute FLOPs without addressing memory bandwidth.
- **Green Flags:** Immediately calculating `Params * Bytes_per_param`; explicitly stating AdamW requires 16 bytes of overhead per parameter; distinguishing activation memory from parameter memory; citing Tensor Core utilization and memory-bandwidth vs. compute-bound regimes.

---

### 3. Concise Spoken Answer (30–90 Seconds)

> "To calculate GPU memory, we multiply the parameter count by the precision byte size and add operational overhead.
>
> For **Inference**, memory is dominated by Model Weights and the dynamic KV Cache. At FP16 (2 bytes per parameter), an 8B model requires 16 GB of VRAM just for weights, comfortably fitting on a single 24 GB GPU (like an RTX 4090 or A10G). A 70B model requires 140 GB in FP16, necessitating at least two 80 GB A100s. Under 4-bit quantization (INT4 at 0.5 bytes per parameter), the 8B model compresses to 4 GB, and the 70B model compresses to ~35 GB, enabling a 70B model to run on a single 48 GB A40 GPU. We add 20–30% headroom for context KV cache and activations.
>
> For **Full Fine-Tuning** with AdamW, memory requirements explode from 2 bytes to **16 to 18 bytes per parameter**:
> 1. Model Weights: 2 bytes (FP16/BF16)
> 2. Gradients: 2 bytes (FP16/BF16)
> 3. Optimizer States (AdamW): 12 bytes (4 bytes for master FP32 weights, 4 bytes for first momentum `m_t`, 4 bytes for second variance `v_t`).
>
> Thus, full-tuning an 8B model requires `8B * 16 bytes = 128 GB` of VRAM purely for static state, requiring two 80 GB GPUs before even accounting for batch activations. This is why Parameter-Efficient Fine-Tuning (LoRA) is mandatory in production: by freezing base weights and adapting only low-rank matrices, optimizer overhead drops by over 95%."

---

### 4. Detailed First-Principles Explanation

#### 1. Numerical Precision Formats: The Floating-Point Architecture
A digital computer approximates real numbers using IEEE-754 binary floating-point representations composed of three fields:
`Value = (-1)^Sign * 2^(Exponent - Bias) * (1 + Mantissa)`

```text
FP32 (32-bit Single Precision):
[ 1 sign bit ] [ 8 exponent bits (dynamic range) ] [ 23 mantissa bits (precision) ]
Range: ~1e-38 to ~3e38 | Precision: ~7 decimal digits

FP16 (16-bit Half Precision):
[ 1 sign bit ] [ 5 exponent bits ] [ 10 mantissa bits ]
Range: ~6e-5 to 65,504 | Precision: ~3-4 decimal digits
Bottleneck: Small dynamic range leads to frequent underflow/overflow during backprop.

BF16 (16-bit Brain Floating Point - Google/Ampere Standard):
[ 1 sign bit ] [ 8 exponent bits ] [ 7 mantissa bits ]
Range: Identical to FP32 (~1e-38 to ~3e38) | Precision: ~2-3 decimal digits
Advantage: Retains full FP32 dynamic range, completely eliminating underflow without loss scaling.

INT8 (8-bit Integer):
[ 1 sign bit ] [ 7 magnitude bits ]
Range: -128 to +127 | Scaled via dynamic scale factor: Float ≈ Scale * INT8

INT4 (4-bit Integer):
[ 4 bits per weight ] (Packed: 2 weights per byte)
Range: -8 to +7 | Typically grouped in blocks of 64 or 128 with block scales (AWQ/GPTQ).
```

#### 2. Why BF16 Replaced FP16 in Modern LLM Engineering
In traditional deep learning, FP16 was used for mixed-precision training. However, FP16 has only 5 exponent bits, maxing out at `65,504`. In Transformer training, gradient norms frequently spike beyond 65,000, causing numerical overflow (`NaN`), or drop below `6e-5`, underflowing to zero. FP16 required brittle "loss scaling" heuristics. BF16 dedicates 8 bits to the exponent (matching FP32), guaranteeing that gradients never overflow or underflow, making it the universal default on modern hardware (NVIDIA A100/H100, TPU v4+).

---

### 5. Internal Mechanics: The Exact VRAM Breakdown

#### Inference Memory Footprint Equation
`VRAM_Inference = (Parameters * Bytes_per_param) + KV_Cache + Activation_Buffer + Runtime_Overhead`

1. **Static Weights:**
   - FP16 / BF16: `Params * 2 bytes`
   - INT8: `Params * 1 byte`
   - INT4: `Params * 0.5 bytes`
2. **KV-Cache (Per Concurrent Request):**
   `KV_Cache_bytes = 2 * n_layers * n_heads_kv * d_head * context_len * bytes_per_element`
   - For Llama-3-8B (32 layers, 8 KV heads, `d_head=128`, FP16):
     `2 * 32 * 8 * 128 * 4096 * 2 bytes ≈ 536 MB` per concurrent active sequence.
     At 20 concurrent users, the KV cache requires **10.7 GB** of VRAM.

#### Training Memory Footprint Equation (The 16-Byte AdamW Math)
Why does AdamW require 16 bytes per parameter?

```text
Memory Component              Precision      Bytes / Param    8B Model Size
-----------------------------------------------------------------------------
1. Model Base Weights         FP16 / BF16    2 bytes          16 GB
2. Gradients                  FP16 / BF16    2 bytes          16 GB
3. AdamW Master Weights       FP32           4 bytes          32 GB
4. AdamW First Momentum (m)   FP32           4 bytes          32 GB
5. AdamW Second Variance (v)  FP32           4 bytes          32 GB
-----------------------------------------------------------------------------
Total Static State Memory:                   16 bytes         128 GB
```

- **Why Master Weights in FP32?** Gradients multiplied by learning rate (`η * g`) are tiny numbers (e.g., `1e-5 * 0.001 = 1e-8`). Adding `1e-8` to an FP16 weight (which only has 10 bits of precision) results in arithmetic truncation—the update rounds to zero. AdamW maintains an FP32 copy of weights to accumulate small updates accurately, casting back to BF16 for forward/backward passes.
- **Why Momentum and Variance in FP32?** Running averages of gradients (`m_t = β1 * m_{t-1} + (1-β1) * g`) and squared gradients (`v_t = β2 * v_{t-1} + (1-β2) * g^2`) accumulate variance over millions of steps. FP16 precision causes severe rounding errors and loss divergence.

#### Activation Memory: Forward Activations
In addition to the 16 bytes of static parameter state, the forward pass must store intermediate activations for every layer to compute gradients during backpropagation:
`Activations ≈ Sequence_Length * Batch_Size * Hidden_Dim * Num_Layers * (10 to 14 bytes)`
Using **Activation Checkpointing (Gradient Checkpointing)**, we discard intermediate activations during the forward pass and recompute them on-the-fly during backpropagation. This trades a 30% increase in compute FLOPs for a **75% reduction in activation memory**.

---

### 6. Memory Layout Diagram

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart LR
    subgraph InferenceGPU ["💾 Inference Memory Allocation (e.g., 24 GB GPU)"]
        direction TB
        IW["🧠 Model Weights (FP16)<br/>8B * 2 bytes = 16 GB"]
        IKV["💾 KV-Cache Buffer<br/>(Concurrent Users * Context) ≈ 4-6 GB"]
        IACT["⚙️ Temporary Forward Activations<br/>≈ 1-2 GB"]
        ICUDA["⚙️ CUDA Runtime & PyTorch Overhead<br/>≈ 1 GB"]
        IW --> IKV --> IACT --> ICUDA
    end

    subgraph TrainingGPU ["💾 Full Fine-Tuning Memory Allocation (e.g., 2 x 80 GB A100s)"]
        direction TB
        TW["⚙️ Weights (BF16): 16 GB"]
        TG["⚙️ Gradients (BF16): 16 GB"]
        TM["⚙️ Master Weights (FP32): 32 GB"]
        TOPT1["⚙️ Momentum m_t (FP32): 32 GB"]
        TOPT2["⚙️ Variance v_t (FP32): 32 GB"]
        TACT["✅ Backward Pass Activations: 20-30 GB"]
        TW --> TG --> TM --> TOPT1 --> TOPT2 --> TACT
    end

    InferenceGPU ~~~ TrainingGPU

    style InferenceGPU fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style TrainingGPU fill:#fff3e0,stroke:#e65100,color:#bf360c
```

---

### 7. Concrete Worked Calculation (8B vs. 70B Hardware Sizing)

#### Scenario: Sizing Enterprise Cloud Infrastructure

| Model Size | Precision Format | Bytes / Param | Static Weight Memory | Minimum Recommended Production Hardware |
|---|---|---|---|---|
| **Llama-3-8B** | FP16 / BF16 | 2.0 | `8.0 * 2 = 16.0 GB` | 1x NVIDIA A10G (24 GB) or 1x RTX 4090 (24 GB) |
| **Llama-3-8B** | INT8 | 1.0 | `8.0 * 1 = 8.0 GB` | 1x NVIDIA T4 (16 GB) or 1x A10G (24 GB) |
| **Llama-3-8B** | INT4 (AWQ/GPTQ) | 0.5 | `8.0 * 0.5 = 4.0 GB` | 1x Edge GPU (Apple M-series or 8 GB VRAM) |
| **Llama-3-70B** | FP16 / BF16 | 2.0 | `70.0 * 2 = 140.0 GB` | 2x NVIDIA A100 (80 GB) or 4x A10G (24 GB) |
| **Llama-3-70B** | INT8 | 1.0 | `70.0 * 1 = 70.0 GB` | 1x NVIDIA A100 (80 GB) |
| **Llama-3-70B** | INT4 (AWQ/GPTQ) | 0.5 | `70.0 * 0.5 = 35.0 GB` | 1x NVIDIA A6000 (48 GB) or 1x A100 (40/80 GB) |

#### Full Training Calculation for Llama-3-8B:
- Static Optimizer State: `8B * 16 bytes = 128 GB`
- Activation Memory (Batch Size 4, Sequence Length 4096, with Gradient Checkpointing): `~18 GB`
- Total Training VRAM required: `128 GB + 18 GB ≈ 146 GB`
- **Infrastructure required:** Minimum 2x NVIDIA A100 (80 GB) running FSDP (Fully Sharded Data Parallel) or DeepSpeed ZeRO-3.

---

### 8. Alternatives & Adaptation Trade-offs

| Strategy | Trainable Parameters | GPU VRAM Required (8B Model) | Training Latency Factor | Serving Overhead |
|---|---|---|---|---|
| **Full Fine-Tuning** | 100% (8.0 Billion) | **~146 GB** (2x 80 GB A100) | 1.0x (Baseline) | Zero added latency; weights are native. |
| **LoRA (r=16, FP16)** | ~0.1% (16 Million) | **~22 GB** (1x 24 GB GPU) | 0.8x (Fewer backprop gradients) | Zero latency if folded (`W + ΔW`); minor latency if routed. |
| **QLoRA (4-bit Base + LoRA)** | ~0.1% (16 Million) | **~10 GB** (1x 16 GB GPU) | 1.3x (De-quantization compute overhead) | Requires 4-bit runtime or folding into FP16. |
| **Prompt Tuning / Soft Prompts** | ~0.001% (50k tokens) | **~18 GB** (1x 24 GB GPU) | 0.5x | Consumes context token budget. |

---

### 9. Common Misconceptions

#### Misconception 1: "A 70B parameter model requires 70 GB of VRAM."
- **❌ Inaccurate Candidate Statement:** *"To run Llama-70B, you need a 70 GB GPU because it has 70 billion parameters."*
- **⚠️ Why It Is Technically Inaccurate:** Parameters are not bytes; parameters are numerical counts. The byte requirement is determined by precision. In default FP16, each parameter requires 2 bytes, meaning 70B parameters occupy **140 GB** of VRAM, completely exceeding a single 80 GB GPU.
- **✅ Technically Rigorous Delivery:** *"A 70B parameter model requires 140 GB of VRAM in FP16 (2 bytes per parameter) for the weights alone. Under INT4 quantization (0.5 bytes per parameter), it requires approximately 35 GB of weight memory, which fits onto a single 48 GB or 80 GB GPU with sufficient headroom for KV-cache allocation."*

#### Misconception 2: "Quantizing a model from FP16 to INT4 cuts serving latency by 4x."
- **❌ Inaccurate Candidate Statement:** *"INT4 makes the model 4 times smaller, so token generation is 4 times faster."*
- **⚠️ Why It Is Technically Inaccurate:** Quantization reduces **memory footprint and memory bandwidth pressure**, not arithmetic clock speed. During the autoregressive generation phase (token-by-token), LLMs are memory-bandwidth bound, so smaller weights yield 1.5x–2.5x speedups because fewer bytes are transferred from DRAM to SRAM. However, during the prompt prefill phase, computation is compute-bound, and dequantizing INT4 weights back to FP16 in registers to execute Tensor Core operations can introduce computational overhead, resulting in little to no speedup.
- **✅ Technically Rigorous Delivery:** *"Quantization primarily addresses memory bandwidth and VRAM capacity constraints. In the memory-bandwidth-bound decode phase, INT4 yields roughly a 2x throughput gain by reducing DRAM memory transfers. However, in the compute-bound prefill phase, dequantization overhead can offset gains, resulting in non-linear latency improvements."*

---

### 10. Failure Modes & Debugging Approach

#### 1. Underflow and NaN Loss Divergence in FP16 Training
- **Symptom:** Loss drops smoothly for 500 steps, then suddenly spikes to `NaN` (Not a Number), permanently corrupting checkpoint weights.
- **Root Cause:** A gradient norm exceeded 65,504, causing standard FP16 overflow into `+Inf`. In backpropagation, `Inf * 0 = NaN`, which propagates through matrix multiplications to every weight in the network.
- **Diagnostic Trace:** Monitor max gradient norms per layer using PyTorch hooks. If `max(|grad|) >= 65500`, FP16 exponent saturation has occurred.
- **Production Fix:** Immediately migrate the training pipeline to **Bfloat16 (BF16)**. If hardware lacks native BF16 (e.g., Turing T4 GPUs), implement dynamic gradient clipping (`torch.nn.utils.clip_grad_norm_`) and loss scaling with a conservative scale factor.

#### 2. GPU OOM on Extended Context Request
- **Symptom:** Inference server runs steadily at 80% memory utilization, then crashes abruptly with `CUDA out of memory` when a user submits a 16k token prompt.
- **Root Cause:** The KV cache for standard multi-head attention grows linearly with sequence length. Without pre-allocated memory paging, PyTorch attempts to allocate a contiguous block of DRAM for the expanded KV cache, fails due to memory fragmentation, and aborts the process.
- **Production Fix:** Deploy an inference serving engine with **PagedAttention (vLLM)**. PagedAttention treats the KV cache like virtual memory pages in an operating system, allocating physical memory non-contiguously in fixed block sizes (e.g., 16 tokens per block), eliminating memory fragmentation and reducing KV-cache waste from 60% to near 0%.

---

### 11. Security and Production Considerations

#### 1. Cross-Tenant Memory Residuals (Cold Boot Bleed)
- **Security Vulnerability:** When multiple enterprise tenants share an unmanaged multi-GPU worker, GPU memory buffers that are freed without zeroization (`cudaFree`) can retain residual floating-point representations of previous prompts and KV-cache blocks. If a subsequent worker allocates the uninitialized buffer, malicious code could inspect memory.
- **Mitigation:** In multi-tenant infrastructure, ensure container isolation (NVIDIA MIG - Multi-Instance GPU) or enforce deterministic zero-initialization (`torch.cuda.empty_cache()` followed by memory wiping) between tenant task boundaries.

#### 2. Hardware Thermal Throttling & Power Capping
- **Production Reality:** Heavy matrix multiplication (GEMM) pushes GPU Power Delivery Units to maximum TDP (e.g., 700W on an H100). When cluster ambient temperatures spike, GPUs automatically throttle clock frequencies from 1.8 GHz down to 1.1 GHz, causing sudden 40% drops in token generation throughput (TPOT). Platform monitoring must correlate latency regressions with GPU hardware telemetry (`nvidia-smi dmon`).

---

### 12. Evaluation Criteria and Relevant Metrics

| Metric | Target Threshold | Measuring Tool | Operational Significance |
|---|---|---|---|
| **Weight VRAM Footprint** | `< 75%` of GPU total | `nvidia-smi` / PyNVML | Leaves 25% safety buffer for KV-cache and peak activations. |
| **Model Perplexity (PPL) Degradation** | `< 0.15 PPL` increase | LM-Evaluation-Harness | Quantifies reasoning quality loss post-quantization (FP16 vs INT4). |
| **KV-Cache Memory Waste** | `< 4%` unmapped memory | vLLM Engine Telemetry | Proves PagedAttention memory virtualization efficiency. |
| **GPU Memory Bandwidth Utilization (MBU)**| `> 65%` during decode | NVIDIA Nsight Systems | Measures whether serving engine is memory-bandwidth saturated. |

---

### 13. Progressively Harder Follow-Up Questions

#### Question 1 (Precision): *"Why can't we simply train directly in INT8 or INT4 using standard backpropagation?"*
- **Interviewer's Focus:** Understanding gradient magnitude resolution and arithmetic precision limits.
- **Model Answer:** *"During backpropagation, gradients are computed by multiplying activations by downstream error signals and a learning rate (e.g., `1e-4`). These gradient updates are frequently smaller than `1e-6`. An 8-bit integer with 256 discrete levels or a 4-bit integer with 16 discrete levels lacks the granular resolution to represent small gradient steps; the updates round to zero, completely halting weight updates. Quantization works effectively for inference because activations and weights are already stable, but training requires continuous numerical representation to accumulate small gradient vectors."*
- **Scoring Rubric:**
  - *No Hire:* Says "INT8 is too small" without explaining gradient magnitude.
  - *Strong Hire:* Explains that gradient updates (`η * g`) are orders of magnitude smaller than quantized step intervals, causing updates to round to zero.

#### Question 2 (Architecture): *"Explain the difference between compute-bound and memory-bandwidth-bound regimes in LLM inference. Which phase of generation is bound by which?"*
- **Interviewer's Focus:** Deconstructing Prefill vs. Decode execution physics.
- **Model Answer:** *"The LLM inference lifecycle consists of two distinct phases:
1. **Prompt Prefill Phase:** The model processes all input tokens in parallel. A large matrix of shape `[N, d]` is multiplied by weight matrices `[d, d]`. The arithmetic intensity (FLOPs per byte transferred) is high, saturating GPU Tensor Cores. Prefill is **compute-bound**.
2. **Autoregressive Decode Phase:** The model generates tokens one by one. For every single token generated, the model must read all 70 billion parameters from high-bandwidth GPU memory (HBM) into on-chip cache just to perform vector-matrix multiplication for that single token. Arithmetic intensity is extremely low (~1 FLOP per byte). Decode is **memory-bandwidth-bound**. This is why token generation speed (TPOT) is determined by GPU memory bandwidth (e.g., 2 TB/s on A100 vs. 3.35 TB/s on H100) rather than peak TFLOPs."*
- **Scoring Rubric:**
  - *No Hire:* Treats inference as a single homogeneous execution step.
  - *Strong Hire:* Clearly separates Prefill (compute-bound, parallel) from Decode (memory-bound, sequential, memory bandwidth dependent).

#### Question 3 (Optimization): *"How does DeepSpeed ZeRO-3 differ from ZeRO-1 and ZeRO-2 in how it shards memory across multiple GPUs?"*
- **Interviewer's Focus:** Distributed training memory management and sharding strategies.
- **Model Answer:** *"The Zero Redundancy Optimizer (ZeRO) eliminates memory redundancy across data-parallel GPUs by sharding training state:
- **ZeRO-1:** Shards only the **Optimizer States** across GPUs (saving 4x memory with zero extra communication).
- **ZeRO-2:** Shards both the **Optimizer States and Gradients** (saving another 2x memory).
- **ZeRO-3:** Shards **Optimizer States, Gradients, and Model Parameters**. During the forward pass, each layer's weights are gathered dynamically via all-gather communication just before computation and discarded immediately after. This allows training models far larger than any single GPU's VRAM (e.g., training a 70B model across eight 24 GB GPUs), trading inter-GPU network bandwidth for linear memory scaling."*
- **Scoring Rubric:**
  - *No Hire:* Vaguely describes "model parallelism" without distinguishing optimizer vs. gradient vs. parameter sharding.
  - *Strong Hire:* Precisely itemizes the three tiers: ZeRO-1 (Optimizer), ZeRO-2 (+Gradients), ZeRO-3 (+Parameters with dynamic all-gather).

#### Question 4 (Hardware Math): *"Given an NVIDIA A100 GPU with 80 GB VRAM and 2.0 TB/s memory bandwidth, what is the theoretical maximum tokens per second achievable for a single user generating from an unquantized Llama-70B model?"*
- **Interviewer's Focus:** First-principles latency calculation based on memory bandwidth physics.
- **Model Answer:** *"In the autoregressive decode phase for a single user, generating one token requires reading all model weights from HBM to on-chip SRAM once.
- Llama-70B in FP16 weighs: `70B * 2 bytes = 140 GB`.
- But an A100 has only 80 GB VRAM, so the model must be sharded across **two A100 GPUs** via Tensor Parallelism.
- Two A100 GPUs provide an aggregate memory bandwidth of: `2 * 2.0 TB/s = 4.0 TB/s = 4,000 GB/s`.
- Time to load 140 GB from memory once: `140 GB / 4,000 GB/s = 0.035 seconds = 35 ms per token`.
- Maximum theoretical generation throughput: `1 / 0.035 s ≈ 28.5 tokens per second`.
- In practice, adding communication overhead (All-Reduce across NVLink) and KV-cache loading reduces this to ~20–24 tokens per second."*
- **Scoring Rubric:**
  - *No Hire:* Uses TFLOPs to compute token generation speed.
  - *Strong Hire:* Accurately identifies that weight transfer time (`Weights_size / Memory_bandwidth`) dictates single-user generation speed and produces the correct mathematical derivation (~28 tokens/sec).

#### Question 5 (Staff Architecture): *"When designing an enterprise serving tier, when should you choose Tensor Parallelism over Pipeline Parallelism?"*
- **Interviewer's Focus:** Distributed inference architecture trade-offs.
- **Model Answer:** *"Tensor Parallelism (TP) splits individual weight matrices across GPUs within the same server (e.g., across NVLink at 600–900 GB/s). It reduces latency for individual requests because every layer computes in parallel across GPUs. However, it requires ultra-high-bandwidth interconnects (NVLink); running TP across different servers over standard Ethernet or PCIe causes communication stalls.
Pipeline Parallelism (PP) splits model layers sequentially across GPUs or servers (e.g., Layers 1–16 on Node 1, Layers 17–32 on Node 2). Communication occurs only at layer boundaries, requiring far less bandwidth, making it suitable across nodes. However, PP introduces 'pipeline bubbles' (idle GPU time waiting for activations) unless requests are heavily batched.
Therefore, for low-latency interactive serving (sub-1 second SLAs), use **Tensor Parallelism within a single multi-GPU node**. For high-throughput batch processing across multiple servers where latency is secondary to total volume, use **Pipeline Parallelism combined with Data Parallelism**."*
- **Scoring Rubric:**
  - *No Hire:* Treats TP and PP as interchangeable distributed options.
  - *Strong Hire:* Compares communication frequency (every layer for TP vs. layer boundaries for PP), identifies NVLink vs. network bottlenecks, and links TP to low latency and PP to high-throughput batching.

---

### 14. Practical Exercise (Pure Python Memory Calculator)

#### Problem Scenario
Write a standalone Python utility that calculates:
1. Static weight memory across FP32, FP16/BF16, INT8, and INT4.
2. Training memory requirements for Full Fine-Tuning (AdamW 16-byte math) vs. LoRA vs. QLoRA.
3. KV-Cache memory consumption given batch size, context length, and attention head architecture.

#### Reference Implementation (Pure Python Standard Library)

```python
def calculate_model_memory(
    num_params_billions: float,
    context_length: int = 4096,
    batch_size: int = 4,
    num_layers: int = 32,
    num_kv_heads: int = 8,
    head_dim: int = 128
) -> dict:
    """
    Calculates exact GPU memory requirements for Inference and Training.
    Zero external dependencies (pure Python).
    """
    params = num_params_billions * 1e9
    
    # 1. Static Weights Memory (Inference)
    weights_fp32_gb = (params * 4) / (1024**3)
    weights_fp16_gb = (params * 2) / (1024**3)
    weights_int8_gb = (params * 1) / (1024**3)
    weights_int4_gb = (params * 0.5) / (1024**3)
    
    # 2. KV-Cache Memory (Inference)
    # Formula: 2 * num_layers * num_kv_heads * head_dim * context_len * bytes_per_elem (FP16) * batch_size
    kv_cache_bytes = 2 * num_layers * num_kv_heads * head_dim * context_length * 2 * batch_size
    kv_cache_gb = kv_cache_bytes / (1024**3)
    
    # 3. Training Memory: Full Fine-Tuning (AdamW 16-byte rule)
    # Weights (2) + Gradients (2) + Master Weights (4) + Momentum (4) + Variance (4) = 16 bytes/param
    train_static_adamw_gb = (params * 16) / (1024**3)
    # Activations estimate with gradient checkpointing ≈ 20% of static state
    train_total_full_gb = train_static_adamw_gb * 1.20
    
    # 4. Training Memory: LoRA (Base weights in FP16 frozen + 0.2% trainable params)
    lora_trainable_params = params * 0.002
    lora_static_gb = weights_fp16_gb + ((lora_trainable_params * 16) / (1024**3))
    lora_total_gb = lora_static_gb * 1.15
    
    # 5. Training Memory: QLoRA (Base weights in INT4 frozen + 0.2% trainable params)
    qlora_static_gb = weights_int4_gb + ((lora_trainable_params * 16) / (1024**3))
    qlora_total_gb = qlora_static_gb * 1.15

    return {
        "params_billions": num_params_billions,
        "weights_fp16_gb": round(weights_fp16_gb, 2),
        "weights_int4_gb": round(weights_int4_gb, 2),
        "kv_cache_batch_gb": round(kv_cache_gb, 2),
        "train_full_adamw_gb": round(train_total_full_gb, 2),
        "train_lora_gb": round(lora_total_gb, 2),
        "train_qlora_gb": round(qlora_total_gb, 2)
    }

if __name__ == "__main__":
    # Test Llama-3-8B sizing
    res_8b = calculate_model_memory(8.0, context_length=4096, batch_size=4, num_layers=32, num_kv_heads=8, head_dim=128)
    print("--- Llama-3-8B Hardware Calculation ---")
    print(f"FP16 Weights: {res_8b['weights_fp16_gb']} GB")
    print(f"INT4 Weights: {res_8b['weights_int4_gb']} GB")
    print(f"KV-Cache (Batch 4, 4k Context): {res_8b['kv_cache_batch_gb']} GB")
    print(f"Full Fine-Tuning (AdamW): {res_8b['train_full_adamw_gb']} GB (Needs 2x 80GB GPUs)")
    print(f"LoRA Fine-Tuning: {res_8b['train_lora_gb']} GB (Fits on 1x 24GB GPU)")
    print(f"QLoRA Fine-Tuning: {res_8b['train_qlora_gb']} GB (Fits on 1x 16GB GPU)")
    
    # Test Llama-3-70B sizing
    res_70b = calculate_model_memory(70.0, context_length=4096, batch_size=4, num_layers=80, num_kv_heads=8, head_dim=128)
    print("\n--- Llama-3-70B Hardware Calculation ---")
    print(f"FP16 Weights: {res_70b['weights_fp16_gb']} GB (Needs 2x 80GB GPUs)")
    print(f"INT4 Weights: {res_70b['weights_int4_gb']} GB (Fits on 1x 48GB GPU)")
```

---

### 15. Rapid-Revision Notes (48-Hour Recall Deck)

- **Rule of Thumb (Inference):**
  - FP16: `Params in Billions * 2 = GB of VRAM` (8B = 16 GB, 70B = 140 GB).
  - INT8: `Params in Billions * 1 = GB of VRAM` (8B = 8 GB, 70B = 70 GB).
  - INT4: `Params in Billions * 0.5 = GB of VRAM` (8B = 4 GB, 70B = 35 GB).
  - Add 20–30% overhead for context KV cache and activations.
- **Rule of Thumb (Training):**
  - Full Fine-Tuning (AdamW): **16 to 18 bytes per parameter**.
  - `8B model * 16 bytes = 128 GB static state + activations ≈ 146 GB` (requires 2x 80 GB GPUs).
- **Why BF16 over FP16?** BF16 has 8 exponent bits (same as FP32), completely eliminating gradient overflow and underflow without requiring loss scaling.
- **Prefill vs. Decode Physics:**
  - Prefill is **compute-bound** (matrix-matrix multiplication, saturated Tensor Cores).
  - Decode is **memory-bandwidth-bound** (matrix-vector multiplication, limited by GB/s DRAM transfer).
- **5 Rapid-Recall Questions:**
  1. *How many bytes per parameter does AdamW require during full training?* -> 16 bytes (2 weights + 2 grads + 4 master weights + 4 momentum + 4 variance).
  2. *Why can't we store the AdamW optimizer state in FP16?* -> Gradient updates are too small (`1e-7`), causing arithmetic underflow and permanent rounding errors.
  3. *What is the memory size of a 70B model in INT4?* -> `70 * 0.5 = 35 GB`.
  4. *What GPU hardware resource dictates token generation latency in single-user decode?* -> High-Bandwidth Memory (HBM) Bandwidth (TB/s), not peak TFLOPs.
  5. *What does Gradient Checkpointing trade?* -> Trades 30% additional compute (recomputing forward pass activations) to reduce activation memory by 75%.
- **Spaced-Revision Intervals:** Review in 24 hours -> 3 days -> 1 week -> night before interview.
