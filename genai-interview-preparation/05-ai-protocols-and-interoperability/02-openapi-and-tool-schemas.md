# Module 02: Enterprise OpenAPI Ingestion, Schema Strictness, and Scalable Tool RAG

- **Track:** Domain 05: AI Protocols, Tool Integration and Interoperability
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 2.5 hours
- **Learning Priority:** P0: Essential Foundation
- **Depth Tier:** D3: Diagnose & Trade-offs / D4: Internal Mechanics
- **Interview Relevance:** Frequently Useful (Universal for Enterprise Agentic Systems and Microservice Integration)
- **Prerequisites:** Domain 03 Module 02 (Tool Calling & Schema Contracts), OpenAPI 3.0/3.1 specifications, JSON Schema 2020-12, Embeddings & Vector Search (Domain 02).
- **Authoritative Resources:**
  - [OpenAPI Specification v3.1.0](https://spec.openapis.org/oas/v3.1.0) - Schema Object & Parameter Marshalling (Verified: 2026-10-10)
  - [JSON Schema Specification Draft 2020-12](https://json-schema.org/draft/2020-12/json-schema-core.html) - Validation Keywords and Schema Strictness (Verified: 2026-10-10)
  - [OpenAI API Reference](https://platform.openai.com/docs/guides/structured-outputs) - Structured Outputs & JSON Schema Strict Mode (Verified: 2026-10-10)

---

### 1. Interview Question and Difficulty Tier

- **Primary Question:** *"How do you automatically convert enterprise OpenAPI 3.1 specifications into strongly typed LLM tool schemas with JSON Schema strictness, and how do you architect dynamic tool discovery when the enterprise catalog contains over 300 API endpoints?"*
- **Difficulty Tier:** Senior / Staff AI Engineer
- **Competencies Evaluated:** Schema Compilation & Transformation, Constrained Grammar Decoding (CFG logit masking), Context Window Budgeting & Attention Dilution, Tool RAG / Semantic Filtering, Type Coercion & Parameter Marshalling.

---

### 2. Interviewer's Intent

The interviewer is evaluating whether you can bridge existing enterprise backend architecture (REST/OpenAPI microservices) with modern LLM function-calling runtimes without incurring crippling token costs, latency spikes, or schema parsing failures:
- **What they are really probing:**
  1. *OpenAPI vs. LLM Tool Schema Reality:* Do you know that raw OpenAPI 3.0/3.1 specs cannot be dumped directly into an LLM prompt? Can you articulate how to resolve `$ref` pointers, prune internal metadata (`servers`, `responses`, `securitySchemes`), and merge path/query/body parameters into a unified object?
  2. *JSON Schema Strictness Mechanics:* Do you understand how constrained decoding (e.g., OpenAI Structured Outputs, vLLM XGrammar, Outlines) works? Do you know why strict mode requires `additionalProperties: false` on every object, demands that all keys appear in the `required` array, and handles optional parameters through nullable union types (`type: ["string", "null"]`)?
  3. *Scale Physics & Token Economics:* Do you recognize what happens when you have 300+ endpoints? Feeding 300 tool definitions into an LLM prompt consumes 90,000+ tokens of overhead on every turn, skyrockets Time-to-First-Token (TTFT), and degrades tool selection accuracy via attention dilution.
  4. *Tool RAG Architecture:* Can you design a two-stage retrieval pipeline (Domain Classifier/Router -> Hybrid BM25 + Vector Search over tool signatures -> Top-5 tools injected dynamically) that reduces prompt overhead by over 95%?
  5. *Parameter Marshalling & Execution Invariant:* Can you explain how the runtime takes the LLM's flat JSON argument object and maps values back to HTTP Path (`/wires/{wire_id}`), Query (`?expedite=true`), Header, and Request Body parameters deterministically?
- **Red Flags:** Suggesting to paste raw Swagger YAML files into the system prompt; claiming that modern 1M-token context windows eliminate the need for tool filtering; not knowing what JSON Schema strict mode enforces; claiming the LLM directly executes HTTP requests.
- **Green Flags:** Calculating exact token overhead formulas; detailing CFG logit masking; explaining nullable types for optional parameters; demonstrating attribute-based access control (ABAC) pre-filtering prior to semantic tool retrieval; separating parameter definition from runtime HTTP marshalling.

---

### 3. Concise Spoken Answer (30–90 Seconds)

> "Ingesting enterprise OpenAPI 3.1 specs into LLM tool schemas requires a three-stage architecture: **Schema Normalization**, **Strictness Compilation**, and **Dynamic Tool RAG**.
>
> First, our ingestion pipeline parses the OpenAPI document, recursively dereferences all `$ref` pointers with cycle detection, and extracts each operation into a tool signature. We merge path, query, and request body parameters into a unified JSON Schema object, pruning extraneous response schemas and server metadata.
>
> Second, to eliminate schema hallucinations and enable 100% reliable constrained grammar decoding, we compile the schema into **JSON Schema Strict Mode**: setting `additionalProperties: false` on all objects, placing every property into the `required` array, and representing optional fields as nullable type unions like `type: ['string', 'null']`.
>
> Third, for catalogs with 300+ endpoints, injecting all schemas into the prompt creates a catastrophic 100,000-token overhead, balloons Time-to-First-Token, and causes attention dilution. We resolve this by building **Tool RAG**: we index each tool's name, description, and parameter signatures into a hybrid sparse-dense vector index. At runtime, the user's intent is routed to the Top-5 most relevant tools, dynamically injecting only 1,500 tokens of schema context.
>
> Finally, our execution runtime takes the model's generated JSON arguments and marshals them back into their respective HTTP Path, Query, Header, and JSON body locations before executing the downstream microservice."

---

### 4. Detailed First-Principles Explanation

#### What It Is
An automated **OpenAPI-to-Tool Compiler and Gateway** is an infrastructure layer that translates standard REST API contracts (OpenAPI 3.0/3.1) into the constrained JSON Schema format required by LLM function-calling APIs (OpenAI, Anthropic, Gemini, and open-source vLLM runtimes). When paired with **Tool RAG**, it dynamically discovers, selects, and injects only the relevant subset of tools into the LLM context for each interaction turn.

#### Why It Exists: The Impedance Mismatch Between REST and Probabilistic LLMs
Enterprise architectures rely on OpenAPI specifications to document hundreds of microservice endpoints. However, feeding these specifications directly into language models creates four critical points of failure:
1. **Context Window Saturation:** A typical production OpenAPI spec containing 300 endpoints averages 350 tokens per operation when fully described. Ingesting the entire spec consumes over 105,000 prompt tokens per turn. Even with large context windows, processing 105,000 tokens on every conversational turn incurs extreme financial cost and adds 2 to 4 seconds of Time-to-First-Token (TTFT) prefill latency.
2. **Attention Dilution and Selection Noise:** LLMs suffer from "needle-in-a-haystack" degradation when choosing between dozens of similar function descriptions. When 300 tools sit in the prompt, the model frequently confuses semantically adjacent operations (e.g., `cancel_payment`, `void_transaction`, and `refund_order`), picking the wrong tool or hallucinating blended arguments.
3. **Grammar Masking Incompatibilities:** Modern LLM inference engines use **Constrained Decoding** (Context-Free Grammar / CFG logit masking) to guarantee that model outputs parse as valid JSON. These engines require strict, unambiguous schemas. Standard OpenAPI specs often contain features that break CFG compilers: recursive `$ref` cycles, polymorphic `anyOf`/`oneOf` unions, and implicit optional parameters without explicit schemas.
4. **Transport Disconnection:** An LLM generates a single flat JSON object of arguments (e.g., `{"account_id": "ACC-101", "status": "active"}`). The model does not know that `account_id` belongs in the URL path (`/accounts/{account_id}`) while `status` belongs in the query string (`?status=active`). A deterministic runtime marshaller must bridge this gap.

#### Terminology Onboarding for Backend Engineers
- **OpenAPI 3.1 vs. OpenAPI 3.0:** OpenAPI 3.1 fully aligns with JSON Schema Draft 2020-12, allowing native type arrays (`type: ["string", "null"]`). OpenAPI 3.0 used an extended subset of JSON Schema Draft 4/5 with a custom `nullable: true` modifier, requiring normalization before conversion.
- **JSON Schema Strictness (`strict: true`):** A configuration flag enforced by OpenAI Structured Outputs and open-source engines (Outlines, vLLM XGrammar) that guarantees 100% structural compliance by masking invalid vocabulary tokens at the logits layer.
- **`additionalProperties: false`:** A JSON Schema constraint that forbids the model from outputting extra keys not explicitly defined in the schema.
- **Tool RAG (Dynamic Tool Retrieval):** The technique of embedding tool metadata (names, descriptions, parameter names) into a vector and sparse search index, retrieving only the Top-K most relevant tools based on the user's conversational intent.
- **Parameter Marshalling:** The process of taking the validated JSON object emitted by the LLM and decomposing its keys into HTTP Path parameters, Query parameters, Request Headers, and JSON Request Bodies.

#### When to Use vs. When NOT to Use
- **Use Static Tool Ingestion (< 15 Tools):** If your agent specializes in a tightly scoped domain with under 15 distinct actions, compile them into strict JSON schemas and keep them permanently in the prompt. Dynamic retrieval overhead is unjustified.
- **Use Dynamic Tool RAG (> 30 Tools):** When integrating with an enterprise service mesh, ERP system, or API gateway hosting 30 to 1,000+ endpoints.
- **Do NOT Use Tool Calling for Bulk Data ETL:** Never use an LLM tool-calling loop to ingest 10,000 database rows token-by-token. Use deterministic backend data pipelines instead.

---

### 5. Internal Mechanics and Architecture

#### The 6-Stage Compilation and Execution Pipeline

```text
Stage 1: Ingestion & Dereferencing
  OpenAPI 3.1 YAML/JSON -> Recursive $ref Dereferencer -> Cycle Breaker -> Pruned AST

Stage 2: Operation Extraction & Signature Compaction
  Extract operationId -> tool_name
  Extract summary + description -> tool_description
  Prune: responses, servers, securitySchemes, callbacks, x-internal tags

Stage 3: Strictness Compilation (Grammar Mask Readiness)
  Combine Path, Query, Header, and RequestBody schemas into unified parameters object
  Set additionalProperties: false on all object nodes
  Force all property keys into required: [...]
  Convert optional properties: type -> [type, "null"]

Stage 4: Tool Catalog Indexing (Tool RAG)
  Generate composite document: "{name} {description} {arg_names}"
  Index into Sparse Index (BM25) and Dense Vector Store (Text Embeddings)

Stage 5: Query Interception & Dynamic Injection
  User Prompt -> Embedding -> Hybrid Search (BM25 + Dense) -> Top-K Tools (k=5)
  Inject Top-K tool schemas into LLM Request Payload

Stage 6: Parameter Marshalling & Microservice Dispatch
  LLM emits JSON arguments -> Runtime validates schema -> Splits into Path/Query/Body
  Executes HTTP Request -> Captures Response -> Returns Observation to Context
```

#### Algorithmic State Transitions and Mathematical Token Economics

##### Token Overhead Formula and Cost Derivation
Let `N` be the total number of operations in the enterprise catalog, and let `T_i` be the prompt token footprint of tool schema `i`.

```text
Total_Monolithic_Overhead = Σ (i=1 to N) T_i
```

For a typical enterprise catalog with `N = 300` endpoints:
- Average tokens per tool definition (name, description, 4 parameters with descriptions, types, and constraints) = `350 tokens`.
- `Total_Monolithic_Overhead = 300 · 350 = 105,000 tokens`.

If your enterprise processes `100,000 agent requests per day`:
- Daily prompt tokens for schema overhead: `100,000 · 105,000 = 10,500,000,000 tokens (10.5 Billion tokens)`.
- At standard enterprise model pricing of `$2.50 per 1M input tokens`:
  - Daily cost: `10,500 · $2.50 = $26,250 per day` (`$787,500 per month`).
- Prefill Latency Penalty: Processing 105,000 prompt tokens on an 8-way H100 GPU cluster adds approximately `2,500ms to 4,000ms of Time-to-First-Token (TTFT)`.

##### Dynamic Tool RAG Reduction:
By implementing hybrid Tool RAG retrieving `k = 5` relevant tools:
- `Tool_RAG_Overhead = 5 · 350 = 1,750 tokens`.
- Daily prompt tokens: `100,000 · 1,750 = 175,000,000 tokens (175 Million tokens)`.
- Daily cost: `175 · $2.50 = $437.50 per day` (`$13,125 per month`).
- **Cost Reduction:** `98.33% savings` (Saving over `$770,000 per month`).
- **Latency Impact:** Vector search takes `~35ms`; TTFT drops from `3,500ms` down to `~280ms`.

##### Constrained Decoding (CFG Logit Masking)
When `strict: true` is enabled, the inference engine converts the compiled JSON Schema into an internal Deterministic Finite Automaton (DFA) or Context-Free Grammar (CFG).

At each autoregressive token generation step `t`:
```text
logits_masked(v) = logits(v)   if v in ValidNextTokens(State_t, CFG)
logits_masked(v) = -infinity   if v not in ValidNextTokens(State_t, CFG)
```
- If the model is currently generating a property key, tokens that do not match keys in the schema are masked to `-infinity`.
- If the schema specifies `type: "integer"`, token logits for alphabetical characters, quotes, or decimals are masked to `-infinity`.
- This mathematical guarantee ensures that the runtime receives **zero schema syntax errors** and **zero hallucinated fields**.

---

### 6. Architectural Workflow Diagram

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    subgraph Ingestion_Build_Time["🗄️ Build-Time: Schema Compilation & Catalog Indexing"]
        A["📄 Enterprise OpenAPI 3.1 Spec"] --> B["🔄 Recursive $ref Dereferencer\n& Cycle Breaker"]
        B --> C["⚙️ Strictness Compiler\n(additionalProperties: false, required, nullable)"]
        C --> D["🔍 Parameter Location Map\n(Path, Query, Header, Body)"]
        C --> E["🛠️ Tool Catalog Store\n(Hybrid BM25 + Vector Index)"]
    end

    subgraph Runtime_Query_Loop["🛠️ Runtime: Tool RAG & Execution Loop"]
        U["👤 User Prompt / Goal"] --> F["⚙️ Intent Embedder & Hybrid Retriever"]
        E -.->|Index Search| F
        F -->|Top-5 Schemas| G["🧠 LLM Request Payload\n(~1,750 tokens)"]
        G --> H["🧠 LLM Inference Engine\n(CFG Logit-Masked Sampling)"]
        H -->|Validated JSON Arguments| I["⚙️ Parameter Marshaller"]
        D -.->|Location Rules| I
        I -->|HTTP Request\nPath + Query + JSON Body| J["⚙️ Enterprise Microservice"]
        J -->|JSON Response| K["⚙️ Observation Formatter"]
        K -->|Context Append| G
    end

    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b
    style C fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100
    style E fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,color:#1b5e20
    style H fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,color:#4a148c
    style I fill:#fbe9e7,stroke:#d84315,stroke-width:2px,color:#bf360c
    style J fill:#ede7f6,stroke:#512da8,stroke-width:2px,color:#311b92
```

#### Diagram Walkthrough
At build time, the enterprise OpenAPI 3.1 document is parsed, its `$ref` pointers are recursively resolved, and each operation is compiled into a strict JSON Schema paired with parameter location metadata and indexed into a hybrid vector store. At runtime, the user prompt is queried against the Tool Catalog to dynamically retrieve only the Top-5 most relevant tools, which are injected into the LLM request. The model generates schema-conforming JSON arguments via logit-masked constrained decoding, which the Parameter Marshaller maps to HTTP Path, Query, and Request Body parameters before calling the downstream microservice.

---

### 7. Concrete Worked Example

#### Enterprise Commercial Banking: Wire Transfer Approval

Consider an enterprise treasury endpoint documented in an OpenAPI 3.1 specification.

#### 1. The Raw OpenAPI 3.1 Specification Snippet
```json
{
  "openapi": "3.1.0",
  "paths": {
    "/v1/treasury/wires/{wire_id}/approve": {
      "post": {
        "operationId": "approve_wire_transfer",
        "summary": "Approve Escrow Wire Transfer",
        "description": "Authorizes an outgoing commercial wire transfer exceeding compliance limits.",
        "parameters": [
          {
            "name": "wire_id",
            "in": "path",
            "required": true,
            "description": "Unique identifier of the wire transfer (e.g., WIRE-9981).",
            "schema": { "type": "string", "pattern": "^WIRE-[0-9]{4,8}$" }
          },
          {
            "name": "expedite",
            "in": "query",
            "required": false,
            "description": "Whether to request immediate Fedwire settlement.",
            "schema": { "type": "boolean" }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "type": "object",
                "required": ["approval_notes"],
                "properties": {
                  "approval_notes": { "type": "string", "description": "Auditor rationale." },
                  "override_limit": { "type": "number", "description": "Optional manager override limit." }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

#### 2. The Compiled Strict Tool Schema
Notice the transformation:
1. `additionalProperties: false` is injected.
2. All keys (`wire_id`, `expedite`, `approval_notes`, `override_limit`) are added to the `required` array.
3. Optional fields (`expedite` and `override_limit`) have their types expanded into nullable unions: `["boolean", "null"]` and `["number", "null"]`.

```json
{
  "type": "function",
  "function": {
    "name": "approve_wire_transfer",
    "description": "Approve Escrow Wire Transfer. Authorizes an outgoing commercial wire transfer exceeding compliance limits.",
    "strict": true,
    "parameters": {
      "type": "object",
      "properties": {
        "wire_id": {
          "type": "string",
          "pattern": "^WIRE-[0-9]{4,8}$",
          "description": "Unique identifier of the wire transfer (e.g., WIRE-9981)."
        },
        "expedite": {
          "type": ["boolean", "null"],
          "description": "Whether to request immediate Fedwire settlement."
        },
        "approval_notes": {
          "type": "string",
          "description": "Auditor rationale."
        },
        "override_limit": {
          "type": ["number", "null"],
          "description": "Optional manager override limit."
        }
      },
      "required": ["wire_id", "expedite", "approval_notes", "override_limit"],
      "additionalProperties": false
    }
  }
}
```

#### 3. LLM Generated Argument Payload
When the user says: *"Please approve wire transfer WIRE-7712 for immediate settlement. Rationale: Invoices match PO-9901."*

The model emits:
```json
{
  "wire_id": "WIRE-7712",
  "expedite": true,
  "approval_notes": "Invoices match PO-9901",
  "override_limit": null
}
```

#### 4. Runtime Parameter Marshalling to HTTP Request
The deterministic gateway intercepts the arguments and maps them according to the compiled location rules:
- **HTTP Method:** `POST`
- **Path Substitution:** `/v1/treasury/wires/{wire_id}/approve` -> `/v1/treasury/wires/WIRE-7712/approve`
- **Query String:** `?expedite=true`
- **Request Body (JSON):** `{"approval_notes": "Invoices match PO-9901"}` (omitting `null` fields)

The gateway dispatches the HTTP call to `https://api.internal.bank/v1/treasury/wires/WIRE-7712/approve?expedite=true` and returns the bank microservice's JSON response back into the agent context.

---

### 8. Alternatives and Trade-Offs

| Tool Architecture Strategy | Token Overhead (300 Tools) | Selection Recall@5 | TTFT Latency Impact | Schema Validation Failure Rate | Operational Complexity |
|---|---|---|---|---|---|
| **Monolithic Prompt Injection (All Schemas in Context)** | Extreme (~105,000 tokens) | Low to Moderate (68% - 74% due to attention dilution) | Severe (+2,500ms to 4,000ms prefill) | Low (if strict mode supported) | Minimal (No search infrastructure) |
| **Single-Stage Dense Vector Tool RAG** | Low (~1,750 tokens) | Moderate (82% - 87%, misses exact operation codes) | Minimal (+35ms vector search) | Low | Moderate (Requires embedding pipeline & vector DB) |
| **Two-Stage Hierarchical Hybrid Router (Recommended)** | Low (~1,750 tokens) | **High (98.4%+, BM25 catches codes, vectors catch semantic intent)** | Low (+50ms total routing time) | **Zero (Guaranteed via strict grammar masks)** | High (Requires classification router + hybrid search) |
| **Code-as-Tool / Dynamic SDK (Code Execution)** | Medium (~5,000 tokens for SDK docs) | High (92% - 95%, model writes Python API calls) | High (+1,500ms code sandbox execution) | Medium (Python runtime syntax/logic errors) | Very High (Requires sandboxed Docker/gVisor runtime) |

---

### 9. Common Misconceptions

#### Misconception 1: "OpenAPI specifications can be fed directly into OpenAI or Anthropic tool APIs without modification."
- **❌ Inaccurate Candidate Statement:** *"I just parse the Swagger file using a library and pass the paths object directly as tools to the LLM."*
- **⚠️ Why It Is Technically Inaccurate:** Standard OpenAPI documents contain non-standard JSON schema keywords, external `$ref` pointers, separate path/query/body sections, multiple HTTP response status codes, and server URLs. None of these are supported by LLM function definitions. Furthermore, without converting optional fields to nullable types and setting `additionalProperties: false`, the schema cannot be compiled into strict constrained logit grammars.
- **✅ Technically Rigorous Delivery:** *"OpenAPI is an API documentation and client-generation standard, not an LLM tool contract. A production runtime must normalize OpenAPI specs: resolving `$ref` pointers, flattening path and query parameters into the request body schema, pruning response payloads, and enforcing JSON Schema strictness invariants before passing them to the model."*

#### Misconception 2: "Vector search with cosine similarity on tool descriptions is sufficient for Tool RAG."
- **❌ Inaccurate Candidate Statement:** *"We embed the user query and the tool descriptions using an embedding model and pick the top 5 tools using cosine similarity."*
- **⚠️ Why It Is Technically Inaccurate:** Dense embeddings excel at high-level semantic matching but fail completely on exact technical identifiers. If a user asks *"Run get_ledger_v2 for client CLI-981"*, dense embeddings may retrieve `get_account_balance` or `list_transactions` instead of `get_ledger_v2` because the semantic distance between banking terms is narrow.
- **✅ Technically Rigorous Delivery:** *"Pure dense vector retrieval suffers from high semantic drift on technical tool catalogs. A robust Tool RAG architecture must use Reciprocal Rank Fusion (RRF) combining dense embeddings with sparse BM25 search. BM25 guarantees exact keyword hits on operation names and technical error codes, while dense embeddings capture natural language intent."*

#### Misconception 3: "Enabling strict mode (`strict: true`) increases model inference latency."
- **❌ Inaccurate Candidate Statement:** *"Strict mode makes the model run more checks, which slows down generation speed."*
- **⚠️ Why It Is Technically Inaccurate:** Strict mode compiles the schema into a grammar constraint (DFA or pushdown automaton) ahead of generation. During autoregressive decoding, it merely applies a bitmask over the logits before sampling. The model generates *fewer* or *equal* tokens, and because invalid tokens are pruned immediately, it never spends time exploring invalid branches or emitting formatting errors.
- **✅ Technically Rigorous Delivery:** *"Strict mode has zero negative impact on token generation speed (Time-Per-Output-Token / TPOT). The grammar is compiled upfront, and per-token logit masking takes microseconds. In fact, strict mode reduces total latency by completely eliminating downstream JSON parsing retries and correction turns."*

#### Misconception 4: "The LLM understands how to place parameters into HTTP headers or URL paths."
- **❌ Inaccurate Candidate Statement:** *"The model sees the OpenAPI parameter in='path' tag, so it formats the HTTP request properly."*
- **⚠️ Why It Is Technically Inaccurate:** The LLM does not generate HTTP requests; it generates a flat key-value JSON string corresponding to the tool call's `arguments` field. It has no concept of HTTP serialization, header encoding, or URI path replacement.
- **✅ Technically Rigorous Delivery:** *"The LLM is an action-proposal reasoning engine, not an HTTP client. It emits a single JSON object. The host application runtime retains a metadata mapping compiled during ingestion that associates each property name with its HTTP location (`path`, `query`, `header`, or `body`) and deterministically handles URL templating and header construction."*

---

### 10. Failure Modes and Debugging Approach

#### Comprehensive Failure Taxonomy

```text
Failure Mode 1: Circular $ref Infinite Recursion
  - Symptom: Gateway process crashes with RecursionError or MemoryError during spec ingestion.
  - Cause: OpenAPI spec has recursive models (e.g., Folder contains Array of Folders).
  - Remediation: Implement a visited-nodes registry during dereferencing; replace recursive branches
    at depth > 2 with generic untyped object schemas or shallow references.

Failure Mode 2: Tool Selection Collision (Semantic Aliasing)
  - Symptom: Agent invokes 'cancel_order' when the user explicitly asked to 'refund_order'.
  - Cause: Two tools have overlapping semantic descriptions and identical parameter names.
  - Remediation: Inject negative discriminators in tool descriptions:
    "Use cancel_order ONLY before shipment. Use refund_order ONLY after delivery."

Failure Mode 3: Strict Mode Compilation Failure on Polymorphic Unions
  - Symptom: LLM Gateway returns 400 Bad Request: "Schema invalid: anyOf is not supported in strict mode".
  - Cause: OpenAPI spec uses polymorphic inheritance or freeform anyOf/oneOf types without discriminators.
  - Remediation: Flatten polymorphic objects into explicit discriminated schemas, or split the endpoint
    into multiple discrete tool signatures (e.g., pay_with_card vs. pay_with_ach).

Failure Mode 4: Path Parameter Injection / Encoding Failure
  - Symptom: Backend service returns 404 Not Found or 500 Server Error on valid arguments.
  - Cause: Path parameters contain special characters (slashes, spaces) that are not URL-encoded,
    or parameter name in path template ({id}) does not match the operationId schema property (id).
  - Remediation: Enforce strict URL encoding via urllib.parse.quote() and validate path template tokens
    against schema properties during build-time compilation.
```

#### 15-Minute Diagnostic Playbook for Tool Selection Failures
1. **Minute 00–03 (Isolate Retrieval vs. Selection):** Check OpenTelemetry spans. Did the Tool RAG retriever return the expected tool in the Top-K list? If the tool is missing from Top-K, the bug is in the retriever (BM25/vector weights); if the tool was present in the prompt but not chosen, the bug is in the LLM description or attention dilution.
2. **Minute 03–07 (Inspect Injected Schema Payload):** Dump the exact `tools` array sent to the LLM gateway. Verify that `strict: true` was accepted by the provider and that property descriptions have not been truncated by context budgets.
3. **Minute 07–11 (Check Semantic Embedding Score):** Run a standalone cosine similarity and BM25 score test between the user query and the target tool's signature. If the score is below the retrieval threshold, refine the tool's `summary` and `description` with explicit user intent keywords.
4. **Minute 11–15 (Validate Argument Marshalling):** Inspect the raw `arguments` JSON string emitted by the model against the backend HTTP request logged by the gateway. Verify that path variable substitution and query string encoding executed correctly without leaving unresolved `{param}` placeholders.

---

### 11. Security and Production Considerations

#### 1. Path Traversal and Server-Side Request Forgery (SSRF)
- **Vulnerability:** If an LLM parameter maps directly into an HTTP path (e.g., `GET /files/{filename}`), an attacker could inject prompt payloads such as: `"Read file ../../etc/passwd"`.
- **Mitigation:** The parameter marshaller must enforce regex validation and sanitize path parameters using strict whitelists before constructing the target URL. Never permit `/`, `\`, or `..` sequences in path variables.

#### 2. Attribute-Based Access Control (ABAC) Pre-Retrieval Filtering
- **Vulnerability:** If all 300 tools are indexed into a single shared vector store, an unprivileged user (e.g., a customer support agent) could retrieve and execute tools meant only for system administrators (e.g., `purge_customer_data`).
- **Mitigation:** Enforce **Pre-Retrieval Security Filtering**. Every tool signature in the vector database must be tagged with required roles, scopes, and tenant identifiers. When the user issues a prompt, the Tool RAG query must apply a metadata filter:
  ```text
  retrieval_filter = {"role": {"$in": user_context.roles}, "tenant_id": user_context.tenant_id}
  ```
  Unauthenticated tools are physically excluded from the Top-K retrieval candidates and never reach the model prompt.

#### 3. Schema Sanitization and Information Leakage
- **Vulnerability:** Internal OpenAPI specs frequently contain proprietary staging URLs, internal IP addresses, developer comments (`TODO: fix SQL injection here`), and deprecated parameters.
- **Mitigation:** Build an automated sanitation pass during ingestion that strips all `x-internal`, `servers`, `contact`, and non-production metadata before generating embeddings or prompt schemas.

---

### 12. Evaluation Criteria and Relevant Metrics

| Evaluation Metric | Mathematical Definition / Objective | Target SLA | Measuring Harness |
|---|---|---|---|
| **Tool Selection Recall@5** | Number of test cases where the ground-truth tool is present in retrieved Top-5 divided by total test cases | `≥ 98.5%` | Golden Intent Test Suite (Synthetic & Production Traces) |
| **Strict Schema Compliance Rate** | Number of tool calls passing deterministic schema validation with zero retries divided by total tool calls | `100.0%` | Runtime Gateway Exception Monitoring |
| **Parameter Marshalling Accuracy** | Number of correctly marshalled HTTP requests divided by total valid tool calls | `≥ 99.8%` | Integration Test Harness |
| **Prompt Token Overhead Reduction** | `(1 - (Tokens_Retrieved / Tokens_Total_Catalog)) · 100` | `≥ 95.0%` | Gateway Token Usage Telemetry |
| **Time-to-First-Token (TTFT)** | Elapsed time from client request dispatch to arrival of the first generated stream token | `< 350 ms` (p95) | OpenTelemetry Distributed Spans |

---

### 13. Progressively Harder Follow-Up Questions

#### Question 1 (Mechanism Deep Dive): *"How does constrained logit decoding enforce JSON Schema strictness during autoregressive sampling, and what happens when the model's highest-probability token violates the schema?"*
- **Interviewer's Focus:** Probing understanding of the decoding loop and CFG masking.
- **High-Scoring Response Rubric:**
  - *Weak:* Says the model is just fine-tuned to output JSON, or that a regex checks the string after it finishes generating.
  - *Good:* Explains that invalid tokens are masked out using a grammar state machine before sampling.
  - *Bar-Raiser:* Details that the JSON Schema is compiled into a Deterministic Finite Automaton (DFA) or Context-Free Grammar. At each token step, the runtime determines the set of permissible next tokens in the tokenizer vocabulary. If the model's unconstrained argmax token is invalid (e.g., an alphabetical token when an integer is required), its logit is set to `-infinity`. The softmax is re-normalized across only the valid token subset, guaranteeing 100% structural validity with zero parsing failures.

#### Question 2 (Scale & Concurrency Stress): *"When scaling to 1,500 OpenAPI operations across 40 independent microservices, how do you handle tool discovery when a user's multi-step request requires chaining 3 tools across 3 different microservices?"*
- **Interviewer's Focus:** Dynamic multi-step tool retrieval vs. static single-turn retrieval.
- **High-Scoring Response Rubric:**
  - *Weak:* Recommends retrieving the top 20 tools on turn 1 and hoping all 3 needed tools are included.
  - *Good:* Proposes iterative retrieval where the agent re-queries the vector catalog after each tool result.
  - *Bar-Raiser:* Proposes a **Two-Tier Hierarchical Routing Architecture**: Tier 1 is a fast classifier / domain router that identifies relevant microservice domains (e.g., Billing + Shipping). Tier 2 runs dynamic Tool RAG per execution step. After Tool 1 executes, its observation is appended to the context, and the updated conversation trajectory is embedded to retrieve the appropriate next-step tools dynamically, ensuring the prompt never exceeds 5 to 8 tool schemas at any given turn.

#### Question 3 (Failure Recovery): *"A downstream microservice deploys a breaking change, renaming a required parameter in its OpenAPI spec. How do you prevent running agent workflows from failing in production without redeploying the agent fleet?"*
- **Interviewer's Focus:** Schema versioning, contract drift, and backward-compatible parameter mapping.
- **High-Scoring Response Rubric:**
  - *Weak:* Says you have to update the agent code and redeploy immediately.
  - *Good:* Proposes automated CI/CD webhooks that re-index OpenAPI specs when microservices deploy.
  - *Bar-Raiser:* Implements an **API Gateway Semantic Compatibility Layer**: Tool schemas presented to the agent are versioned (e.g., `approve_wire_v1`). When the backend microservice introduces breaking parameter changes, the parameter marshaller utilizes a bidirectional mapping rule or fallback alias dictionary (`old_param -> new_param`). Furthermore, CI/CD contract tests flag breaking OpenAPI changes before deployment using tools like OpenAPI-diff, gating releases if agent schema contracts are breached.

#### Question 4 (Cost vs. Quality Trade-off): *"Your strict TTFT budget is 250ms. Hybrid Tool RAG takes 45ms and injecting 5 schemas adds 80ms of prompt prefill. If you must cut latency by 50%, what architectural trade-off do you make?"*
- **Interviewer's Focus:** Latency profiling, KV cache reuse, and schema compaction.
- **High-Scoring Response Rubric:**
  - *Weak:* Suggests switching to a smaller model without addressing schema mechanics.
  - *Good:* Suggests caching vector search results or reducing the number of retrieved tools from 5 to 2.
  - *Bar-Raiser:* Identifies that prompt prefill latency is heavily dictated by **KV-cache hits**. By pinning a common, curated core set of 3 tools at the beginning of the prompt, the gateway achieves 100% KV-cache reuse. For the remaining dynamic tools, we apply **Schema Compaction**: stripping all whitespace, renaming verbose property keys to short abbreviations in the prompt, and removing redundant descriptions. This slashes schema tokens by 60%, dropping prefill time while caching the vector embeddings in memory for single-digit millisecond retrieval.

#### Question 5 (Staff-Level System Invariant): *"How do you handle OAuth2 identity propagation and user-delegated permissions when an agent invokes an ingested OpenAPI tool on behalf of an end-user?"*
- **Interviewer's Focus:** Zero-Trust security, Token Exchange (RFC 8693), and preventing confused deputy attacks.
- **High-Scoring Response Rubric:**
  - *Weak:* Recommends having the agent use a shared master API key for all backend calls.
  - *Good:* Explains passing the user's JWT bearer token in the `Authorization` header during parameter marshalling.
  - *Bar-Raiser:* Forbids long-lived user tokens or shared credentials. Designs an **OAuth2 Token Exchange (RFC 8693)** pattern: The agent runtime holds a short-lived scoped agent identity. When executing a tool call, the runtime contacts the enterprise Identity Provider (IdP) presenting the user's session token and the agent's identity, requesting a down-scoped, ephemeral delegation token specifically targeted for the destination microservice's audience (`aud`). The parameter marshaller injects this ephemeral token, ensuring end-to-end auditability and preventing confused deputy privilege escalation.

---

### 14. Practical Exercise with Solution Rubric

#### Problem Scenario
Implement an end-to-end, zero-dependency Python solution that:
1. Ingests an OpenAPI 3.1 path operation and compiles it into a strict JSON Schema compliant with LLM tool-calling specifications (`additionalProperties: false`, all fields in `required`, optional fields converted to nullable types).
2. Implements a sparse BM25 `ToolRAGRouter` that indexes tool definitions and dynamically retrieves the Top-K relevant tools for a given user query.
3. Implements a `ParameterMarshaller` that validates model arguments and deterministically binds them to HTTP Path variables, Query parameters, and JSON Request Body.

#### Reference Implementation (Pure Python Standard Library)

```python
import json
import math
import re
from typing import Any, Dict, List, Optional, Tuple


class OpenAPIToToolConverter:
    """
    Ingests OpenAPI 3.1 path operations and compiles them into
    strongly typed LLM tool schemas with JSON Schema strictness.
    """
    @staticmethod
    def convert_operation(
        path: str,
        method: str,
        op_def: Dict[str, Any],
        component_schemas: Optional[Dict[str, Any]] = None
    ) -> Dict[str, Any]:
        component_schemas = component_schemas or {}
        operation_id = op_def.get("operationId", f"{method.lower()}_{path.replace('/', '_').strip('_')}")
        sanitized_name = re.sub(r"[^a-zA-Z0-9_-]", "_", operation_id)
        
        summary = op_def.get("summary", "")
        description = op_def.get("description", "")
        docstring = f"{summary}. {description}".strip(" .")
        
        properties: Dict[str, Any] = {}
        param_locations: Dict[str, str] = {}
        raw_required: List[str] = []
        
        # 1. Parse Path, Query, and Header Parameters
        for param in op_def.get("parameters", []):
            p_name = param["name"]
            p_in = param["in"]
            p_required = param.get("required", False)
            p_schema = param.get("schema", {"type": "string"}).copy()
            
            p_desc = param.get("description", "")
            if p_desc:
                p_schema["description"] = p_desc
                
            param_locations[p_name] = p_in
            if p_required:
                raw_required.append(p_name)
            properties[p_name] = p_schema

        # 2. Parse Request Body (JSON)
        req_body = op_def.get("requestBody", {})
        content = req_body.get("content", {})
        json_media = content.get("application/json", {})
        body_schema = json_media.get("schema", {})
        
        # Resolve $ref if present
        if "$ref" in body_schema:
            ref_name = body_schema["$ref"].split("/")[-1]
            body_schema = component_schemas.get(ref_name, {})
            
        if body_schema.get("type") == "object":
            body_props = body_schema.get("properties", {})
            body_required = body_schema.get("required", [])
            for b_name, b_schema in body_props.items():
                param_locations[b_name] = "body"
                if b_name in body_required or req_body.get("required", False):
                    raw_required.append(b_name)
                properties[b_name] = b_schema.copy()

        # 3. Enforce JSON Schema Strictness (strict: true invariants)
        # Rule A: additionalProperties must be explicitly False
        # Rule B: All properties must appear in the 'required' array
        # Rule C: Optional properties are represented as nullable union types: [type, 'null']
        strict_properties: Dict[str, Any] = {}
        all_prop_names: List[str] = list(properties.keys())
        
        for name, prop in properties.items():
            prop_copy = prop.copy()
            is_originally_required = name in raw_required
            p_type = prop_copy.get("type", "string")
            
            if not is_originally_required:
                if isinstance(p_type, list):
                    if "null" not in p_type:
                        p_type = p_type + ["null"]
                else:
                    p_type = [p_type, "null"]
                prop_copy["type"] = p_type
                
            strict_properties[name] = prop_copy

        return {
            "type": "function",
            "function": {
                "name": sanitized_name,
                "description": docstring,
                "strict": True,
                "parameters": {
                    "type": "object",
                    "properties": strict_properties,
                    "required": all_prop_names,
                    "additionalProperties": False
                }
            },
            "_metadata": {
                "path": path,
                "method": method.upper(),
                "locations": param_locations
            }
        }


class ToolRAGRouter:
    """
    Sparse BM25 semantic router for enterprise tool catalogs.
    Enables dynamic discovery across hundreds of endpoints without prompt bloat.
    """
    def __init__(self, k1: float = 1.5, b: float = 0.75):
        self.k1 = k1
        self.b = b
        self.tools: List[Dict[str, Any]] = []
        self.corpus: List[List[str]] = []
        self.doc_lens: List[int] = []
        self.avg_dl: float = 0.0
        self.df: Dict[str, int] = {}
        self.idf: Dict[str, float] = {}

    def _tokenize(self, text: str) -> List[str]:
        return [tok.lower() for tok in re.findall(r"[a-zA-Z0-9]+", text)]

    def index_tools(self, tools: List[Dict[str, Any]]) -> None:
        self.tools = tools
        self.corpus = []
        self.doc_lens = []
        self.df = {}
        
        for tool in tools:
            fn = tool["function"]
            # Build composite search document: name + description + parameter names
            text = f"{fn['name']} {fn['description']} {' '.join(fn['parameters']['properties'].keys())}"
            tokens = self._tokenize(text)
            self.corpus.append(tokens)
            self.doc_lens.append(len(tokens))
            seen = set(tokens)
            for tok in seen:
                self.df[tok] = self.df.get(tok, 0) + 1
                
        total_docs = len(tools)
        self.avg_dl = sum(self.doc_lens) / max(total_docs, 1)
        for tok, freq in self.df.items():
            self.idf[tok] = math.log(1.0 + (total_docs - freq + 0.5) / (freq + 0.5))

    def retrieve(self, query: str, top_k: int = 3) -> List[Dict[str, Any]]:
        query_tokens = self._tokenize(query)
        scores: List[Tuple[float, int]] = []
        
        for idx, doc_tokens in enumerate(self.corpus):
            doc_len = self.doc_lens[idx]
            term_freqs: Dict[str, int] = {}
            for t in doc_tokens:
                term_freqs[t] = term_freqs.get(t, 0) + 1
                
            score = 0.0
            for qt in query_tokens:
                if qt in term_freqs:
                    tf = term_freqs[qt]
                    denom = tf + self.k1 * (1.0 - self.b + self.b * (doc_len / self.avg_dl))
                    score += self.idf.get(qt, 0.0) * ((tf * (self.k1 + 1.0)) / denom)
            scores.append((score, idx))
            
        scores.sort(key=lambda x: x[0], reverse=True)
        return [self.tools[idx] for score, idx in scores[:top_k]]


class ParameterMarshaller:
    """
    Validates model arguments and marshals them into HTTP Path, Query, and Request Body.
    """
    @staticmethod
    def marshal(tool_def: Dict[str, Any], arguments: Dict[str, Any]) -> Dict[str, Any]:
        fn = tool_def["function"]
        metadata = tool_def["_metadata"]
        path_template = metadata["path"]
        method = metadata["method"]
        locations = metadata["locations"]
        properties = fn["parameters"]["properties"]
        
        path_params: Dict[str, str] = {}
        query_params: Dict[str, Any] = {}
        body_params: Dict[str, Any] = {}
        
        for name, value in arguments.items():
            if value is None:
                continue  # Omit nullable fields that the model evaluated to null
                
            loc = locations.get(name, "body")
            
            # Deterministic type checking
            expected_type = properties.get(name, {}).get("type")
            if expected_type:
                types = expected_type if isinstance(expected_type, list) else [expected_type]
                valid = False
                if "string" in types and isinstance(value, str):
                    valid = True
                elif "number" in types and isinstance(value, (int, float)):
                    valid = True
                elif "integer" in types and isinstance(value, int) and not isinstance(value, bool):
                    valid = True
                elif "boolean" in types and isinstance(value, bool):
                    valid = True
                elif "null" in types and value is None:
                    valid = True
                if not valid:
                    raise TypeError(f"Parameter '{name}' expected type {expected_type}, got {type(value).__name__}")
                    
            if loc == "path":
                path_params[name] = str(value)
            elif loc == "query":
                query_params[name] = value
            elif loc == "body":
                body_params[name] = value
                
        # Perform Path Template Substitution
        url = path_template
        for p_name, p_val in path_params.items():
            token_pattern = "{" + p_name + "}"
            if token_pattern not in url:
                raise ValueError(f"Path parameter '{p_name}' missing from path template '{path_template}'")
            url = url.replace(token_pattern, str(p_val))
            
        if "{" in url:
            raise ValueError(f"Unresolved path parameter remains in URL: {url}")
            
        return {
            "method": method,
            "url": url,
            "query_params": query_params,
            "body": body_params
        }


# ============================================================================
# Verification Suite
# ============================================================================

if __name__ == "__main__":
    print("Beginning OpenAPI Ingestion & Tool RAG Verification...")

    # 1. Define Sample OpenAPI Operations
    op_wire = {
        "operationId": "approve_wire_transfer",
        "summary": "Approve Wire Transfer",
        "description": "Authorizes an escrow wire transfer for treasury settlements.",
        "parameters": [
            {"name": "transfer_id", "in": "path", "required": True, "schema": {"type": "string"}},
            {"name": "notify_recipient", "in": "query", "required": False, "schema": {"type": "boolean"}}
        ],
        "requestBody": {
            "required": True,
            "content": {
                "application/json": {
                    "schema": {
                        "type": "object",
                        "required": ["reason"],
                        "properties": {
                            "reason": {"type": "string"},
                            "limit_increase": {"type": "number"}
                        }
                    }
                }
            }
        }
    }
    
    op_balance = {
        "operationId": "get_account_balance",
        "summary": "Fetch Account Balance",
        "description": "Retrieves current real-time ledger balance for a given commercial account.",
        "parameters": [
            {"name": "account_id", "in": "path", "required": True, "schema": {"type": "string"}},
            {"name": "include_pending", "in": "query", "required": False, "schema": {"type": "boolean"}}
        ]
    }

    # 2. Compile to Strict LLM Tool Schemas
    tool_wire = OpenAPIToToolConverter.convert_operation("/v1/transfers/{transfer_id}/approve", "POST", op_wire)
    tool_balance = OpenAPIToToolConverter.convert_operation("/v1/accounts/{account_id}/balance", "GET", op_balance)

    # Invariant Validations
    assert tool_wire["function"]["strict"] is True, "Strict mode must be True"
    assert tool_wire["function"]["parameters"]["additionalProperties"] is False, "additionalProperties must be False"
    assert set(tool_wire["function"]["parameters"]["required"]) == {"transfer_id", "notify_recipient", "reason", "limit_increase"}, "All fields must be required in strict mode"
    assert tool_wire["function"]["parameters"]["properties"]["notify_recipient"]["type"] == ["boolean", "null"], "Optional fields must be nullable unions"
    print("Schema strictness compilation invariants verified.")

    # 3. Test Tool RAG Router
    router = ToolRAGRouter()
    router.index_tools([tool_wire, tool_balance])
    
    retrieved = router.retrieve("Please approve wire transfer TX-8821 immediately", top_k=1)
    assert len(retrieved) == 1
    assert retrieved[0]["function"]["name"] == "approve_wire_transfer"
    print("Tool RAG semantic retrieval verified.")

    # 4. Test Parameter Marshalling
    mock_llm_args = {
        "transfer_id": "TX-8821",
        "notify_recipient": True,
        "reason": "Auditor verification confirmed",
        "limit_increase": None
    }
    
    marshaled = ParameterMarshaller.marshal(retrieved[0], mock_llm_args)
    assert marshaled["method"] == "POST"
    assert marshaled["url"] == "/v1/transfers/TX-8821/approve"
    assert marshaled["query_params"] == {"notify_recipient": True}
    assert marshaled["body"] == {"reason": "Auditor verification confirmed"}
    assert "limit_increase" not in marshaled["body"], "Nullable None values should be omitted from body"
    print("Parameter marshalling to HTTP Path, Query, and Body verified.")

    print("ALL TESTS PASSED CLEANLY!")
```

---

### 15. Rapid-Revision Notes

- **The OpenAPI Ingestion Problem:** Raw OpenAPI specs cannot be fed directly to LLMs due to unsupported constructs (`$ref`, polymorphism), prompt token bloat (100k+ tokens for 300 endpoints), and lack of parameter location awareness.
- **The Strict Mode Contract (`strict: true`):**
  - Requires `additionalProperties: false` on every object.
  - Requires all properties to be explicitly listed in the `required` array.
  - Handles optional parameters by converting their type into a nullable union: `type: ["string", "null"]`.
  - Enables logit-level CFG masking to guarantee 100% schema-valid JSON generation.
- **The Tool RAG Architecture:**
  - Index tool signatures (name + description + argument keys) into a hybrid sparse-dense index.
  - Dynamically retrieve only the Top-K (typically 3 to 5) tools per turn based on the user's immediate intent.
  - Slashes prompt overhead by over 95% and eliminates attention dilution.
- **Parameter Marshalling:** The LLM generates a single flat JSON argument dictionary; the deterministic runtime uses build-time metadata to separate values into HTTP Path (`/resource/{id}`), Query (`?key=val`), Header, and JSON Request Body.
- **Important Distinctions:**
  - *OpenAPI Specification vs. JSON Schema:* OpenAPI is an HTTP service contract; JSON Schema is a data validation standard. LLMs accept JSON Schema, not raw OpenAPI objects.
  - *Tool RAG vs. Document RAG:* Document RAG retrieves static unstructured text for knowledge; Tool RAG retrieves structured executable function definitions to empower the model's action reasoning.
- **Compact Mental Model:** *OpenAPI is the enterprise service directory; Strict JSON Schema is the compiler grammar; Tool RAG is the dynamic symbol table.*
- **5 Rapid-Recall Questions:**
  1. *Why does JSON Schema strict mode require all properties to appear in the 'required' array?* -> To prevent ambiguous branching in the compiled Context-Free Grammar; optional fields are marked required but typed as nullable unions (`["string", "null"]`).
  2. *What is the token overhead of 300 unpruned OpenAPI endpoints?* -> Approximately 105,000 prompt tokens per turn, costing upwards of $25,000/month at scale and adding 2 to 4 seconds of TTFT.
  3. *Why must Tool RAG use hybrid search (BM25 + Dense Vectors) instead of pure vector search?* -> Dense embeddings frequently miss exact operation names or technical codes (e.g., `get_ledger_v2`), whereas BM25 guarantees keyword precision.
  4. *What prevents path traversal attacks through LLM path parameters?* -> Deterministic regex validation and whitelist sanitization in the runtime's parameter marshaller before constructing URLs.
  5. *What does the runtime do with arguments that the model sets to 'null'?* -> Omits them from the marshalled HTTP JSON request body or query string, allowing backend default values to apply.
- **Spaced-Revision Checklist:**
  - [ ] 24 Hours: Explain the three rules of `strict: true` from memory.
  - [ ] 3 Days: Draw the data flow from user query to Tool RAG, LLM logit masking, and Parameter Marshalling.
  - [ ] 1 Week: Calculate the token savings of Tool RAG for 500 endpoints and defend hybrid search vs. pure dense vectors.
  - [ ] 1 Month: Re-implement `OpenAPIToToolConverter` and `ParameterMarshaller` in Python without references.
