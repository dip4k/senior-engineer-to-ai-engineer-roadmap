# Unified Senior AI Engineering Interview Index & Blueprint

This document defines the singular, unified interview preparation blueprint for senior software engineers (8+ years backend, distributed systems, and cloud experience) preparing for **Senior AI Engineer, Applied AI Engineer, Agentic AI Engineer, and AI Platform Architect** interviews at Tier-1 product companies and FAANG.

All topics are unified into **twelve comprehensive interview domains**. There are no separate tracks or academic curricula; every module is constructed strictly from the **interview perspective**: first-principles mental models, mathematical invariants, spoken delivery scripts, architectural trade-offs, failure-mode post-mortems, and live whiteboard defense drills.

---

## 🏛️ Unified Interview Cognitive Progression

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph Layer1 ["🔍 Domain 01 & 02: Foundations & Knowledge Retrieval"]
        direction TB
        D01["🧠 01. LLM & ML Foundations<br/>(Weights, Attention, Decoding, VRAM, RoPE)"]
        D02["🔢 02. Embeddings, Search & RAG<br/>(Parsing, Chunking, HNSW, BM25, RRF, ColPali, GraphRAG)"]
        D01 --> D02
    end

    subgraph Layer2 ["⚙️ Domain 03, 04 & 05: Agents, Protocols & Orchestration"]
        direction TB
        D03["🛠️ 03. AI Agents & Agentic AI<br/>(ReAct Loops, Tool Use, Memory, Bounded Autonomy, Evals)"]
        D04["🤖 04. Workflow Orchestration & Multi-Agent<br/>(DAGs, WAL, Sagas, Supervisors, Distributed State)"]
        D05["🛠️ 05. AI Protocols & Interoperability<br/>(MCP, A2A, AG-UI, Schemas, Transports, Security)"]
        D03 --> D04
        D04 --> D05
    end

    subgraph Layer3 ["⚙️ Domain 06, 07, 08 & 09: Adaptation, Evals, Security & Platform"]
        direction TB
        D06["🧠 06. Model Adaptation & Optimization<br/>(BERT, Bi/Cross-Encoders, LoRA, SFT, Triplet Loss)"]
        D07["⚖️ 07. Evaluation, Observability & Reliability<br/>(LLM-as-Judge, Trajectory Evals, OTel Tracing, Playbooks)"]
        D08["🚨 08. AI Security, Safety & Governance<br/>(Prompt Injection, Quarantine, ABAC, PII, Compliance)"]
        D09["⚡ 09. AI Platform Engineering & LLMOps<br/>(AI Gateway, vLLM, Semantic Caching, Latency Slicing)"]
    end

    subgraph Layer4 ["⚙️ Domain 10, 11 & 12: Applied AI, System Design & Whiteboard Mocks"]
        direction TB
        D10["⚙️ 10. Advanced Applied AI<br/>(VLMs, Speech Agents, Extraction, Cascades, Synthetic Data)"]
        D11["🤖 11. AI System Design & Enterprise Architecture<br/>(50M RAG CDC, Agent Platform, Async Task Sagas, ADRs)"]
        D12["⚙️ 12. Interview Practice & Case Studies<br/>(Live Mocks, Katas, 50 Bar-Raiser Probes, Scorecards)"]
    end

    Layer1 --> Layer2
    Layer2 --> Layer3
    Layer3 --> Layer4

    style Layer1 fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style Layer2 fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style Layer3 fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
    style Layer4 fill:#fff3e0,stroke:#e65100,color:#bf360c
```

---

## 🧭 Core Navigation & Reference Artifacts

- [coverage-matrix.md](./coverage-matrix.md): Master topic matrix with Priority (`P0`–`P3`), Depth (`D1`–`D4`), and Interview Relevance tags.
- [dependency-map.md](./dependency-map.md): Prerequisite DAG and cross-cutting concept index.
- [study-plan.md](./study-plan.md): 4-Week Interview Sprint, 8-Week Deep Mastery, and 48-Hour Rapid Revision schedules.
- [progress-checklist.md](./progress-checklist.md): Interactive R/A/G self-rating tracker.
- [module-template.md](./module-template.md): The standardized 15-part pedagogical specification for all modules.
- [references.md](./references.md): Verified peer-reviewed papers, official protocol specs, and verified benchmarks.

---

## 📚 Complete Domain-by-Domain Interview Syllabus & Key Modules

### Domain 01: LLM and Machine Learning Foundations
*Goal: Deconstruct model weights, attention mechanics, token budgets, decoding dynamics, and hardware memory physics from first principles.*

- **Directory:** `01-llm-and-ml-foundations/` (10 Modules)
- **All Modules:**
  - [`01-computational-abstractions.md`](./01-llm-and-ml-foundations/01-computational-abstractions.md): Computational taxonomy from traditional ML to foundation models, self-supervised next-token prediction vs empirical risk minimization, log-sum-exp stability, SFT and DPO alignment.
  - [`02-neural-weights-and-gpu-physics.md`](./01-llm-and-ml-foundations/02-neural-weights-and-gpu-physics.md): Numerical precision (FP32, FP16, BF16, INT8, INT4), AdamW 16-byte training VRAM breakdown, 8B vs 70B inference sizing, KV-cache memory math.
  - [`03-tokens-and-token-budgets.md`](./01-llm-and-ml-foundations/03-tokens-and-token-budgets.md): Byte-Pair Encoding (BPE), SentencePiece, Tiktoken, vocabulary sizing (32k vs 128k vs 256k), whitespace/code indentation fragmentation, multilingual token tax, TTFT vs TPOT latency physics.
  - [`04-vector-geometry.md`](./01-llm-and-ml-foundations/04-vector-geometry.md): High-dimensional embeddings, Cosine similarity vs Dot product vs Euclidean distance, L2 normalization equivalence proof, Curse of dimensionality, distance concentration, and hubness in 1536D.
  - [`05-transformer-and-self-attention.md`](./01-llm-and-ml-foundations/05-transformer-and-self-attention.md): Attention derivation (`Q*K^T / sqrt(d_k)`), variance preservation proof, causal masking, MHA vs GQA vs MQA, and FlashAttention IO-awareness.
  - [`06-transformer-and-bert-foundations.md`](./01-llm-and-ml-foundations/06-transformer-and-bert-foundations.md): Bidirectional encoders vs autoregressive decoders, [CLS] vs mean token pooling, and representation geometry.
  - [`07-decoding-mechanics.md`](./01-llm-and-ml-foundations/07-decoding-mechanics.md): Logits-to-tokens pipeline; Softmax temperature scaling, Top-K truncation, Top-P (nucleus) cumulative mass filtering, greedy decoding limits.
  - [`08-context-windows-and-limits.md`](./01-llm-and-ml-foundations/08-context-windows-and-limits.md): Context windows, Rotary Position Embedding (RoPE) complex rotation derivation, YaRN, Needle-in-a-Haystack benchmark, 'Lost in the Middle', attention dilution, and KV-cache scaling.
  - [`09-hallucinations-and-uncertainty.md`](./01-llm-and-ml-foundations/09-hallucinations-and-uncertainty.md): Parametric vs contextual memory, cross-entropy likelihood vs factual veracity, epistemic vs aleatoric uncertainty, Expected Calibration Error (ECE), semantic entropy, and runtime mitigation.
  - [`10-structured-outputs.md`](./01-llm-and-ml-foundations/10-structured-outputs.md): Grammar-constrained decoding (CFGs/DFAs), dynamic logit masking (-inf clamp), token jumping, and Pydantic schema validation at inference time.

---

### Domain 02: Embeddings, Search and RAG
*Goal: Design and defend deterministic, high-recall retrieval pipelines under production scale and latency constraints.*

- **Directory:** `02-embeddings-search-and-rag/` (10 Modules)
- **All Modules:**
  - [`01-rag-architecture.md`](./02-embeddings-search-and-rag/01-rag-architecture.md): Offline ingestion vs online query serving lifecycles, immutable data boundaries, tenant isolation filters, 2026 RAG taxonomy decision matrix, Bi-Temporal versioning, and Federated Cross-Silo retrieval.
  - [`02-document-parsing.md`](./02-embeddings-search-and-rag/02-document-parsing.md): Layout-aware extraction, table linearization (HTML/Markdown), bounding box header-cell association.
  - [`03-chunking-strategies.md`](./02-embeddings-search-and-rag/03-chunking-strategies.md): Fixed, recursive character, semantic, and parent-child chunking; precision vs recall boundary trade-offs.
  - [`04-embeddings-and-vector-search.md`](./02-embeddings-search-and-rag/04-embeddings-and-vector-search.md): Cosine similarity, Dot product, Euclidean distance geometry, L2 normalization, dimensional curse.
  - [`05-retrieval-and-ann.md`](./02-embeddings-search-and-rag/05-retrieval-and-ann.md): HNSW graph skip lists (M, efConstruction) vs IVF Voronoi cells; BM25 lexical search and Reciprocal Rank Fusion (RRF).
  - [`06-rag-troubleshooting.md`](./02-embeddings-search-and-rag/06-rag-troubleshooting.md): 7-stage root-cause failure attribution playbook for RAG incidents.
  - [`07-query-transformation.md`](./02-embeddings-search-and-rag/07-query-transformation.md): Pre-retrieval query rewriting, expansion, Hypothetical Document Embeddings (HyDE), Multi-Query, Step-Back prompting, and sub-question decomposition.
  - [`08-advanced-rag.md`](./02-embeddings-search-and-rag/08-advanced-rag.md): Control-flow taxonomy (Iterative vs CRAG vs Agentic RAG), Self-RAG reflection tokens, Corrective RAG dual-threshold scoring, knowledge strip refinement, and web search fallback.
  - [`09-multimodal-colpali.md`](./02-embeddings-search-and-rag/09-multimodal-colpali.md): Multimodal RAG with ColPali; SigLIP + Gemma backbone, MaxSim late-interaction operator, patch-level multi-vector retrieval, and PLAID index compression.
  - [`10-graphrag.md`](./02-embeddings-search-and-rag/10-graphrag.md): Graph-based retrieval and Microsoft GraphRAG; entity/relationship extraction with gleaning, Leiden community detection, DRIFT search, RAPTOR knowledge pyramids, and Tri-Way Hierarchy comparison.

---

### Domain 03: AI Agents and Agentic AI
*Goal: Architect bounded autonomous loops, structured tool execution, and stateful memory systems.*

- **Directory:** `03-agents-and-agentic-ai/` (6 Modules)
- **All Modules:**
  - [`01-agentic-fundamentals-and-loops.md`](./03-agents-and-agentic-ai/01-agentic-fundamentals-and-loops.md): Workflow vs Autonomous Agent distinctions; ReAct loop (Thought → Action → Observation); complete execution traces.
  - [`02-tool-calling-runtime.md`](./03-agents-and-agentic-ai/02-tool-calling-runtime.md): Pydantic v2 schema enforcement, runtime interception, action proposal vs execution authorization.
  - [`03-planning-and-decomposition.md`](./03-agents-and-agentic-ai/03-planning-and-decomposition.md): Upfront planning (Plan-and-Solve) vs dynamic replanning (ReAct), LLM Compiler for parallel DAG tool execution, Kahn's cycle prevention, and compounding error cascades.
  - [`04-agent-state-and-memory.md`](./03-agents-and-agentic-ai/04-agent-state-and-memory.md): Decoupled 3-tier memory hierarchy (working context, episodic WAL, semantic vector recall), watermark-triggered compaction, and structured decision preservation.
  - [`05-bounded-autonomy-and-harness.md`](./03-agents-and-agentic-ai/05-bounded-autonomy-and-harness.md): Deterministic runtime harness, turn ceilings, progressive budget decay, semantic loop detection, asynchronous HITL approval gates.
  - [`06-agent-evaluations.md`](./03-agents-and-agentic-ai/06-agent-evaluations.md): Trajectory evaluation, step-level action precision/recall, Trajectory Efficiency Ratio (TER), Action DAG alignment, SWE-bench/WebArena benchmarking.

---

### Domain 04: Workflow Orchestration and Multi-Agent Systems
*Goal: Coordinate multi-agent topologies, durable state stores, and distributed failure recovery.*

- **Directory:** `04-workflow-orchestration-and-multi-agent-systems/` (5 Modules)
- **All Modules:**
  - [`01-orchestration-patterns-and-dags.md`](./04-workflow-orchestration-and-multi-agent-systems/01-orchestration-patterns-and-dags.md): Graph-based execution engines (LangGraph / State Machines), state schemas and reducers, parallel fan-out/fan-in, conditional edges, recursion caps, and state oscillation detection.
  - [`02-durable-execution-and-wal.md`](./04-workflow-orchestration-and-multi-agent-systems/02-durable-execution-and-wal.md): Write-Ahead Logging (WAL) for LLM agents, durable state checkpointing, two-phase mutation protocol, crash recovery, and deterministic 7-step replay.
  - [`03-advanced-agentic-orchestration.md`](./04-workflow-orchestration-and-multi-agent-systems/03-advanced-agentic-orchestration.md): Multi-agent topologies (Supervisor-Worker, Router, Handoffs, Consensus Swarms), durable state checkpointing, tool RAG for 50+ tools.
  - [`04-distributed-state.md`](./04-workflow-orchestration-and-multi-agent-systems/04-distributed-state.md): Centralized shared blackboard vs decentralized message-passing, Optimistic Concurrency Control (OCC) with version stamping, scoped projection lenses, tool race prevention, and O(N^2) token overhead.
  - [`05-failure-recovery-and-sagas.md`](./04-workflow-orchestration-and-multi-agent-systems/05-failure-recovery-and-sagas.md): Multiplicative failure math, deterministic idempotency keys, distributed Sagas with backward compensating transactions, and Full Jitter backoff.

---

### Domain 05: AI Protocols, Tool Integration and Interoperability
*Goal: Master wire protocols connecting agents to tools (MCP), other agents (A2A), and user interfaces (AG-UI).*

- **Directory:** `05-ai-protocols-and-interoperability/` (4 Modules)
- **All Modules:**
  - [`01-agentic-protocols-mcp-a2a.md`](./05-ai-protocols-and-interoperability/01-agentic-protocols-mcp-a2a.md): Three-tier protocol stack (Model Context Protocol, Agent-to-Agent, AG-UI); JSON-RPC 2.0 wire format, Host-Client-Server lifecycles, stdio vs SSE transports.
  - [`02-openapi-and-tool-schemas.md`](./05-ai-protocols-and-interoperability/02-openapi-and-tool-schemas.md): OpenAPI 3.1 ingestion, JSON Schema strictness (`strict: true`), CFG logit masking, and Tool RAG for 300+ enterprise endpoints.
  - [`03-streaming-and-transports.md`](./05-ai-protocols-and-interoperability/03-streaming-and-transports.md): Server-Sent Events (SSE) vs WebSockets, MCP stdio vs SSE/HTTP transports, client backpressure waterfalls, and `Last-Event-ID` offset resumption.
  - [`04-protocol-security.md`](./05-ai-protocols-and-interoperability/04-protocol-security.md): OAuth2 identity propagation (RFC 8693), Zero-Trust parameter validation boundaries, step-up approval challenges for destructive operations, W3C distributed trace propagation.

---

### Domain 06: Model Adaptation and Optimization
*Goal: Quantitatively evaluate and execute model adaptation: BERT pretraining, metric loss, SFT, and LoRA.*

- **Directory:** `06-model-adaptation-and-optimization/` (6 Modules)
- **All Modules:**
  - [`01-bert-pretraining.md`](./06-model-adaptation-and-optimization/01-bert-pretraining.md): BERT pretraining foundations; Masked Language Modeling (MLM), 80/10/10 masking rule, WordPiece tokenization, NSP ablation vs SOP, bidirectional attention vs causal decoders for search.
  - [`02-bi-encoders-and-cross-encoders.md`](./06-model-adaptation-and-optimization/02-bi-encoders-and-cross-encoders.md): Siamese dual-encoders vs full cross-attention rerankers; computational complexity (`O(N)` vs `O(N * L^2)`).
  - [`03-embedding-fine-tuning-and-triplet-loss.md`](./06-model-adaptation-and-optimization/03-embedding-fine-tuning-and-triplet-loss.md): Metric learning, Triplet Loss formulation (`L = max(0, d(a, p) - d(a, n) + m)`), margin tuning, BM25 hard-negative mining.
  - [`04-llm-fine-tuning-and-instruction-tuning.md`](./06-model-adaptation-and-optimization/04-llm-fine-tuning-and-instruction-tuning.md): SFT datasets, prompt token loss masking, AdamW 16-byte VRAM math, RAG vs Fine-Tuning trade-offs.
  - [`05-peft-lora-and-adapters.md`](./06-model-adaptation-and-optimization/05-peft-lora-and-adapters.md): LoRA decomposition math (`ΔW = (α/r)*B*A`), zero-latency weight folding, QLoRA 4-bit NormalFloat quantization.
  - [`06-model-selection.md`](./06-model-adaptation-and-optimization/06-model-selection.md): Total Cost of Ownership (TCO) break-even analysis: Prompting vs RAG vs LoRA vs Distilled SLMs.

---

### Domain 07: Evaluation, Observability and Reliability Engineering
*Goal: Measure and guarantee GenAI system quality, latency SLAs, and reliability using rigorous metrics.*

- **Directory:** `07-evaluation-observability-and-reliability/` (5 Modules)
- **All Modules:**
  - [`01-rag-evaluation.md`](./07-evaluation-observability-and-reliability/01-rag-evaluation.md): Component-wise RAG evaluation (Context Precision, Context Recall, Faithfulness, Answer Relevancy), golden test sets.
  - [`02-llm-as-judge.md`](./07-evaluation-observability-and-reliability/02-llm-as-judge.md): LLM-as-a-Judge architecture, position/verbosity/self-enhancement bias mitigation, Cohen's Kappa calibration, CI/CD PR gating.
  - [`03-agent-evals.md`](./07-evaluation-observability-and-reliability/03-agent-evals.md): Autonomous agent trajectory evaluation, step-level precision, schema validity, dead-end rates, path efficiency, deterministic sandbox rollbacks.
  - [`04-opentelemetry-tracing.md`](./07-evaluation-observability-and-reliability/04-opentelemetry-tracing.md): OpenTelemetry GenAI semantic conventions, parent-child span trees, TTFT vs TPOT latency breakdown, and tail-based sampling.
  - [`05-production-diagnosis.md`](./07-evaluation-observability-and-reliability/05-production-diagnosis.md): 15-minute root cause attribution playbook, decoupling rule, Mean Anchor Cosine Similarity (MACS) drift detection, and automated canary rollbacks.

---

### Domain 08: AI Security, Safety and Governance
*Goal: Secure AI systems against adversarial prompt injection, data poisoning, and unauthorized tool mutations.*

- **Directory:** `08-ai-security-and-governance/` (5 Modules)
- **All Modules:**
  - [`01-prompting-and-security.md`](./08-ai-security-and-governance/01-prompting-and-security.md): Direct jailbreaking vs indirect prompt injection, dual-LLM quarantine pipelines, delimiter isolation.
  - [`02-applied-production-systems.md`](./08-ai-security-and-governance/02-applied-production-systems.md): Defense-in-depth security architectures, input/output guardrail layers, production adversarial mitigations.
  - [`03-pii-redaction-and-isolation.md`](./08-ai-security-and-governance/03-pii-redaction-and-isolation.md): Ingestion PII redaction (NER + regex), cryptographic vs logical tenant isolation in vector stores, and centroid poisoning detection.
  - [`04-tool-authorization-sandboxing.md`](./08-ai-security-and-governance/04-tool-authorization-sandboxing.md): ABAC policy engine, AST SQL mutation inspection, Docker vs gVisor vs Firecracker microVM sandboxing, and Shannon entropy secret scrubbing.
  - [`05-governance-and-compliance.md`](./08-ai-security-and-governance/05-governance-and-compliance.md): Hash-chained immutable audit logging, GDPR Article 17 two-phase vector deletion, SafeTensors vs PyTorch pickle exploit defense, and EU AI Act / NIST AI RMF compliance.

---

### Domain 09: AI Platform Engineering and LLMOps
*Goal: Operate AI models as high-throughput, observable, resilient enterprise platform services.*

- **Directory:** `09-ai-platform-engineering-and-llmops/` (4 Modules)
- **All Modules:**
  - [`01-enterprise-gateway-cdc-evals.md`](./09-ai-platform-engineering-and-llmops/01-enterprise-gateway-cdc-evals.md): Pre-retrieval query engineering, real-time CDC sync via Debezium/Kafka, pass@k code evaluations, gateway cascades.
  - [`02-latency-optimization.md`](./09-ai-platform-engineering-and-llmops/02-latency-optimization.md): Waterfall latency profiling, TTFT optimization, parallel fan-out, token streaming with SSE, speculative decoding.
  - [`03-semantic-caching.md`](./09-ai-platform-engineering-and-llmops/03-semantic-caching.md): Exact SHA-256 Redis hash lookup vs vector semantic caching, cosine cliff thresholding, compound multi-tenant cache keys.
  - [`04-inference-infrastructure-vllm.md`](./09-ai-platform-engineering-and-llmops/04-inference-infrastructure-vllm.md): High-throughput serving with vLLM, iteration-level continuous batching, PagedAttention KV-cache management, RadixAttention.

---

### Domain 10: Advanced Applied AI
*Goal: Extend beyond basic text chat into vision-language models, speech, domain classification, and test-time compute.*

- **Directory:** `10-advanced-applied-ai/` (9 Modules)
- **All Modules:**
  - [`01-multimodal-vlms.md`](./10-advanced-applied-ai/01-multimodal-vlms.md): Vision Transformer patch projections, multimodal projection adapters (MLP vs Perceiver), dynamic AnyRes tiling, document understanding without traditional OCR, visual token cost economics.
  - [`02-speech-voice-agents.md`](./10-advanced-applied-ai/02-speech-voice-agents.md): Real-time conversational voice agents, sub-500ms mouth-to-ear latency budgets, VAD hangover endpointing, sentence clause chunking, WebRTC vs WebSockets, barge-in interruption and conversation context rollback.
  - [`03-structured-extraction.md`](./10-advanced-applied-ai/03-structured-extraction.md): Production structured extraction, Pydantic Instructor prompt-and-retry vs grammar-constrained decoding (DFAs, CFGs/EBNF), vocabulary Trie logit masking, throughput and memory implications under high concurrency.
  - [`04-genai-classification.md`](./10-advanced-applied-ai/04-genai-classification.md): Extreme class imbalance (fraud/claims), Platt scaling / temperature calibration, selective abstention thresholding.
  - [`05-contextual-retrieval-prompt-caching.md`](./10-advanced-applied-ai/05-contextual-retrieval-prompt-caching.md): Anthropic Contextual Retrieval, chunk prepending, provider prefix prompt caching vs gateway semantic caching.
  - [`06-cutting-edge-topics.md`](./10-advanced-applied-ai/06-cutting-edge-topics.md): GraphRAG, Direct Preference Optimization (DPO), DSPy declarative optimization, Activation-Aware Quantization (AWQ).
  - [`07-model-cascades.md`](./10-advanced-applied-ai/07-model-cascades.md): Model cascades, dynamic LLM routing, token-level uncertainty estimation (entropy, top-2 margin), early-exit monitors, and cost-quality Pareto optimization.
  - [`08-synthetic-data.md`](./10-advanced-applied-ai/08-synthetic-data.md): Synthetic data generation via Evol-Instruct, MinHash LSH deduplication, Model Autophagy Disorder (MAD) prevention, and anchor ratio verification.
  - [`09-test-time-compute-reasoning.md`](./10-advanced-applied-ai/09-test-time-compute-reasoning.md): Inference-time compute scaling (o1/o3/R1), Process Reward Models (PRMs) vs Outcome Reward Models (ORMs), MCTS reasoning trees.

---

### Domain 11: AI System Design and Enterprise Architecture
*Goal: Lead 45-to-60 minute Staff-level system design whiteboard interviews and defend complex architectural trade-offs.*

- **Directory:** `11-ai-system-design-and-enterprise-architecture/` (5 Modules)
- **All Modules:**
  - [`01-senior-transition-guide.md`](./11-ai-system-design-and-enterprise-architecture/01-senior-transition-guide.md): Architectural scenario translations for backend engineers: non-deterministic APIs, multi-tenancy, hardware memory math.
  - [`02-system-design-framework-and-tradeoffs.md`](./11-ai-system-design-and-enterprise-architecture/02-system-design-framework-and-tradeoffs.md): The 6-step system design interview delivery framework; 7 core trade-off axes; high-scale sizing worksheets; ADR authoring.
  - [`03-multi-tenant-rag-platform.md`](./11-ai-system-design-and-enterprise-architecture/03-multi-tenant-rag-platform.md): 50M-document architecture, Debezium/Kafka CDC ingestion, in-index bitset masking (Roaring Bitmaps), and BYOK cryptographic tenant isolation.
  - [`04-agentic-support-platform.md`](./11-ai-system-design-and-enterprise-architecture/04-agentic-support-platform.md): 500k inquiries/day customer support platform, dual-LLM quarantine, ABAC refund gates, and sub-500ms human handoff protocols.
  - [`05-asynchronous-task-engines.md`](./11-ai-system-design-and-enterprise-architecture/05-asynchronous-task-engines.md): Pull-based task engine absorbing 100k job surges, state store analysis (Redis vs DynamoDB vs Postgres), distributed Sagas with compensation, and circuit breakers.

---

### Domain 12: Interview Practice, System Design Case Studies & Mock Simulations
*Goal: Rehearse under realistic 45-min and 60-min live simulation conditions, master 50 Bar-Raiser defense probes, and grade responses against calibrated hiring scorecards.*

- **Directory:** `12-interview-practice-and-case-studies/` (12 Modules)
- **All Modules:**
  - [`01-round-1-rag-fundamentals.md`](./12-interview-practice-and-case-studies/01-round-1-rag-fundamentals.md): 45-minute live interview simulation on data parsing, chunking, vector geometry, and ANN indexing.
  - [`02-round-2-embeddings-and-llms.md`](./12-interview-practice-and-case-studies/02-round-2-embeddings-and-llms.md): 45-minute live interview simulation on BERT, bi/cross-encoders, triplet loss, LoRA, and decoding mechanics.
  - [`03-round-3-production-optimization.md`](./12-interview-practice-and-case-studies/03-round-3-production-optimization.md): 45-minute live interview simulation on Ragas evals, latency waterfalls, semantic caching, and classification.
  - [`04-senior-architect-mock-interview.md`](./12-interview-practice-and-case-studies/04-senior-architect-mock-interview.md): 60-minute Staff Architect whiteboard simulation on multi-tenant enterprise platforms.
  - [`05-case-study-insurance-claims-rag.md`](./12-interview-practice-and-case-studies/05-case-study-insurance-claims-rag.md): Architecture of a multi-tenant Health Insurance claims adjudication assistant processing 50M pages with HIPAA compliance.
  - [`06-case-study-production-incident-postmortem.md`](./12-interview-practice-and-case-studies/06-case-study-production-incident-postmortem.md): Severity-1 post-mortem: 8.2s latency spike and cross-tenant document leak caused by semantic cache collisions.
  - [`07-case-study-financial-dispute-classifier.md`](./12-interview-practice-and-case-studies/07-case-study-financial-dispute-classifier.md): High-throughput banking dispute classifier (250,000 req/day) with extreme class imbalance and abstention.
  - [`08-coding-katas.md`](./12-interview-practice-and-case-studies/08-coding-katas.md): Standalone pure Python katas for Reciprocal Rank Fusion, LoRA weight folding, and durable agent Write-Ahead Log replay with unit test suites.
  - [`09-failure-diagnosis-drills.md`](./12-interview-practice-and-case-studies/09-failure-diagnosis-drills.md): 5 production incident drills with raw telemetry logs, root cause analysis, and interview scripts.
  - [`10-bar-raiser-probes.md`](./12-interview-practice-and-case-studies/10-bar-raiser-probes.md): 50 aggressive Bar-Raiser defense probes spanning GPU physics, RAG, agents, MCP, evals, security, and serving economics.
  - [`11-scorecards-and-rubrics.md`](./12-interview-practice-and-case-studies/11-scorecards-and-rubrics.md): Staff & Senior hiring calibration rubrics across 5 evaluation dimensions, L5/L6/L7 leveling grid, and candidate debrief packets.
  - [`12-rapid-recall-cheatsheet.md`](./12-interview-practice-and-case-studies/12-rapid-recall-cheatsheet.md): 48-hour high-density cheat sheet with all hardware formulas, trade-off matrices, and 20 rapid-fire definition cards.
