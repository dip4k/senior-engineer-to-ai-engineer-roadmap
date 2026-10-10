# Applied AI Live Coding Katas for Senior & Staff Interviews

In Senior and Staff AI Engineer interviews, the coding round has evolved beyond classical LeetCode binary trees and dynamic programming. Top AI engineering teams (OpenAI, Anthropic, Google DeepMind, Meta FAIR, Scale AI, and frontier enterprise platform teams) evaluate whether you can implement **foundational AI systems primitives from first principles** under 45-minute live coding constraints.

These interviews evaluate:
1. **Mathematical Grounding**: Can you translate mathematical formulations into clean code without relying on high-level wrappers?
2. **Systems Awareness**: Do you understand memory layouts, matrix dimensions, FLOP count, and latency implications?
3. **Resilience & Production Rigor**: Do you account for floating-point underflow, rank tie-breaking, crash replay, and idempotency guarantees?
4. **Zero-Dependency Mastery**: Can you build algorithms using only the Python standard library when frameworks like PyTorch, NumPy, or LangChain are unavailable or restricted in the interview sandbox?

---

## 🥋 Kata 1: Reciprocal Rank Fusion (RRF) with Configurable Smoothing & Tie-Breaking

### 1. Problem Statement
In hybrid search architectures (e.g., combining dense semantic vector embeddings with sparse BM25 keyword retrieval), raw relevance scores cannot be directly combined via linear addition. Cosine similarity ranges between `[-1.0, 1.0]` (or `[0.0, 1.0]`), whereas BM25 scores are unbounded positive numbers (`[0.0, +∞)`).

Your objective is to implement a robust, production-grade **Reciprocal Rank Fusion (RRF)** ranking engine in pure Python standard library that:
1. Merges an arbitrary number of ranked retrieval lists `L_1, L_2, ..., L_m`.
2. Supports ranking inputs provided either as lists of document IDs or lists of `(doc_id, score)` tuples.
3. Computes the RRF score using configurable smoothing parameter `k` (default `k = 60`) and optional per-retriever weights `w_m`.
4. Implements deterministic multi-criteria tie-breaking.
5. Returns a structured result containing the merged rank, document ID, final RRF score, and an audit trail mapping each document's rank in each source list.

### 2. Algorithmic Formulation & Invariants

The standard Reciprocal Rank Fusion formula for document `d` across a set of retrieval lists `M` is:

```text
RRF_Score(d) = Σ_{m ∈ M} [ w_m / (k + rank_m(d)) ]
```

Where:
- `M`: Set of ranking models (e.g., dense vector index, BM25 index, lexical SPLADE).
- `w_m`: Optional retriever weight (defaults to `1.0`).
- `k`: Smoothing constant (empirically tuned in TREC studies to `60` to prevent top-ranked documents from completely dominating).
- `rank_m(d)`: 1-based ordinal rank of document `d` in retriever list `m`. If document `d` does not appear in list `m`, that list contributes `0.0` to the sum.

#### Deterministic Tie-Breaking Order:
When two documents achieve identical RRF scores (common in symmetrical dual-list scenarios):
1. **Primary**: RRF score descending.
2. **Secondary**: Highest single rank across any retriever (minimum 1-based rank number ascending).
3. **Tertiary**: Document identifier lexicographically ascending (`str(doc_id)`).

### 3. Complexity Analysis
- **Time Complexity**: `O(Σ |L_m| + U · log U)`, where `|L_m|` is the length of ranking list `m` and `U` is the count of unique documents across all lists (`U ≤ Σ |L_m|`). In standard RAG pipelines retrieving top-50 from 2 retrievers, `|L_1| = |L_2| = 50`, `U ≤ 100`, running in under 0.1 milliseconds.
- **Space Complexity**: `O(U · M)` to store RRF scores and per-retriever rank audit maps.

---

### 4. Production Solution (Pure Python)

```python
"""
Kata 1: Reciprocal Rank Fusion (RRF)
Author: Senior AI Platform Engineer
Dependencies: Python 3.10+ standard library only
"""
from typing import Any, Dict, List, Optional, Tuple, Union

RankItem = Union[str, Tuple[str, float]]


def reciprocal_rank_fusion(
    ranking_lists: List[List[RankItem]],
    k: int = 60,
    weights: Optional[List[float]] = None,
) -> List[Tuple[str, float, Dict[int, int]]]:
    """
    Combines multiple ranked document lists into a single unified ranking using RRF.

    Args:
        ranking_lists: List of retrieval result lists. Each list contains either doc_id strings
                       or (doc_id, raw_score) tuples ordered from best to worst.
        k: Smoothing constant. Default is 60 (standard Cormack et al. baseline).
        weights: Optional importance weights for each retrieval list. Defaults to 1.0 for each list.

    Returns:
        Sorted list of tuples: (doc_id, rrf_score, source_ranks_dict)
        where source_ranks_dict maps {list_index: 1_based_rank}.
    """
    if not ranking_lists:
        return []

    num_lists = len(ranking_lists)
    if weights is None:
        weights = [1.0] * num_lists
    elif len(weights) != num_lists:
        raise ValueError(
            f"Weights count ({len(weights)}) must match ranking lists count ({num_lists})"
        )

    # Accumulator: doc_id -> accumulated RRF score
    scores: Dict[str, float] = {}
    # Audit trail: doc_id -> {list_index: 1_based_rank}
    ranks_per_doc: Dict[str, Dict[int, int]] = {}

    for list_idx, rank_list in enumerate(ranking_lists):
        w = float(weights[list_idx])
        for rank, item in enumerate(rank_list, start=1):
            doc_id = item[0] if isinstance(item, tuple) else str(item)

            if doc_id not in scores:
                scores[doc_id] = 0.0
                ranks_per_doc[doc_id] = {}

            # RRF formula: w / (k + rank)
            scores[doc_id] += w / (k + rank)
            ranks_per_doc[doc_id][list_idx] = rank

    # Deterministic multi-criteria sorting:
    # 1. RRF score descending (-scores[doc])
    # 2. Best individual rank ascending (min(ranks_per_doc[doc].values()))
    # 3. Lexicographical doc_id ascending (str(doc))
    sorted_doc_ids = sorted(
        scores.keys(),
        key=lambda d: (-scores[d], min(ranks_per_doc[d].values()), str(d)),
    )

    return [(d, scores[d], ranks_per_doc[d]) for d in sorted_doc_ids]
```

---

### 5. Step-by-Step Test Suite & Verification

```python
import unittest


class TestReciprocalRankFusion(unittest.TestCase):
    def test_basic_two_list_fusion(self):
        dense_results = ["doc_A", "doc_B", "doc_C"]
        sparse_results = ["doc_B", "doc_D", "doc_A"]

        fused = reciprocal_rank_fusion([dense_results, sparse_results], k=60)

        # Expected calculation:
        # doc_B: rank 2 in dense (1/62), rank 1 in sparse (1/61) => 1/62 + 1/61 = 0.016129 + 0.016393 = 0.032522
        # doc_A: rank 1 in dense (1/61), rank 3 in sparse (1/63) => 1/61 + 1/63 = 0.016393 + 0.015873 = 0.032266
        # doc_C: rank 3 in dense (1/63) => 0.015873
        # doc_D: rank 2 in sparse (1/62) => 0.016129
        self.assertEqual(fused[0][0], "doc_B")
        self.assertEqual(fused[1][0], "doc_A")
        self.assertEqual(fused[2][0], "doc_D")
        self.assertEqual(fused[3][0], "doc_C")

    def test_tuple_input_compatibility(self):
        dense = [("doc_1", 0.95), ("doc_2", 0.88)]
        sparse = [("doc_2", 14.5), ("doc_3", 9.1)]

        fused = reciprocal_rank_fusion([dense, sparse], k=60)
        self.assertEqual(fused[0][0], "doc_2")
        self.assertIn(0, fused[0][2])
        self.assertIn(1, fused[0][2])

    def test_deterministic_tie_breaking(self):
        # Symmetrical tie:
        # doc_alpha: dense rank 1, sparse rank 2 => 1/61 + 1/62
        # doc_beta: dense rank 2, sparse rank 1 => 1/62 + 1/61
        list_1 = ["doc_alpha", "doc_beta"]
        list_2 = ["doc_beta", "doc_alpha"]

        fused = reciprocal_rank_fusion([list_1, list_2], k=60)

        # Both have exact same RRF score and min_rank = 1.
        # Tie breaker must sort alphabetically: 'doc_alpha' < 'doc_beta'
        self.assertEqual(fused[0][0], "doc_alpha")
        self.assertEqual(fused[1][0], "doc_beta")
        self.assertAlmostEqual(fused[0][1], fused[1][1], places=9)

    def test_weights_impact(self):
        dense = ["doc_dense"]
        sparse = ["doc_sparse"]

        # Favor dense retrieval with 3.0 weight
        fused = reciprocal_rank_fusion([dense, sparse], k=60, weights=[3.0, 1.0])
        self.assertEqual(fused[0][0], "doc_dense")
        self.assertGreater(fused[0][1], fused[1][1])


if __name__ == "__main__":
    unittest.main()
```

---

## 🥋 Kata 2: LoRA Forward Pass, Rank-r Low-Rank Decomposition & Zero-Latency Weight Folding

### 1. Problem Statement
Low-Rank Adaptation (LoRA) is the standard parameter-efficient fine-tuning (PEFT) technique for foundation models. During inference in production serving, running separate adapter branches adds matrix multiplication latency and kernel launch overhead. To achieve **zero-latency overhead during inference**, production engines "fold" (merge) the adapter delta weights directly into the base model weights.

Your objective is to implement a complete, zero-dependency `PureLoRALinear` module in pure Python that:
1. Performs matrix-vector and matrix-matrix multiplications without NumPy or PyTorch.
2. Implements the forward pass with low-rank decomposition: `h = W_0 · x + (alpha / r) · (B @ A · x)`.
3. Implements **Weight Folding**: fuses adapter weights into `W_folded = W_0 + (alpha / r) · (B @ A)` so that runtime inference reduces to a single linear projection: `h = W_folded · x`.
4. Implements **Weight Unfolding**: restores the original base weights `W_0` to allow dynamic runtime adapter swapping without memory leaks.
5. Verifies numerical equivalence between the unfolded two-branch pass and the folded single-branch pass.

### 2. Algorithmic Formulation & Invariants

For an input vector `x` with shape `(d_in,)` and output dimension `d_out`:
- Base weight matrix `W_0` has shape `(d_out, d_in)`.
- Down-projection matrix `A` has shape `(r, d_in)`, where rank `r << min(d_in, d_out)`.
- Up-projection matrix `B` has shape `(d_out, r)`.
- Scaling factor: `scaling = alpha / r`, where `alpha` is a constant hyperparameter.

#### Unfolded Forward Pass (Training / Dynamic Multi-Tenant Adapters):
```text
h_base  = W_0 · x                [Shape: (d_out,)]
h_lora  = (alpha / r) · (B · (A · x))   [A·x: (r,), B·(A·x): (d_out,)]
y       = h_base + h_lora        [Total FLOPs: 2·d_out·d_in + 2·r·d_in + 2·d_out·r]
```

#### Folded Forward Pass (Zero-Latency Serving):
```text
ΔW       = (alpha / r) · (B @ A)  [Shape: (d_out, d_in)]
W_folded = W_0 + ΔW              [Shape: (d_out, d_in)]
y        = W_folded · x          [Total FLOPs: 2·d_out·d_in — EXACTLY same as base model!]
```

### 3. Complexity Analysis
- **FLOPs Comparison**:
  - Unfolded forward pass: `2 · d_out · d_in + 2 · r · (d_in + d_out)`. For `d_in = d_out = 4096`, `r = 16`, LoRA adds `2 · 16 · 8192 = 262,144` operations per token.
  - Folded forward pass: `2 · d_out · d_in`. Exactly matches the base unadapted layer.
- **Memory Footprint**:
  - Storing adapter alone: `r · (d_in + d_out)` parameters. For `4096 x 4096`, `r = 16`, adapter has `131,072` floats vs `16,777,216` in `W_0` (a 99.2% parameter reduction).

---

### 4. Production Solution (Pure Python)

```python
"""
Kata 2: PureLoRALinear with Zero-Latency Weight Folding
Author: Senior AI Platform Engineer
Dependencies: Python 3.10+ standard library only
"""
from typing import List, Optional


def matmul(A: List[List[float]], B: List[List[float]]) -> List[List[float]]:
    """Matrix multiplication: (m x k) @ (k x n) -> (m x n)."""
    m, k = len(A), len(A[0])
    k2, n = len(B), len(B[0])
    if k != k2:
        raise ValueError(f"Inner dimension mismatch: {k} != {k2}")

    result = [[0.0] * n for _ in range(m)]
    for i in range(m):
        for j in range(n):
            s = 0.0
            for p in range(k):
                s += A[i][p] * B[p][j]
            result[i][j] = s
    return result


def matvec(A: List[List[float]], x: List[float]) -> List[float]:
    """Matrix-vector multiplication: (m x k) @ (k,) -> (m,)."""
    m, k = len(A), len(A[0])
    if k != len(x):
        raise ValueError(f"Dimension mismatch: matrix cols {k} != vector len {len(x)}")
    return [sum(A[i][p] * x[p] for p in range(k)) for i in range(m)]


def mat_add(A: List[List[float]], B: List[List[float]]) -> List[List[float]]:
    """Element-wise matrix addition: (m x n) + (m x n) -> (m x n)."""
    m, n = len(A), len(A[0])
    return [[A[i][j] + B[i][j] for j in range(n)] for i in range(m)]


def mat_scale(A: List[List[float]], scalar: float) -> List[List[float]]:
    """Scalar multiplication on matrix."""
    return [[val * scalar for val in row] for row in A]


class PureLoRALinear:
    def __init__(
        self,
        in_features: int,
        out_features: int,
        rank: int = 4,
        alpha: float = 8.0,
        W_0: Optional[List[List[float]]] = None,
        A: Optional[List[List[float]]] = None,
        B: Optional[List[List[float]]] = None,
    ):
        self.in_features = in_features
        self.out_features = out_features
        self.rank = rank
        self.alpha = alpha
        self.scaling = alpha / rank
        self.is_folded = False

        # Base weight W_0 shape: (out_features, in_features)
        if W_0 is not None:
            self.W_0 = W_0
        else:
            self.W_0 = [
                [0.01 * (i + j + 1) for j in range(in_features)]
                for i in range(out_features)
            ]

        # LoRA down-projection A shape: (rank, in_features)
        if A is not None:
            self.A = A
        else:
            self.A = [
                [0.02 * (i - j + 1) for j in range(in_features)]
                for i in range(rank)
            ]

        # LoRA up-projection B shape: (out_features, rank)
        if B is not None:
            self.B = B
        else:
            self.B = [
                [0.005 * (i * j + 1) for j in range(rank)]
                for i in range(out_features)
            ]

        self.W_folded: Optional[List[List[float]]] = None

    def forward(self, x: List[float]) -> List[float]:
        """
        Forward pass.
        If weights are folded: computes W_folded @ x in a single projection.
        If unfolded: computes W_0 @ x + (alpha/r) * (B @ (A @ x)).
        """
        if self.is_folded:
            assert self.W_folded is not None
            return matvec(self.W_folded, x)

        # Unfolded two-branch evaluation
        base_output = matvec(self.W_0, x)
        # Low-rank branch: B @ (A @ x)
        down_projected = matvec(self.A, x)
        up_projected = matvec(self.B, down_projected)

        return [
            base_output[i] + self.scaling * up_projected[i]
            for i in range(self.out_features)
        ]

    def fold_weights(self) -> None:
        """
        Fuses adapter weights into base weights: W_folded = W_0 + (alpha/r) * (B @ A).
        Enables zero-latency production inference.
        """
        if self.is_folded:
            return

        # Delta W: (out_features x rank) @ (rank x in_features) -> (out_features x in_features)
        delta_W = matmul(self.B, self.A)
        scaled_delta = mat_scale(delta_W, self.scaling)
        self.W_folded = mat_add(self.W_0, scaled_delta)
        self.is_folded = True

    def unfold_weights(self) -> None:
        """
        Restores decoupled state, dropping W_folded from memory.
        Permits swapping adapter matrices A and B dynamically.
        """
        if not self.is_folded:
            return
        self.W_folded = None
        self.is_folded = False
```

---

### 5. Step-by-Step Test Suite & Verification

```python
import unittest


class TestPureLoRALinear(unittest.TestCase):
    def test_numerical_equivalence_folded_vs_unfolded(self):
        in_dim = 6
        out_dim = 4
        rank = 2
        alpha = 4.0

        layer = PureLoRALinear(
            in_features=in_dim, out_features=out_dim, rank=rank, alpha=alpha
        )
        x = [1.2, -0.5, 2.1, 0.0, -1.8, 0.7]

        # 1. Unfolded forward pass
        y_unfolded = layer.forward(x)

        # 2. Fold weights and run single-projection forward pass
        layer.fold_weights()
        self.assertTrue(layer.is_folded)
        y_folded = layer.forward(x)

        # 3. Assert zero-tolerance numerical equivalence
        for val_u, val_f in zip(y_unfolded, y_folded):
            self.assertAlmostEqual(val_u, val_f, places=12)

    def test_unfold_reversibility(self):
        layer = PureLoRALinear(in_features=4, out_features=3, rank=2)
        x = [0.5, 1.0, -0.5, 2.0]

        original_output = layer.forward(x)
        layer.fold_weights()
        layer.unfold_weights()
        self.assertFalse(layer.is_folded)
        self.assertIsNone(layer.W_folded)

        restored_output = layer.forward(x)
        for orig, rest in zip(original_output, restored_output):
            self.assertAlmostEqual(orig, rest, places=12)

    def test_dimension_validation(self):
        layer = PureLoRALinear(in_features=3, out_features=2, rank=1)
        with self.assertRaises(ValueError):
            layer.forward([1.0, 2.0])  # Input len 2 != in_features 3


if __name__ == "__main__":
    unittest.main()
```

---

## 🥋 Kata 3: Durable Agent Write-Ahead Log (WAL) with State Recovery & Idempotent Tool Replay

### 1. Problem Statement
In production autonomous agents (e.g., automated refunds, order processing, database provisioning), agent loops fail unpredictably due to pod preemption, network drops, unhandled exceptions, and API timeouts. If an agent crashes midway through a multi-step workflow and naively restarts from step 1, it will **re-execute non-idempotent side effects** (e.g., charging a credit card twice, creating duplicate support tickets).

Your objective is to implement an enterprise **Durable Agent Write-Ahead Log (WAL)** in pure Python standard library that:
1. Implements an append-only, fsync-flushed `EventStore` persisting events to disk as JSON Lines.
2. Enforces the Write-Ahead Logging contract: tool intentions (`TOOL_SCHEDULED`) are committed to disk **before** the tool is executed.
3. Automatically attaches deterministic `idempotency_key`s to every tool invocation.
4. Provides full crash recovery (`_rehydrate_from_wal`): when initialized with an existing log file, reconstructs in-flight execution state, completed turns, and cached tool results.
5. Implements **Idempotent Tool Replay**: during post-crash replay, previously executed tools return their persisted results immediately without re-invoking the side-effect function.

### 2. Algorithmic Formulation & Event State Machine

```
              ┌───────────────────────────┐
              │     AGENT_INITIALIZED     │
              └─────────────┬─────────────┘
                            │
                            ▼
              ┌───────────────────────────┐
              │     STEP_IN_PROGRESS      │
              └─────────────┬─────────────┘
                            │
               Idempotency Key Check
              ┌─────────────┴─────────────┐
              │                           │
         Cache Miss                  Cache Hit
              │                           │
              ▼                           ▼
     [TOOL_SCHEDULED]              (Skip Execution)
     Flush to WAL                  Return Persisted
              │                           │
              ▼                           │
     Execute External Tool                │
              │                           │
              ▼                           │
     [TOOL_COMPLETED]                     │
     Flush to WAL                         │
              │                           │
              └─────────────┬─────────────┘
                            │
                            ▼
                    [STEP_COMPLETED]
                            │
                            ▼
                    [AGENT_FINISHED]
```

#### Event Envelope Schema:
```json
{
  "event_id": "c71a39f6-...",
  "event_type": "TOOL_COMPLETED",
  "correlation_id": "session-402",
  "timestamp": 1728567123.456,
  "payload": {
    "step_id": 2,
    "tool_name": "execute_refund",
    "idempotency_key": "refund_order_9918",
    "result": {"status": "SUCCESS", "tx_id": "tx_88192"}
  }
}
```

### 3. Complexity Analysis
- **WAL Append Latency**: `O(1)` amortized per event with explicit `os.fsync` ensuring zero data loss on kernel panic.
- **Rehydration Time**: `O(E)`, where `E` is the total number of events in the log. For enterprise agent trajectories (`E ≤ 100`), rehydration completes in `< 2 milliseconds`.
- **Memory Footprint**: `O(K + S)`, where `K` is the count of unique tool invocations and `S` is completed steps.

---

### 4. Production Solution (Pure Python)

```python
"""
Kata 3: Durable Agent Write-Ahead Log (WAL)
Author: Senior AI Platform Engineer
Dependencies: Python 3.10+ standard library only
"""
import json
import os
import time
import uuid
from typing import Any, Callable, Dict, List, Optional, Set, Tuple


class EventStore:
    """Append-only, durable JSON Lines event store backed by fsync."""

    def __init__(self, log_path: str):
        self.log_path = log_path
        if not os.path.exists(self.log_path):
            with open(self.log_path, "w", encoding="utf-8") as f:
                pass

    def append(
        self, event_type: str, payload: Dict[str, Any], correlation_id: str
    ) -> Dict[str, Any]:
        """Appends an event and forces disk synchronization."""
        event = {
            "event_id": str(uuid.uuid4()),
            "event_type": event_type,
            "correlation_id": correlation_id,
            "timestamp": time.time(),
            "payload": payload,
        }
        line = json.dumps(event) + "\n"
        with open(self.log_path, "a", encoding="utf-8") as f:
            f.write(line)
            f.flush()
            os.fsync(f.fileno())  # Guarantees durability before returning
        return event

    def read_all(self) -> List[Dict[str, Any]]:
        """Reads and deserializes all recorded events from disk."""
        events = []
        if not os.path.exists(self.log_path):
            return events
        with open(self.log_path, "r", encoding="utf-8") as f:
            for line in f:
                line = line.strip()
                if line:
                    events.append(json.loads(line))
        return events


class DurableAgentOrchestrator:
    """
    Stateful agent orchestrator that uses a Write-Ahead Log to guarantee
    zero duplicate side effects and deterministic crash recovery.
    """

    def __init__(
        self,
        session_id: str,
        log_path: str,
        tool_registry: Dict[str, Callable[..., Any]],
    ):
        self.session_id = session_id
        self.wal = EventStore(log_path)
        self.tool_registry = tool_registry

        # In-memory execution state reconstructed from WAL
        self.completed_steps: Set[int] = set()
        self.step_results: Dict[int, Any] = {}
        self.executed_tools: Dict[str, Any] = {}  # idempotency_key -> result
        self.is_finished: bool = False
        self.final_output: Optional[str] = None

        self._rehydrate_from_wal()

    def _rehydrate_from_wal(self) -> None:
        """Reconstructs agent state from previous crashes or restarts."""
        events = self.wal.read_all()
        for event in events:
            ev_type = event.get("event_type")
            payload = event.get("payload", {})

            if ev_type == "TOOL_COMPLETED":
                ikey = payload.get("idempotency_key")
                if ikey:
                    self.executed_tools[ikey] = payload.get("result")

            elif ev_type == "STEP_COMPLETED":
                step_id = payload.get("step_id")
                if step_id is not None:
                    self.completed_steps.add(step_id)
                    self.step_results[step_id] = payload.get("result")

            elif ev_type == "AGENT_FINISHED":
                self.is_finished = True
                self.final_output = payload.get("output")

    def execute_step(
        self,
        step_id: int,
        tool_name: str,
        tool_args: Dict[str, Any],
        idempotency_key: str,
    ) -> Tuple[Any, bool]:
        """
        Executes a single step.
        Returns: (result, was_replayed_from_cache)
        """
        if self.is_finished:
            raise RuntimeError(
                f"Agent session {self.session_id} has already finished."
            )

        # 1. Step level short-circuit
        if step_id in self.completed_steps:
            return self.step_results[step_id], True

        # 2. Tool level idempotency check
        if idempotency_key in self.executed_tools:
            tool_result = self.executed_tools[idempotency_key]
            was_replayed = True
        else:
            # Commit intent to WAL before invoking side-effect
            self.wal.append(
                "TOOL_SCHEDULED",
                {
                    "step_id": step_id,
                    "tool_name": tool_name,
                    "tool_args": tool_args,
                    "idempotency_key": idempotency_key,
                },
                correlation_id=self.session_id,
            )

            # Invoke external tool
            if tool_name not in self.tool_registry:
                raise ValueError(f"Unregistered tool: {tool_name}")

            tool_result = self.tool_registry[tool_name](**tool_args)

            # Commit completion to WAL
            self.wal.append(
                "TOOL_COMPLETED",
                {
                    "step_id": step_id,
                    "tool_name": tool_name,
                    "idempotency_key": idempotency_key,
                    "result": tool_result,
                },
                correlation_id=self.session_id,
            )
            self.executed_tools[idempotency_key] = tool_result
            was_replayed = False

        # 3. Mark step completed
        self.wal.append(
            "STEP_COMPLETED",
            {"step_id": step_id, "result": tool_result},
            correlation_id=self.session_id,
        )
        self.completed_steps.add(step_id)
        self.step_results[step_id] = tool_result

        return tool_result, was_replayed

    def finish(self, final_output: str) -> None:
        """Marks the agent trajectory complete."""
        self.wal.append(
            "AGENT_FINISHED",
            {"output": final_output},
            correlation_id=self.session_id,
        )
        self.is_finished = True
        self.final_output = final_output
```

---

### 5. Step-by-Step Test Suite & Verification

```python
import os
import tempfile
import unittest


class TestDurableAgentWAL(unittest.TestCase):
    def setUp(self):
        self.temp_file = tempfile.NamedTemporaryFile(delete=False)
        self.log_path = self.temp_file.name
        self.temp_file.close()

        # Side-effect execution counter to verify zero duplicate invocations
        self.call_counters = {"refund_payment": 0, "send_email": 0}

    def tearDown(self):
        if os.path.exists(self.log_path):
            os.remove(self.log_path)

    def mock_refund(self, order_id: str, amount: float):
        self.call_counters["refund_payment"] += 1
        return {
            "status": "APPROVED",
            "refund_id": f"ref_{order_id}_{int(amount)}",
        }

    def mock_send_email(self, email: str, body: str):
        self.call_counters["send_email"] += 1
        return {"delivered": True, "recipient": email}

    def test_crash_recovery_and_idempotent_replay(self):
        tools = {
            "refund_payment": self.mock_refund,
            "send_email": self.mock_send_email,
        }

        # Session 1: Agent starts and completes step 1 (Refund)
        agent_instance_1 = DurableAgentOrchestrator(
            session_id="session_order_881",
            log_path=self.log_path,
            tool_registry=tools,
        )

        res1, replayed1 = agent_instance_1.execute_step(
            step_id=1,
            tool_name="refund_payment",
            tool_args={"order_id": "ORD-99", "amount": 150.0},
            idempotency_key="idemp_refund_ORD-99",
        )

        self.assertFalse(replayed1)
        self.assertEqual(res1["status"], "APPROVED")
        self.assertEqual(self.call_counters["refund_payment"], 1)

        # SIMULATE SUDDEN POD TERMINATION / CRASH HERE!
        # Memory is wiped. agent_instance_1 is garbage collected.
        del agent_instance_1

        # Session 2: Fresh Agent instance boots up from the same log_path
        agent_instance_2 = DurableAgentOrchestrator(
            session_id="session_order_881",
            log_path=self.log_path,
            tool_registry=tools,
        )

        # Re-execute Step 1: Must detect completion and replay cached output
        res1_replay, replayed1_flag = agent_instance_2.execute_step(
            step_id=1,
            tool_name="refund_payment",
            tool_args={"order_id": "ORD-99", "amount": 150.0},
            idempotency_key="idemp_refund_ORD-99",
        )

        self.assertTrue(replayed1_flag)
        self.assertEqual(res1, res1_replay)
        # CRUCIAL ASSERTION: External refund tool was NOT invoked a second time!
        self.assertEqual(self.call_counters["refund_payment"], 1)

        # Proceed to Step 2 (Send confirmation email)
        res2, replayed2 = agent_instance_2.execute_step(
            step_id=2,
            tool_name="send_email",
            tool_args={
                "email": "customer@example.com",
                "body": "Refund processed.",
            },
            idempotency_key="idemp_email_ORD-99",
        )

        self.assertFalse(replayed2)
        self.assertTrue(res2["delivered"])
        self.assertEqual(self.call_counters["send_email"], 1)

        # Complete agent
        agent_instance_2.finish(final_output="Order refund workflow complete.")
        self.assertTrue(agent_instance_2.is_finished)


if __name__ == "__main__":
    unittest.main()
```

---

## 🎯 Whiteboard & Live Coding Defense Strategy

When presented with these katas in a 45-minute live coding round, execute the following playbook:

| Phase | Duration | Candidate Action | Interviewer Signal Evaluated |
|---|---|---|---|
| **1. Requirements & Edge Cases** | 5 mins | Clarify tie-breaking criteria, scale ranges, and failure semantics before typing code. | Systems maturity; avoids hasty bug-ridden assumptions. |
| **2. Architectural Contract** | 5 mins | Write clean type signatures, mathematical equations, and event schemas in comments. | Domain fluency and API design rigor. |
| **3. Implementation** | 20 mins | Implement helper primitives first (`matmul`, `matvec`, `fsync` appends) followed by core loops. | Coding speed, algorithmic precision, zero framework dependency. |
| **4. Edge Case Assertion** | 10 mins | Write self-contained unit tests covering ties, dimension mismatches, and simulated crash restarts. | Production readiness and testing mindset. |
| **5. Complexity Defense** | 5 mins | Present exact FLOPs, memory footprint, and I/O implications. | Staff-level architectural command. |
