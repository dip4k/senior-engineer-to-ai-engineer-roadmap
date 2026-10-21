# Senior AI Engineering Interview Dependency Map & Concept Index

This document maps the architectural dependencies, technical prerequisites, and cross-cutting conceptual connections across the **12 Unified Interview Domains**. It is engineered strictly from the **interview perspective**: demonstrating how foundational questions lead directly into Staff-level system design follow-up probes.

---

## 🏛️ Interview Competency Prerequisite DAG

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph L1 ["Level 1: Core Technical Foundations"]
        direction LR
        D01["🧠 Domain 01: LLM & ML Foundations<br/>(Weights, Attention, Decoding, VRAM)"]
        D02["🔢 Domain 02: Embeddings, Search & RAG<br/>(Chunking, HNSW, BM25, RRF)"]
        D01 --> D02
    end

    subgraph L2 ["Level 2: Autonomous Agents & Protocols"]
        direction LR
        D03["🛠️ Domain 03: AI Agents & Agentic AI<br/>(ReAct Loops, Tool Use, Memory)"]
        D04["🤖 Domain 04: Workflow Orchestration<br/>(DAGs, WAL, Sagas, Supervisors)"]
        D05["🔌 Domain 05: AI Protocols & MCP/A2A<br/>(Wire Protocols, Schemas, Transports)"]
        D03 --> D04 --> D05
    end

    subgraph L3 ["Level 3: Production Operations, Security & Reliability"]
        direction LR
        D06["⚖️ Domain 06: Model Adaptation & LoRA<br/>(Bi/Cross-Encoders, SFT, VRAM)"]
        D07["📊 Domain 07: Evals & Observability<br/>(Ragas, OTel GenAI Spans)"]
        D08["🛡️ Domain 08: AI Security & Guardrails<br/>(Prompt Injection, Quarantine, ABAC)"]
        D09["⚡ Domain 09: Platform & LLMOps<br/>(AI Gateway, vLLM, Semantic Cache)"]
        D06 --> D07 --> D08 --> D09
    end

    subgraph L4 ["Level 4: Staff-Level Enterprise System Design & Capstone"]
        direction LR
        D10["⚙️ Domain 10: Advanced Applied AI<br/>(Multimodal, GraphRAG, Abstention)"]
        D11["🏢 Domain 11: AI System Design<br/>(High-Scale APIs, Multi-Tenant Platforms)"]
        D12["🎯 Domain 12: Interview Practice<br/>(Mock Simulations, 50 Bar-Raiser Probes)"]
        D10 --> D11 --> D12
    end

    L1 ==>|Builds Into| L2
    L2 ==>|Hardened By| L3
    L3 ==>|Synthesized In| L4

    style L1 fill:#f8f9fa,stroke:#455a64,stroke-width:2px,color:#263238
    style L2 fill:#f1f8e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    style L3 fill:#e8eaf6,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    style L4 fill:#fff8e1,stroke:#e65100,stroke-width:2px,color:#bf360c
```

---

## 🔬 Interviewer Probing Pathways: How Concepts Connect in Rounds

In senior and staff technical interviews, interviewers rarely ask isolated questions. They use candidate answers to initiate deep-dive probe sequences:

### Probe Sequence 1: The RAG Latency Waterfall
```text
Candidate proposes RAG pipeline
  └── Interviewer: "p95 latency is 4.8 seconds. Where is the time spent?" (Domain 09: Latency Waterfall)
        ├── If candidate says "LLM generation":
        │     └── Interviewer probes: "How do you optimize TTFT vs TPOT?" (Domain 01: KV-Cache & Domain 09: vLLM)
        │           └── Follow-up: "Can we use speculative decoding or prompt caching?" (Domain 09 & 10)
        └── If candidate says "Vector search":
              └── Interviewer probes: "Compare HNSW vs IVF indexing latency and RAM trade-offs." (Domain 02: ANN)
                    └── Follow-up: "Why not replace vector search with cross-encoders?" (Domain 06: Complexity)
```

### Probe Sequence 2: The Agentic Tool Authorization Dilemma
```text
Candidate proposes autonomous agent with tools
  └── Interviewer: "How does the agent decide to invoke the SQL mutation tool?" (Domain 03: ReAct & Tool Calling)
        ├── Interviewer probes: "What if untrusted retrieved text contains an injection?" (Domain 08: Prompt Injection)
        │     └── Candidate proposes: "Dual-LLM quarantine pipeline." (Domain 08)
        │           └── Interviewer probes: "What prevents the model from dropping the database anyway?"
        │                 └── Candidate proposes: "Deterministic ABAC Policy Engine intercepting calls." (Domain 08)
        └── Interviewer probes: "The network drops during payment execution. What happens?" (Domain 04: Orchestration)
              └── Candidate proposes: "Write-Ahead Log (WAL) event store with idempotency keys." (Domain 04)
```

### Probe Sequence 3: The Model Adaptation Decision Boundary
```text
Candidate recommends fine-tuning for domain jargon
  └── Interviewer: "Why fine-tune an LLM instead of using RAG?" (Domain 06: Model Selection Matrix)
        ├── Candidate clarifies: "RAG for factual knowledge, fine-tuning for style, grammar, and syntax."
        │     └── Interviewer probes: "Why not fine-tune embeddings with triplet loss instead?" (Domain 06: Triplet Loss)
        │           └── Follow-up: "What is the GPU memory breakdown for AdamW in full fine-tuning?" (Domain 06: VRAM)
        └── Candidate proposes: "LoRA parameter-efficient fine-tuning."
              └── Interviewer probes: "How does LoRA guarantee zero added serving latency?" (Domain 06: Weight Folding)
```

### Probe Sequence 4: The 2026 RAG Hierarchy & Temporal Governance
```text
Candidate proposes Hybrid RAG (HNSW + BM25 + RRF)
  └── Interviewer: "User asks a corpus-wide thematic summary across 1,000 files." (Domain 02: Hierarchy)
        ├── Candidate proposes: "RAPTOR tree abstraction or GraphRAG DRIFT search." (Domain 02: 10-GraphRAG)
        │     └── Interviewer probes: "How do you justify GraphRAG's 10x offline indexing cost?" (Domain 02: TCO Model)
        │           └── Candidate calculates: "C_total = C_ingestion + C_storage + (N_queries * C_query)..."
        └── Interviewer probes: "Policy was amended retroactively last week. How do you adjudicate claims as of loss date?"
              └── Candidate proposes: "Bi-Temporal RAG with Valid Time vs Transaction Time interval pre-filters." (Domain 02: 01-RAG)
```

---

## 🌐 Cross-Cutting Interview Concept Index

| Core Concept | Primary Domain | Interconnected Domains Tested in Follow-Up Probes |
|---|---|---|
| **Retrieval & RAG** | `Domain 02` | - `Domain 07`: Context Precision, Context Recall, Faithfulness (Ragas).<br/>- `Domain 08`: Vector poisoning and indirect prompt injection.<br/>- `Domain 09`: Accelerated via semantic caching and parallel fan-out.<br/>- `Domain 11`: Scaled to 50M+ documents with CDC synchronization and multi-tenant ACLs. |
| **Agent Autonomy & Tools** | `Domain 03` | - `Domain 04`: Coordinated via DAGs, state checkpoints, and Write-Ahead Logs.<br/>- `Domain 05`: Standardized via Model Context Protocol (MCP) JSON-RPC schemas.<br/>- `Domain 08`: Guarded by ABAC policy engines and Human-in-the-Loop approval gates.<br/>- `Domain 07`: Evaluated via trajectory step precision and tool argument correctness. |
| **Multi-Agent Coordination** | `Domain 04` | - `Domain 05`: Communicates across process boundaries via Agent-to-Agent (A2A) protocol.<br/>- `Domain 08`: Enforces least privilege per role boundary; prevents privilege escalation.<br/>- `Domain 09`: Monitored via OpenTelemetry distributed trace parent/child spans.<br/>- `Domain 11`: Implemented using durable message queues (Kafka) and Distributed Sagas. |
| **AI Gateway & Routing** | `Domain 09` | - `Domain 01`: Governed by token budgets, context limits, and decoding parameters.<br/>- `Domain 06`: Implements model cascades (small SLM -> large frontier model).<br/>- `Domain 07`: Tracks golden signals (TTFT, TPOT, token spend, error rates).<br/>- `Domain 08`: Enforces credential scrubbing, tenant rate limits, and egress controls. |
| **Classification & Abstention** | `Domain 10` | - `Domain 01`: Calibrated via temperature scaling and softmax logits.<br/>- `Domain 07`: Measured via precision-recall curves, F1-score, and cost matrices.<br/>- `Domain 08`: Prevents unauthorized automated decisions under EU AI Act High-Risk rules.<br/>- `Domain 11`: Integrated into asynchronous human review queues with SLA escalation. |
| **Semantic Caching** | `Domain 09` | - `Domain 02`: Employs vector distance metrics and cosine similarity thresholds.<br/>- `Domain 08`: High risk of cross-tenant data leaks; requires compound cryptographic keys.<br/>- `Domain 11`: Serves as the first line of defense to absorb 40%+ of traffic in 10k QPS systems. |

---

## 🎯 Interview Round Preparation Pathways

### Pathway A: 4-Week High-Yield Sprint
- **Week 1 (Knowledge Systems):** Domain 01 (Tokens, Attention, Decoding) & Domain 02 (RAG Fundamentals, Parsing, Chunking, HNSW/IVF, BM25, RRF).
- **Week 2 (Models & Agents):** Domain 06 (Bi/Cross Encoders, LoRA, VRAM math) & Domain 03 (ReAct Loops, Tool Schemas, Bounded Autonomy).
- **Week 3 (Ops & Security):** Domain 07 (Ragas Triad, OTel GenAI Spans, TTFT/TPOT), Domain 08 (Prompt Injection & Quarantine), Domain 09 (Gateway, Token-Bucket, Semantic Caching, vLLM).
- **Week 4 (System Design & Mocks):** Domain 11 (High-Scale System Design, Sizing Math), Domain 12 (Mock Interview Simulations & 50 Bar-Raiser Probes).

### Pathway B: 48-Hour Rapid Revision
- **Focus:** Memorize spoken 60-second answers, trade-off matrices, and high-probability follow-up defenses across the 12 domains.
- **Priority Files:** Read Section 3 (Spoken Answer), Section 8 (Trade-Offs), and Section 13 (Follow-Up Probes) across all modules.
