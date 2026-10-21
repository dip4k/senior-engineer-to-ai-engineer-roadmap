# Module 12: Decoding Strategies: Temperature, Top-K & Top-P

- **Track:** Round 2 (Embeddings & LLMs)
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 2.0 hours
- **Prerequisites:** Module 07 (Transformer Foundations), Probability Distributions, Softmax function
- **Authoritative Resources:**
  - *Holtzman et al. (2019)* - [The Curious Case of Neural Text Degeneration (Nucleus Sampling)](https://arxiv.org/abs/1904.09751) - Sections 1–4 (Verified: 2026-10-10)
  - *Willard & Louf (2023)* - [Outlines: Efficient Guided Generation for Large Language Models (Grammar Masking)](https://arxiv.org/abs/2307.09702) (Verified: 2026-10-10)

---

## A. Interview Question

> **"Walk through the end-to-end token generation decoding pipeline from raw output logits to sampled tokens. Explain how Temperature, Top-K, and Top-P (Nucleus) sampling alter the probability distribution mathematically. Why is the statement 'We set Temperature to 0 to eliminate hallucinations' dangerously false, and how do modern enterprise systems enforce 100% deterministic JSON schemas?"**

- **Difficulty Tier:** Senior / Lead
- **Competency Evaluated:** Sampling Dynamics, Probability Calibration, Logit Masking, Grammar-Constrained Decoding, Hallucination Root-Cause Isolation.

---

## B. Short Interview-Ready Answer

### 1. 30-Second Spoken Pitch (The Opening Hook)
> "Decoding converts raw output logits into tokens via Temperature scaling and Top-K/Top-P filtering. Saying 'we set Temperature to 0 to eliminate hallucinations' is dangerously false: Temperature controls **stochastic variation**, not factual correctness. Setting `T = 0` merely gives you a 100% deterministic, repeatable hallucination if the model has faulty parametric memory."

### 2. 60-Second Architectural Deep-Dive (Unpack If Not Interrupted)
> "The logits-to-token pipeline operates in three stages:
> 1. **Temperature (`T`):** Divides logits by scalar `T` before Softmax: `P(w_i) = exp(z_i / T) / sum(exp(z_j / T))`. `T -> 0` collapses to greedy argmax; `T > 1.0` flattens the distribution toward uniform entropy.
> 2. **Top-K Truncation:** Retains only the `K` highest-scoring tokens, establishing a hard candidate limit.
> 3. **Top-P (Nucleus) Sampling:** Dynamically retains the smallest set of tokens whose cumulative probability exceeds `P` (e.g. 0.90), adapting vocabulary size to model confidence.
> 
> To guarantee 100% deterministic, schema-compliant JSON in production, we do not rely on temperature. We use **Grammar-Constrained Decoding (CFG logit masking)**, which dynamically sets logits of invalid transition tokens to `-infinity` at each step."

### 3. Senior Bottom-Line
> "Control token diversity with temperature; enforce deterministic enterprise schemas with grammar logit masking."

---

## C. First-Principles Explanation

### 1. The Logits-to-Token Decoding Pipeline

Every autoregressive generation step follows a strict mathematical pipeline:

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart LR
    L["📊 1. Raw Logits\nz in R^V (~128k dims)"] --> T["⚙️ 2. Temperature\nz_i / T"]
    T --> SM["⚙️ 3. Softmax\nP(w_i) in #91;0, 1#93;"]
    SM --> TK["🔍 4. Top-K Filter\nKeep K highest"]
    TK --> TP["⚙️ 5. Top-P (Nucleus)\nSum <= P"]
    TP --> S["🔤 6. Sampling / Argmax\nEmit Token"]

    style L fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style T fill:#fff3e0,stroke:#e65100,color:#e65100
    style SM fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style TK fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
    style TP fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
    style S fill:#c8e6c9,stroke:#1b5e20,color:#003300
```

---

### 2. Temperature Scaling: Mathematical Mechanics

Logits `z in R^{|V|}` are unnormalized scalar outputs from the final linear projection layer.
The temperature-scaled probability of token `i` is:
`P(w_i) = exp(z_i / T) / sum_{j=1}^{|V|} exp(z_j / T)`

```
LOGIT DISTRIBUTION UNDER TEMPERATURE SHIFTS:
Logits: [Token A: 4.0, Token B: 2.0, Token C: 1.0]

T = 1.0 (Standard Softmax):
├─ Token A: 84.4%
├─ Token B: 11.4%
└─ Token C:  4.2%

T = 0.2 (Low Temperature - Greedy Concentration):
├─ Token A: 99.99%  (Dirac Delta Spike; near-zero variance)
├─ Token B:  0.01%
└─ Token C:  0.00%

T = 5.0 (High Temperature - Flattened Distribution):
├─ Token A: 44.5%
├─ Token B: 30.2%
└─ Token C: 25.3%   (Approaching uniform random noise)
```

#### The Two Extremes:
- **Greedy Decoding (`T -> 0`):**
  `lim_{T -> 0} P(w_i) = 1.0 if z_i = max(z), else 0.0`
  Always picks the argmax token. Zero sampling stochasticity.
- **Uniform Random (`T -> inf`):**
  `lim_{T -> inf} P(w_i) = (1 / |V|)`
  Every word in the 128,000-token dictionary has an equal chance of being selected, outputting complete gibberish.

---

### 3. Top-K vs. Top-P (Nucleus) Sampling

```
┌────────────────────────────────────────────────────────────────────────┐
│                        TOP-K VS. TOP-P SAMPLING                        │
├───────────────────────────────────┬────────────────────────────────────┤
│ TOP-K SAMPLING (Fixed Width)      │ TOP-P SAMPLING (Dynamic Width)     │
├───────────────────────────────────┼────────────────────────────────────┤
│ Keeps fixed K tokens (e.g. K=40). │ Accumulates tokens until sum >= P. │
│                                   │                                    │
│ Fails when distribution is flat:  │ Adapts when distribution is flat:  │
│ May cut off valid synonyms.       │ Expands pool to 200 candidates.    │
│                                   │                                    │
│ Fails when distribution is peaked:│ Adapts when distribution is peaked:│
│ Lets noisy tail tokens into pool. │ Shrinks pool to 1 single token!    │
└───────────────────────────────────┴────────────────────────────────────┘
```

#### Why Top-K Fails When Certainty Is High:
Suppose the prompt is: *"The Eiffel Tower is located in Paris, "*
- The model is 99.8% confident the next word is `France`.
- If `Top-K = 50`, the candidate pool is forced to include 49 improbable tail tokens (e.g. `Texas`, `pasta`, `blue`).
- If sampling stochastically, there is a small mathematical probability of picking an absurd word.

#### Why Top-P (Nucleus) Wins (Holtzman et al., 2019):
- Top-P dynamically adjusts the truncation boundary based on the shape of the probability curve:
  1. Sort tokens descending by probability: `p_1 >= p_2 >= ... >= p_V`.
  2. Find smallest index `k` such that `sum_{i=1}^k p_i >= P` (e.g. `P = 0.90`).
  3. Discard all tokens from `k+1` to `|V|`.
  4. Re-normalize the remaining `k` tokens to sum to 1.0.
- When the model is **confident**, the nucleus shrinks to `k = 1` (only `France`).
- When the model is **uncertain** (e.g., creative story generation), the nucleus naturally expands to `k = 85` plausible candidates.

---

### 4. The Repetition Penalty Trap (Greedy Loops)
When using greedy decoding (`T = 0`), decoders frequently get trapped in **degenerative repetition loops**:
> *"The policy covers damage, damage, damage, damage..."*

#### Why Repetition Loops Happen:
If token `w_t` was selected at step `t`, the presence of `w_t` in the context increases the attention weight for related tokens, which pushes the logit for `w_t` higher at step `t+1`.
- **Remediation: Frequency & Presence Penalties:**
  `z_i' = z_i - (presence\_penalty * 1[c_i > 0] + frequency\_penalty * c_i)`
  Where `c_i` is the number of times token `i` has already appeared in the generated text.

---

### 5. Enforcing Determinism: Constrained Grammar Masking (CFG)

If Temperature=0 does not guarantee valid JSON schemas, what does?
**Constrained Decoding (Grammar Masking)**:

```
TOKEN GENERATION UNDER JSON GRAMMAR MASK:
State: Expecting key string after '{'
Vocabulary: 128,000 tokens

Grammar Engine:
- Only tokens starting with double quote ('"') are valid syntax!
- All 127,900 non-quote tokens are set to -infinity BEFORE Softmax!
- Softmax evaluates ONLY valid quote tokens:
  P(non-quote tokens) = 0.00000%
```

Frameworks like **Outlines** or **vLLM Guided Decoding** compile a JSON schema into a **Deterministic Finite Automaton (DFA)**. At every single token step, the DFA evaluates which tokens in the vocabulary are syntactically valid transitions. All invalid token logits are overwritten with `-inf`.
**Guarantee:** The output is **100% mathematically guaranteed** to adhere to the schema, even at `T = 0.7`!

---

## D. Mental Model & Architecture

### The Metaphor: The Musician and the Music Sheet
- **Logits** are the volume levels of 128,000 piano keys being struck simultaneously.
- **Temperature** is the **Pedal**: pressing the pedal (high `T`) lets all strings resonate and blur together (creative jazz); releasing the pedal (low `T`) isolates only the loudest strike.
- **Top-P (Nucleus)** is a **Noise Gate Filter**: it cuts off all quiet background hiss, allowing through only the primary notes that carry 90% of the acoustic energy.
- **Hallucinations** are **Playing the Wrong Sheet Music**: if you hand a pianist Beethoven when the audience asked for Mozart, playing with zero pedal (`T = 0`) will just make the wrong piece sound crisp, clear, and perfectly articulated!

---

## E. Concrete Enterprise Scenario: Banking Account Triage Bot

### The Scenario
A customer enters a transaction dispute portal:
> **User Query:** *"Why was I charged an overdraft fee on October 3rd when my paycheck cleared on October 2nd?"*

### The "Temperature = 0" Hallucination Incident
A junior engineer sets `temperature = 0.0` and writes the prompt:
*"You are an automated banking bot. State the exact reason for the customer's fee."*
- The bot does not have access to the customer's ledger or RAG context.
- At `T = 0`, the highest-probability next token based on the model's pretraining web data is:
  > *"Your fee was assessed because bank processing holidays delayed ACH direct deposits until October 4th."*
- **The Failure:** October 2nd was a regular Tuesday, not a holiday! The model produced a **100% deterministic, repeatable hallucination**. Every time the user asks the question, the model gives the exact same lie with absolute certainty.
- **The Senior Fix:**
  1. Set up RAG to fetch the customer's actual transaction timestamp log.
  2. Implement a **Grounded System Prompt**: *"If transaction timestamps are not present in the provided context, state that account access is required."*
  3. Deploy **Constrained Decoding** to emit a structured JSON ticket for a human claims adjuster.

---

## F. Trade-offs and Architectural Alternatives

| Decoding Configuration | Output Diversity | Determinism / Repeatability | Latency Overhead | Hallucination Prevention Mechanism | Best Enterprise Use Case |
|---|---|---|---|---|---|
| **Greedy (`T = 0.0`)** | Zero | 100% Identical outputs | None (Argmax is fast) | **None (Deterministically hallucinates)** | Classification, SQL generation, unit tests |
| **Nucleus (`T = 0.7, P = 0.9`)** | High | Low (Stochastic variance) | None | None | Creative writing, open-ended conversational bots |
| **Top-K Alone (`K = 40`)** | Moderate | Low | None | None | Legacy text completion |
| **Constrained Grammar (Outlines / DFA)** | High/Low (Governed by schema) | 100% Valid Syntax | Minor (~2ms DFA mask prep) | **100% Syntactic Compliance** | B2B JSON API integrations, Tool/Function Calling |

---

## G. Senior-Engineer Perspective: Architecture, Seeding & Observability

### 1. The Seed Invariant in Testing
- In modern LLM APIs (OpenAI, Anthropic, vLLM), setting `temperature = 0.0` is **still not 100% bitwise deterministic** across different hardware runs due to non-associative floating-point addition in batched CUDA kernels.
- **Senior Testing Standard:** When building regression test suites for CI/CD, set:
  - `temperature = 0.0`
  - `seed = 42` (System fingerprint pinning)
  - Assert on semantic equivalence or JSON key structure, never on exact byte-for-byte string equality.

### 2. The Order of Operations: Top-K vs. Top-P
If an engineer specifies both `top_k = 50` and `top_p = 0.90`, which filter is applied first?
- **Standard Convention:** **Top-K is evaluated first, Top-P is evaluated second**.
- The vocabulary is first pruned to the top 50 highest logits (Top-K).
- Then, the Top-P cumulative sum is computed over those 50 surviving candidates.
- *Best Practice:* Avoid tuning both simultaneously; setting `top_p = 0.90` and `top_k = 0` (unbounded) is generally optimal for natural dialogue.

---

## H. Common Interview Follow-ups

### Follow-up 1: "Why is temperature scaling applied before the Softmax function rather than after?"
- **Interviewer's Goal:** Probing mathematical understanding of probability distributions.
- **Candidate Delivery:**
  > "Softmax converts real numbers into a normalized probability distribution where `sum p_i = 1`.
  > If you divide probabilities by `T` *after* Softmax, `sum (p_i / T) = 1/T != 1`, which breaks the mathematical axiom of a probability distribution.
  > Dividing logits `z_i` by `T` *before* the exponential inside Softmax scales the exponent: `exp(z_i / T)`. This alters the steepness of the curve while the denominator `sum exp(z_j / T)` guarantees that output probabilities strictly sum to 1.0."

### Follow-up 2: "How does beam search differ from greedy decoding, and why is beam search rarely used in modern conversational LLMs?"
- **Interviewer's Goal:** Testing understanding of search space exploration algorithms.
- **Candidate Delivery:**
  > "Greedy decoding selects the single best token at step `t` (`O(1)` breadth).
  > Beam Search tracks the top `B` most probable candidate sequences (beams) concurrently, pruning candidates at each step based on cumulative sequence probability.
  > While Beam Search is standard in machine translation (BLEU optimization), it is rarely used in conversational LLMs because:
  > 1. It increases compute and VRAM by a factor of `B` (e.g. 4x–8x slower).
  > 2. Research proves that maximizing joint sequence probability leads to repetitive, unnatural, and robotic prose in open-ended generation."

### Follow-up 3: "What is Logit Bias and how is it used in production systems?"
- **Interviewer's Goal:** Testing programmatic control over LLM token emission.
- **Candidate Delivery:**
  > "Logit bias allows an engineer to add an arbitrary scalar offset to specific token IDs prior to Softmax: `z_target' = z_target + bias`.
  > - Setting a bias of `+100` guarantees that token will be selected (used for forcing specific start tokens).
  > - Setting a bias of `-100` completely bans that token from being emitted (used for strict profanity filtering or suppressing specific words).
  > In enterprise classification, we use logit bias to restrict model output to valid class tokens (e.g. only 'YES' or 'NO')."

### Follow-up 4: "Why does speculative decoding accelerate token generation, and how does it verify accepted tokens?"
- **Interviewer's Goal:** Testing state-of-the-art inference acceleration techniques.
- **Candidate Delivery:**
  > "Autoregressive generation is memory-bandwidth bound: emitting 1 token requires loading all 70B weights from VRAM to compute cores.
  > Speculative Decoding uses a small, fast draft model (e.g. 1B) to generate a draft sequence of `K` tokens in parallel.
  > The large target model (70B) then runs a **single batched forward pass** to evaluate all `K` draft tokens concurrently.
  > Tokens that pass the target model's acceptance criterion are kept; the first rejected token is resampled. This achieves 2x–3x throughput speedups with zero change to the output probability distribution."

### Follow-up 5: "How does Min-P sampling differ from Top-P sampling?"
- **Interviewer's Goal:** Testing awareness of modern alternative sampling strategies.
- **Candidate Delivery:**
  > "Top-P truncates based on cumulative probability mass (`sum p >= P`).
  > **Min-P** (released in 2024) truncates based on a relative threshold scaled to the top token's probability:
  > `Threshold = p_max * p_base` (e.g. `p_base = 0.05`).
  > Any token whose probability is less than 5% of the most likely token is pruned.
  > When the model is uncertain and `p_max = 0.10`, any token with `p >= 0.005` is kept (wide creative pool). When `p_max = 0.90`, any token with `p < 0.045` is pruned. Min-P dynamically prevents low-quality noise far better than static Top-P."

---

## I. Common Mistakes and Misconceptions

### 1. The "Zero Temperature = Zero Hallucinations" Delusion
- ❌ **Inaccurate Candidate Statement:** *"We eliminated all hallucinations by setting temperature to 0 in our production API."*
- ⚠️ **Why It Is Inaccurate:** Temperature=0 simply enforces greedy selection of the highest-probability token. If the model does not possess the factual evidence, it will generate a confident, deterministic hallucination.
- ✅ **Technically Rigorous Delivery:** *"Temperature controls stochastic variance. Eliminating hallucinations requires retrieval grounding (RAG), strict prompt constraints, and verification guardrails."*

### 2. High Temperature Causes Syntax Errors in Code
- ❌ **Inaccurate Candidate Statement:** *"High temperature makes the model forget Python syntax."*
- ⚠️ **Why It Is Inaccurate:** Temperature does not make the model 'forget' grammar rules; it broadens sampling into the long tail of the probability distribution. At high temperature, the model samples rare tokens that violate grammatical syntax.
- ✅ **Technically Rigorous Delivery:** *"High temperature samples from lower-probability tails. To maintain valid syntax while encouraging diverse logic, we enforce a Context-Free Grammar mask rather than lowering temperature."*

### 3. Confusing Top-P with Top-K
- ❌ **Inaccurate Candidate Statement:** *"Top-P = 0.9 means the model picks from the top 9 tokens."*
- ⚠️ **Why It Is Inaccurate:** Top-K picks from a fixed number of `K` tokens. Top-P picks from a dynamic set of tokens whose cumulative probability sum reaches `P` (90%).
- ✅ **Technically Rigorous Delivery:** *"Top-K is fixed cardinality; Top-P is dynamic cumulative probability mass."*

---

## J. Practical Exercise: Complete Decoding Engine from Scratch

### Scenario
Implement a Python function `decode_next_token(logits, temperature=1.0, top_k=0, top_p=1.0)` that:
1. Scales logits by temperature.
2. Applies Top-K truncation.
3. Applies Top-P (Nucleus) cumulative filtering.
4. Computes final Softmax probabilities and returns the sampled token index.

---

### Benchmark Solution

```python
import math
import random
from typing import List

def softmax(logits: List[float]) -> List[float]:
    """Computes numerically stable softmax over a list of float logits."""
    max_val = max(logits)
    exps = [math.exp(x - max_val) for x in logits]
    sum_exps = sum(exps)
    return [e / sum_exps for e in exps]

def decode_next_token(
    logits: List[float],
    temperature: float = 1.0,
    top_k: int = 0,
    top_p: float = 1.0
) -> int:
    """
    Executes the full decoding pipeline: Temperature -> Top-K -> Top-P -> Softmax -> Sample.
    Implemented in pure Python standard library for zero-dependency execution in CoderPad.
    """
    # 1. Temperature Scaling
    if temperature <= 0.0:
        # Greedy Argmax
        return max(range(len(logits)), key=lambda i: logits[i])
    
    scaled_logits = [x / temperature for x in logits]

    # 2. Top-K Truncation
    if 0 < top_k < len(scaled_logits):
        sorted_indices = sorted(range(len(scaled_logits)), key=lambda i: scaled_logits[i], reverse=True)
        top_k_threshold = scaled_logits[sorted_indices[top_k - 1]]
        scaled_logits = [val if val >= top_k_threshold else -1e9 for val in scaled_logits]

    # 3. Softmax
    probs = softmax(scaled_logits)

    # 4. Top-P (Nucleus) Truncation
    if top_p < 1.0:
        sorted_indices = sorted(range(len(probs)), key=lambda i: probs[i], reverse=True)
        cumulative = 0.0
        keep_indices = set()
        for idx in sorted_indices:
            keep_indices.add(idx)
            cumulative += probs[idx]
            if cumulative >= top_p:
                break
        
        filtered_probs = [probs[i] if i in keep_indices else 0.0 for i in range(len(probs))]
        sum_filtered = sum(filtered_probs)
        if sum_filtered > 0:
            probs = [p / sum_filtered for p in filtered_probs]
        else:
            probs = softmax(scaled_logits)

    # 5. Categorical Sampling
    return random.choices(range(len(probs)), weights=probs, k=1)[0]

# Verification Run
if __name__ == "__main__":
    random.seed(42)
    # Simulated vocabulary of 5 tokens
    # Token 0 is dominant; Token 4 is distant noise
    test_logits = [5.0, 3.0, 2.0, 0.5, -2.0]

    # Test 1: Greedy Decoding (Temp = 0.0) -> MUST pick token 0
    greedy_token = decode_next_token(test_logits, temperature=0.0)
    print(f"Greedy Pick (T=0.0): Token {greedy_token}")
    assert greedy_token == 0, "Greedy must pick argmax (Token 0)!"

    # Test 2: Top-P Truncation (top_p = 0.80) -> Prunes tail tokens
    samples = [decode_next_token(test_logits, temperature=1.0, top_p=0.80) for _ in range(500)]
    unique_tokens_sampled = set(samples)
    print(f"Tokens sampled under Top-P=0.80: {unique_tokens_sampled}")
    # Low-probability tokens 3 and 4 should NEVER be sampled under Top-P=0.80
    assert 4 not in unique_tokens_sampled, "Token 4 should be pruned by Top-P!"
    print("\n[SUCCESS] Decoding pipeline and truncation invariants verified.")
```

---

### Challenge 2: Grammar-Constrained Decoding / JSON FSM Token Masker (CoderPad Live Coding)

#### The CoderPad Interview Challenge
In a live technical screening, you are given a blank editor and asked:
> *"Implement a Deterministic Finite Automaton (FSM) Token Masker that guarantees 100% syntactically valid JSON object generation. Given a vocabulary of token strings and an incoming state, compute a boolean logit mask that sets all invalid syntax transitions to negative infinity (`-inf`) so the model cannot emit illegal JSON tokens. Then demonstrate that the decoding loop strictly produces valid JSON."*

#### Algorithmic Complexity Constraints:
- **Time Complexity:** `O(V)` per token emission where `V = len(vocabulary)`.
- **Space Complexity:** `O(V)` for the boolean logit mask.

#### Benchmark Solution & Verification Test Harness:

```python
import enum
import math
import random
import json
from typing import List, Set, Dict

class JSONState(enum.Enum):
    EXPECT_OPEN_BRACE = 1
    EXPECT_KEY_OPEN_QUOTE = 2
    IN_KEY_LITERAL = 3
    EXPECT_KEY_CLOSE_QUOTE = 4
    EXPECT_COLON = 5
    EXPECT_VALUE = 6
    IN_STR_VAL = 7
    EXPECT_VAL_CLOSE_QUOTE = 8
    EXPECT_COMMA_OR_CLOSE = 9
    TERMINATED = 10

class GrammarConstrainedDecoder:
    """
    Finite State Machine (FSM) for constraining token generation to valid JSON:
    {"key": "value"} or {"key": 25}
    Implemented in pure Python standard library for CoderPad environments.
    """
    def __init__(self, vocab: List[str]):
        self.vocab = vocab
        self.token_to_id = {tok: idx for idx, tok in enumerate(vocab)}

    def get_valid_tokens_for_state(self, state: JSONState) -> Set[str]:
        if state == JSONState.EXPECT_OPEN_BRACE:
            return {"{"}
        elif state == JSONState.EXPECT_KEY_OPEN_QUOTE:
            return {'"'}
        elif state == JSONState.IN_KEY_LITERAL:
            return {"name", "age", "status"}
        elif state == JSONState.EXPECT_KEY_CLOSE_QUOTE:
            return {'"'}
        elif state == JSONState.EXPECT_COLON:
            return {":"}
        elif state == JSONState.EXPECT_VALUE:
            return {'"', "25"}
        elif state == JSONState.IN_STR_VAL:
            return {"active", "pending"}
        elif state == JSONState.EXPECT_VAL_CLOSE_QUOTE:
            return {'"'}
        elif state == JSONState.EXPECT_COMMA_OR_CLOSE:
            return {",", "}"}
        elif state == JSONState.TERMINATED:
            return set()
        return set()

    def transition_state(self, state: JSONState, token: str) -> JSONState:
        if state == JSONState.EXPECT_OPEN_BRACE and token == "{":
            return JSONState.EXPECT_KEY_OPEN_QUOTE
        elif state == JSONState.EXPECT_KEY_OPEN_QUOTE and token == '"':
            return JSONState.IN_KEY_LITERAL
        elif state == JSONState.IN_KEY_LITERAL:
            return JSONState.EXPECT_KEY_CLOSE_QUOTE
        elif state == JSONState.EXPECT_KEY_CLOSE_QUOTE and token == '"':
            return JSONState.EXPECT_COLON
        elif state == JSONState.EXPECT_COLON and token == ":":
            return JSONState.EXPECT_VALUE
        elif state == JSONState.EXPECT_VALUE:
            if token == '"':
                return JSONState.IN_STR_VAL
            elif token == "25":
                return JSONState.EXPECT_COMMA_OR_CLOSE
        elif state == JSONState.IN_STR_VAL:
            return JSONState.EXPECT_VAL_CLOSE_QUOTE
        elif state == JSONState.EXPECT_VAL_CLOSE_QUOTE and token == '"':
            return JSONState.EXPECT_COMMA_OR_CLOSE
        elif state == JSONState.EXPECT_COMMA_OR_CLOSE:
            if token == ",":
                return JSONState.EXPECT_KEY_OPEN_QUOTE
            elif token == "}":
                return JSONState.TERMINATED
        return state

    def apply_grammar_mask(self, raw_logits: List[float], state: JSONState) -> List[float]:
        """
        Forces all invalid token transitions to -infinity before Softmax.
        """
        valid_tokens = self.get_valid_tokens_for_state(state)
        masked_logits = [-math.inf] * len(raw_logits)
        for tok in valid_tokens:
            if tok in self.token_to_id:
                tok_id = self.token_to_id[tok]
                masked_logits[tok_id] = raw_logits[tok_id]
        return masked_logits

# Verification Run
if __name__ == "__main__":
    vocab = ["{", "}", ":", ",", '"', "name", "age", "status", "active", "pending", "25", "INVALID", "RANDOM"]
    decoder = GrammarConstrainedDecoder(vocab)

    state = JSONState.EXPECT_OPEN_BRACE
    emitted_tokens = []

    for step in range(25):
        if state == JSONState.TERMINATED:
            break
        # Mock raw logits with uniform noise
        raw_logits = [random.uniform(-1.0, 1.0) for _ in range(len(vocab))]

        # Prioritize closing brace after first complete key-value pair to bound generation
        if state == JSONState.EXPECT_COMMA_OR_CLOSE and step >= 7:
            raw_logits[decoder.token_to_id["}"]] += 10.0

        masked_logits = decoder.apply_grammar_mask(raw_logits, state)

        # Greedy selection on masked logits
        best_token_idx = int(max(range(len(masked_logits)), key=lambda i: masked_logits[i]))
        chosen_token = vocab[best_token_idx]
        emitted_tokens.append(chosen_token)

        state = decoder.transition_state(state, chosen_token)

    generated_output = "".join(emitted_tokens)
    print(f"Grammar-Constrained Generated JSON: {generated_output}")
    parsed_json = json.loads(generated_output)
    print(f"Validated Parsed Python Dict: {parsed_json}")
    assert generated_output.startswith("{") and generated_output.endswith("}"), "Output must be valid JSON!"
    print("[SUCCESS] Grammar-constrained FSM token mask successfully enforced 100% valid JSON syntax.")
```

---

## K. Revision Notes (Rapid-Recall Deck)

### Key Takeaways
1. **Temperature Controls Diversity, Not Veracity:** `T -> 0` collapses into greedy argmax; it does not fix missing knowledge or prevent hallucinations.
2. **Top-K is Static; Top-P is Dynamic:** Top-K keeps fixed `K` tokens; Top-P adapts the candidate pool dynamically based on cumulative probability mass.
3. **Constrained Decoding Guarantees Schemas:** Use Context-Free Grammar (CFG) logit masking (DFA) to enforce 100% deterministic JSON schemas.
4. **Frequency & Presence Penalties Fix Repetition:** Penalize already-emitted tokens to break greedy degenerate infinite loops.

### Important Distinctions
- **Logit vs. Probability:** Logits are unbounded real numbers (`-inf` to `+inf`); Probabilities are normalized via Softmax (`0.0` to `1.0`, summing to `1.0`).
- **Sampling vs. Argmax:** Sampling introduces stochastic selection proportional to probability; Argmax deterministically picks the highest probability.

### Compact Mental Model
> *"Logits are piano keys; Temperature is the resonance pedal; Top-P is the acoustic noise gate; and Grammar Masking is a physical key-lock that only allows valid chords to be pressed."*

### 5 Rapid-Recall Questions

1. **Q: Why does setting Temperature to 0 fail to eliminate hallucinations?**  
   *A:* Because temperature governs sampling entropy, not factual truth. If the model's parametric weights hold an incorrect fact, greedy decoding will deterministically generate the hallucination.

2. **Q: In what order are Temperature, Top-K, and Top-P typically applied?**  
   *A:* Temperature scaling first `->` Top-K truncation `->` Softmax `->` Top-P (Nucleus) cumulative filtering `->` Sampling.

3. **Q: What is the mathematical definition of Top-P (Nucleus) sampling?**  
   *A:* The smallest set of tokens sorted by descending probability whose cumulative probability sum reaches threshold `P`.

4. **Q: How does Grammar-Constrained Decoding guarantee that an LLM emits valid JSON?**  
   *A:* A Deterministic Finite Automaton (DFA) parses the grammar state and masks all token logits that would violate the JSON schema to `-inf` before Softmax at every generation step.

5. **Q: Why is beam search rarely used in real-time conversational agents?**  
   *A:* It requires tracking multiple parallel sequence hypotheses, increasing VRAM and compute by 4x–8x while often producing repetitive, robotic prose.

### Spaced-Revision Checklist
- [ ] **24 Hours After Study:** Write down the Temperature Softmax equation on paper.
- [ ] **3 Days After Study:** Deliver Section B (Short Spoken Answer) aloud in under 90 seconds.
- [ ] **7 Days After Study:** Review Section E (The `T=0` Hallucination Incident) and Section G (Order of Operations).
- [ ] **30 Days After Study:** Re-run the `decode_next_token` Python exercise in Section J.
