# Module 03: Chunking Strategies & Boundary Effects

- **Track:** Round 1 (RAG Fundamentals)
- **Target Persona:** Senior Software Engineer / Lead transitioning to AI Engineering
- **Estimated Study Time:** 2.5 hours
- **Prerequisites:** Module 01 (RAG Architecture), Module 02 (Document Parsing)
- **Authoritative Resources:**
  - *Liu et al. (2023)* - [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172) - Sections 1–4 (Verified: 2026-10-10)
  - *Khattab & Zaharia (2020)* - [ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT](https://arxiv.org/abs/2004.12832) (Verified: 2026-10-10)

---

## A. Interview Question

> **"Compare fixed-size, recursive character, semantic, structure-aware, and parent-child chunking from first principles. How do chunk size and overlap create a tension between retrieval precision and recall, and under what conditions does fixed-size chunking actively damage retrieval quality?"**

- **Difficulty Tier:** Senior / Lead
- **Competency Evaluated:** Information Retrieval Trade-offs, Tokenization Mechanics, Boundary Effect Mitigation, Hierarchical Context Assembly.

---

## B. Short Interview-Ready Answer

### 1. 30-Second Spoken Pitch (The Opening Hook)
> "Chunking balances two opposing forces: **Retrieval Precision** (small chunks maximize vector specificity for accurate search) and **Synthesis Context Sufficiency** (large chunks give the LLM enough surrounding evidence to reason without hallucinating). Fixed-size chunking blindly splits text by character or token count, destroying quality by severing sentences mid-clause, breaking tables, and losing pronoun referents."

### 2. 60-Second Architectural Deep-Dive (Unpack If Not Interrupted)
> "To solve boundary degradation, we deploy specialized chunking algorithms:
> - **Recursive Character Chunking:** Uses a descending hierarchy of natural delimiters (paragraphs `\n\n`, lines `\n`, sentence punctuation, spaces) to preserve semantic coherence within a target token window.
> - **Semantic Chunking:** Computes embedding distances across a sliding window of adjacent sentences, breaking only when cosine similarity drops significantly.
> - **Structure-Aware Chunking:** Aligns boundaries with document AST sections (Markdown headers, legal clauses, XML tags).
> - **Parent-Child (Hierarchical) Chunking (The Production Standard):** We embed and search small **128-token child chunks** for pinpoint vector retrieval, but hydrate the enclosing **1,024-token parent chunk** into the prompt context for LLM synthesis."

### 3. Senior Bottom-Line
> "Never force your search unit and your context unit to be the same size; parent-child chunking decouples search precision from generation context."

---

## C. First-Principles Explanation

### 1. What Chunking Is and Why It Exists
Embedding models (like `text-embedding-3-small` or `BGE-large-en`) take a sequence of tokens and produce a **single fixed-size vector** (e.g., 1536 floating-point numbers). This vector is a mathematical point representing the *average semantic center of mass* of the text.

If you pass an entire 40-page document (30,000 tokens) into an embedding model:
1. **Information Dilution (The Pooling Bottleneck):** A single vector cannot represent 30 pages of disparate topics. The distinct details of Section 4.2 are averaged out and lost in high-dimensional noise.
2. **Context Window Exceeded:** Standard embedding models have strict token limits (typically 512, 2048, or 8192 tokens). Text beyond the limit is silently truncated.

Therefore, documents must be split into **retrieval-sized units (chunks)**.

---

### 2. The Core Tension: Retrieval Precision vs. Retrieval Recall

Chunking establishes an unavoidable fundamental trade-off:

```
┌────────────────────────────────────────────────────────────────────────┐
│               THE CHUNK SIZE PRECISION / RECALL TRADEOFF               │
├────────────────────────────────────┬───────────────────────────────────┤
│ SMALL CHUNKS (64 - 128 Tokens)     │ LARGE CHUNKS (1024 - 2048 Tokens) │
├────────────────────────────────────┼───────────────────────────────────┤
│ High Retrieval Precision           │ High Retrieval Recall             │
│ Low Context Sufficiency for LLM    │ Low Vector Specificity (Diluted)  │
│ High Risk of Context Fragmentation │ High LLM Generation Cost (High Cost) │
│ Fast Vector Search                 │ High Risk of Lost-in-the-Middle   │
└────────────────────────────────────┴───────────────────────────────────┘
```

- **If chunks are too small (e.g., 64 tokens):** The vector is hyper-focused on exact terms, yielding high search precision. However, when passed to the LLM, the chunk lacks the qualifying conditions, exceptions, or pronouns defined in neighboring sentences (Context Starvation).
- **If chunks are too large (e.g., 2048 tokens):** The chunk captures full context, but the vector is semantically diffuse. A query about a specific reimbursement limit score will be dragged down by the surrounding 2,000 tokens of generic policy text, causing the retriever to rank it below irrelevant shorter chunks.

---

### 3. Deconstruction of the 5 Chunking Strategies

#### Strategy 1: Fixed-Size Chunking
- **Mechanism:** Splits text strictly every `N` characters or tokens, with an overlap of `M` tokens (e.g., `chunk_size=500, overlap=50`).
- **Where It Fails:** It is completely oblivious to syntax. A cut can occur inside a negative phrase:
  - *Chunk 1:* `"...hospitalization expenses will be reimbursed, provided that the patient does not"`
  - *Chunk 2:* `"exceed the 30-day pre-existing condition limitation clause."`
  - *Result:* Chunk 1 retrieved in isolation conveys the exact opposite legal meaning.

#### Strategy 2: Recursive Character Chunking
- **Mechanism:** Attempts to split text using a prioritized list of natural linguistic delimiters:
  1. Primary: Paragraph breaks (`\n\n`)
  2. Secondary: Line breaks (`\n`)
  3. Tertiary: Sentence boundaries (`. `, `! `, `? `)
  4. Quaternary: Word boundaries (` `)
  5. Fallback: Character split (``)
- **Why It Works:** It preserves paragraphs and sentences intact wherever possible, falling back to lower-order separators only when a paragraph exceeds the maximum chunk budget.

#### Strategy 3: Semantic (Embedding-Distance) Chunking
- **Mechanism:**
  1. Split text into individual sentences.
  2. Compute an embedding vector for each sentence.
  3. Calculate the cosine distance between consecutive sentences `S_i` and `S_i+1`.
  4. Plot the distance curve across the document; whenever the distance spikes above a statistical threshold (e.g., the 90th percentile of distance deltas), place a chunk boundary.
- **Trade-off:** High computational cost during ingestion (requires an embedding forward pass for every single sentence), but produces semantically homogeneous topic units.

#### Strategy 4: Structure-Aware (AST-Based) Chunking
- **Mechanism:** Leverages document syntax trees (Markdown headers `#`, `##`, `###`, HTML `<div>`, `<table>`, or Python AST function definitions).
- **Why It Works:** A Markdown section titled `## Exclusions` becomes an atomic chunk. Chunks are self-contained logical units designed by the human author.

#### Strategy 5: Parent-Child (Hierarchical) Chunking
- **The Senior Architecture Standard:** Decouples the **search representation** from the **reasoning context**:
  1. The document is parsed into large **Parent Chunks** (e.g., 1024 tokens) capturing complete narrative sections.
  2. Each Parent is subdivided into small **Child Chunks** (e.g., 128 tokens) with UUID foreign-key links back to the parent.
  3. **Only Child Chunks are vectorized and indexed** in the vector database.
  4. At query time, the vector database finds the closest matching Child Chunk.
  5. The application extracts the `parent_id` from the metadata and hydrates the **Parent Chunk** into the LLM context window.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 400}} }%%
flowchart TD
    Doc["📄 Document: Section 4.2 Outpatient Care (1024 Tokens)"]
    Doc --> P1["📦 Parent Chunk #91;UUID: p_101#93; (1024 Tokens)"]
    
    P1 --> C1["🔹 Child 1 (128 Tok)\nVector Indexed"]
    P1 --> C2["🔹 Child 2 (128 Tok)\nVector Indexed"]
    P1 --> C3["🔹 Child 3 (128 Tok)\nVector Indexed"]
    P1 --> C4["🔹 Child 4 (128 Tok)\nVector Indexed"]

    User["🔍 Query: '$75 PT copay'"] -.->|Vector Match| C2
    C2 -.->|Hydrate Parent| P1
    P1 ==>|Injected into Context| LLM["🤖 LLM Context Window"]

    style Doc fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    style P1 fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    style C2 fill:#fff3e0,stroke:#e65100,color:#e65100
    style LLM fill:#f3e5f5,stroke:#7b1fa2,color:#4a148c
```

---

## D. Mental Model & Architecture

### The Software Engineering Analogy: Database Page Size & Secondary Indexing
Think of chunking like **Database Storage Architecture**:
- **Parent-Child Chunking** is identical to **Clustered vs. Secondary Non-Clustered Indexes**:
  - The **Child Chunk Vector** is the **Secondary Non-Clustered Index**: it contains a lightweight pointer optimized purely for high-speed lookup (dense vector search).
  - The **Parent Chunk** is the **Clustered Table Row**: it contains the full, heavy payload stored on disk that is fetched by primary key (`parent_id`) once the index identifies the match.
- **Fixed-Size Chunking** is like arbitrary fixed-size memory disk blocks that split a multi-byte UTF-8 string or database record across a block boundary, corrupting the record if read independently.

### Where the Analogy Breaks Down:
In a relational database, secondary keys are deterministic hashes. In Parent-Child chunking, child vectors are fuzzy projections. If multiple child chunks from the same parent match the top-K query, your retrieval logic must perform **Parent Deduplication** to prevent injecting duplicate 1024-token parent blocks into the LLM prompt.

---

## E. Concrete Enterprise Scenario: Banking Commercial Loan Agreement

### The Scenario
A credit risk officer asks:
> **User Query:** *"What are the liquidity ratio covenants for Project Apollo, and what is the penalty for default?"*

### The Document
A 90-page credit agreement contains Section 18.3:
```
Section 18.3 Financial Covenants: The Borrower shall maintain a Current Ratio of not less than 1.35:1.00 at all times.
[... 300 words detailing accounting definitions of current assets and liabilities ...]
Failure to maintain this ratio for two consecutive fiscal quarters constitutes an Event of Default under Section 21.1, triggering an immediate 300 basis-point interest rate surcharge and debt acceleration rights.
```

### Naive Fixed-Size Chunking (500 Characters, Zero Overlap)
- **Chunk 42:** Ends right after definitions: `"...Borrower shall maintain a Current Ratio of not less than 1.35:1.00 at all times."`
- **Chunk 43:** Starts at: `"Failure to maintain this ratio for two consecutive fiscal quarters constitutes an Event of Default..."`

### The Failure Case
1. The user query matches Chunk 42 with high similarity for "liquidity ratio". Chunk 42 is retrieved.
2. Chunk 43 (which contains the penalty) has lower semantic similarity to the query's opening terms and falls outside the top-3 retrieval cutoff.
3. The LLM receives Chunk 42 only and answers:
   > *"Borrower must maintain a Current Ratio of 1.35:1.00. The agreement does not specify a penalty for default in the provided text."*
4. **Impact:** The credit officer believes there are no contractual penalties, failing to trigger interest rate escalation in the servicing system.

### The Parent-Child Solution
1. Child Chunk 42_b (128 tokens) matches the query.
2. The system hydrates Parent Chunk 18.3 (1,200 tokens containing both the covenant and the default penalty clause).
3. The LLM accurately extracts both the 1.35 ratio AND the 300 bps penalty.

---

## F. Trade-offs and Architectural Alternatives

| Chunking Strategy | Vector Search Precision | Context Sufficiency | Ingestion Compute Cost | Implementation Complexity | Best Workload Fit |
|---|---|---|---|---|---|
| **Fixed-Size** | Low (Boundary cuts) | Moderate | Negligible (CPU slice) | Lowest | Simple raw text scratchpads, baseline benchmarks |
| **Recursive Character** | Moderate | Moderate | Negligible (Regex/string split) | Low | General prose, unstructured articles, blogs |
| **Semantic Distance** | High (Coherent topics) | Moderate | High (N sentence embeddings per doc) | High | Conversational transcripts, unstructured speech logs |
| **Structure-Aware** | High (Respects headings) | High | Low (AST parser) | Moderate | API documentation, Markdown repositories, legal policies |
| **Parent-Child (Hierarchical)** | Highest | Highest | Moderate (Dual chunk storage) | Moderate-High | Enterprise legal, banking, medical contracts |

---

## G. Senior-Engineer Perspective: Architecture & Operations

### 1. Token Counting vs. Character Counting: The Silent Trap
Never define chunk sizes in **characters** (e.g., `chunk_size = 1000`).
- Embedding models and LLMs operate strictly on **Tokens** (BPE / WordPiece).
- In standard English prose, 1 token `~=` 4 characters (0.75 words).
- In technical documents containing source code, chemical formulas, or tables with whitespace/pipes, token density fluctuates wildly: 1000 characters can easily expand into 600 tokens, blowing past a 512-token embedding model context window.
- **Mandate:** Always use the embedding model's actual tokenizer (e.g. `tiktoken` for OpenAI models, Hugging Face `AutoTokenizer`) to enforce chunk boundaries in **Token Units**.

### 2. Overlap Tuning: The Rule of 10%–20%
When using linear recursive chunking, chunk overlap prevents boundary severing:
- **Optimal Range:** 10% to 20% of chunk size (e.g., 512-token chunk `->` 50–75 token overlap).
- **Too Small (<5%):** Context severed at boundaries.
- **Too Large (>30%):** Massive index bloat (30% more vectors to store and search), duplicate retrieval results, and waste of LLM prompt token budgets.

### 3. Contextual Enrichment at Ingestion
Raw chunks lose global context when severed from the document. A chunk reading:
> *"The penalty is $500 per violation."*
does not state *what* document or section it came from.
- **Senior Solution (Contextual Chunking):** Prepend document metadata or a parent heading breadcrumb to the chunk text prior to embedding:
  ```
  [Document: OSHA Safety Handbook 2024 > Section 9: Hazardous Materials > Fines]
  The penalty is $500 per violation.
  ```
- This single engineering intervention increases retrieval recall by 15–30% without changing the embedding model.

---

## H. Common Interview Follow-ups

### Follow-up 1: "How do you systematically determine whether your production chunks are too small or too large using evaluation metrics?"
- **Interviewer's Goal:** Probing knowledge of RAG evaluation frameworks (Ragas).
- **Candidate Delivery:**
  > "We diagnose chunk size through the divergence between **Context Precision** and **Faithfulness**:
  > - **Chunks Too Large:** Context Precision drops because retrieved chunks contain high ratios of irrelevant text (low signal-to-noise ratio). LLM latency and cost increase.
  > - **Chunks Too Small:** Context Precision is high, but **Faithfulness and Answer Relevancy collapse** because the LLM is starved of context required to synthesize complete answers, leading to ungrounded claims or unnecessary refusals."

### Follow-up 2: "What is the 'Lost-in-the-Middle' phenomenon and how does chunk size selection interact with it?"
- **Interviewer's Goal:** Testing deep awareness of LLM attention dynamics.
- **Candidate Delivery:**
  > "Research by Liu et al. (2023) demonstrates that decoder attention mechanisms prioritize information located at the very beginning and very end of the prompt context window. Information placed in the middle experiences an attention dip of up to 30%.
  > If we use large chunks (e.g., 1024 tokens) and inject 10 chunks (10,000 tokens), critical facts placed in chunks 4, 5, and 6 are frequently ignored by the LLM. Using smaller chunks (256–512 tokens) and cross-encoder reranking ensures only the top 3–4 highly relevant chunks are placed in the prompt."

### Follow-up 3: "In Parent-Child chunking, how do you handle deduplication when 4 child chunks from the exact same parent document appear in the top-5 retrieval results?"
- **Interviewer's Goal:** Testing production query pipeline engineering.
- **Candidate Delivery:**
  > "If unhandled, retrieving 4 child chunks from the same parent will inject 4 identical 1024-token parent blocks into the prompt, burning 4,000 tokens on redundant text.
  > In our query serving pipeline:
  > 1. We group retrieved child chunks by their `parent_id` metadata tag.
  > 2. We sort the unique parent documents by the maximum similarity score of their constituent child chunks.
  > 3. We hydrate each unique parent exactly once into the prompt assembly engine, filling remaining context budget with the next highest-scoring distinct parent."

### Follow-up 4: "Why does Semantic Chunking have an `O(N)` embedding compute cost during ingestion, and how do you optimize it?"
- **Interviewer's Goal:** Testing algorithmic efficiency in ingestion systems.
- **Candidate Delivery:**
  > "Semantic chunking breaks a document into `N` sentences and computes an embedding vector for each to calculate pairwise cosine distance deltas. For a 10,000-word document, this requires ~500 embedding model forward passes.
  > We optimize this by:
  > 1. Batching sentence embedding calls in GPU vector batches (e.g., 64 sentences per batch).
  > 2. Using an ultra-lightweight, high-throughput sentence transformer (e.g., `all-MiniLM-L6-v2`) purely for boundary detection, while using our production high-dimension model (e.g., `text-embedding-3-large`) for the final chunk vector."

### Follow-up 5: "How does Late Interaction (such as ColBERT) differ conceptually from traditional chunking?"
- **Interviewer's Goal:** Probing knowledge of state-of-the-art retrieval architectures.
- **Candidate Delivery:**
  > "Traditional chunking compresses an entire multi-sentence passage into a single fixed vector (dense pooling). 
  > Late interaction models like ColBERT retain token-level embeddings for both query and document tokens. At retrieval time, ColBERT computes **MaxSim** (the sum of maximum cosine similarities between each query token and all document tokens). This eliminates the need for arbitrary chunk boundary cuts because token-level interactions are preserved without needing full cross-encoder latency."

---

## I. Common Mistakes and Misconceptions

### 1. The "Optimal Chunk Size" Myth
- ❌ **Inaccurate Candidate Statement:** *"The industry best practice for chunk size is 512 tokens with 50 tokens overlap."*
- ⚠️ **Why It Is Inaccurate:** There is no universal optimal chunk size. Optimal size is fundamentally governed by the **query type** and **document structure**:
  - Factoid lookups (e.g., "What is the phone number for customer claims?") thrive on 128-token chunks.
  - Complex legal synthesis (e.g., "Summarize the dispute resolution process") requires 1024-token chunks or parent-child expansion.
- ✅ **Technically Rigorous Delivery:** *"Chunk size is an empirical hyperparameter tuned against a domain evaluation set. We benchmark 128, 256, 512, and 1024-token variants, measuring Context Precision vs. Recall on domain golden queries."*

### 2. Character-Based Windowing on Token-Based Models
- ❌ **Inaccurate Candidate Statement:** *"We split our text into 500-character chunks using Python string slicing `text[i:i+500]`."*
- ⚠️ **Why It Is Inaccurate:** Slicing by character length cuts multi-byte UTF-8 sequences, severs words in half, and ignores tokenization density.
- ✅ **Technically Rigorous Delivery:** *"All chunk boundaries must be computed using token counts derived from the target embedding model's native tokenizer."*

### 3. The Overlap Hallucination Belief
- ❌ **Inaccurate Candidate Statement:** *"Increasing chunk overlap prevents the LLM from hallucinating."*
- ⚠️ **Why It Is Inaccurate:** Overlap only mitigates boundary cutoffs between consecutive chunks. It does not fix missing evidence, out-of-vocabulary terms, or poor retrieval rankings.
- ✅ **Technically Rigorous Delivery:** *"Overlap guarantees semantic continuity across neighboring splits. Hallucination prevention is governed by retrieval recall, relevance reranking, and grounded prompt constraints."*

---

## J. Practical Exercise: Parent-Child Chunking Engine (CoderPad Live Coding)

### The CoderPad Interview Challenge
In a live technical screening, you are asked:
> *"Implement a hierarchical sliding-window chunking engine in Python for enterprise document ingestion. Given a raw document string, partition it into large 1024-token Parent Chunks (with 128-token overlap), and subdivide each parent into 256-token Child Chunks (with 32-token overlap). Every child chunk must carry an immutable foreign-key reference (`parent_id`) to its enclosing parent."*

#### Algorithmic Complexity Constraints:
- **Time Complexity:** Must execute in linear `O(N)` time with respect to document token length.
- **Space Complexity:** Must allocate `O(N)` memory for the chunk data dictionaries.

#### Starter Skeleton (Practice First Before Looking at Solution):
```python
import uuid
from typing import List, Dict

class ParentChildChunker:
    def __init__(
        self,
        parent_size: int = 1024,
        parent_overlap: int = 128,
        child_size: int = 256,
        child_overlap: int = 32
    ):
        self.parent_size = parent_size
        self.parent_overlap = parent_overlap
        self.child_size = child_size
        self.child_overlap = child_overlap

    def _sliding_window(self, tokens: List[str], size: int, overlap: int) -> List[List[str]]:
        # TODO: Implement sliding window step = size - overlap
        # TODO: Return list of token slices
        pass

    def process_document(self, doc_text: str, doc_id: str) -> Dict[str, list]:
        # TODO: Tokenize text
        # TODO: Generate parents, assign UUID
        # TODO: Subdivide each parent into children stamped with parent_id
        pass
```

---

### Benchmark Solution & Verification Test Harness

```python
import uuid
from typing import List, Dict

class ParentChildChunker:
    def __init__(
        self,
        parent_size: int = 1024,
        parent_overlap: int = 128,
        child_size: int = 256,
        child_overlap: int = 32
    ):
        self.parent_size = parent_size
        self.parent_overlap = parent_overlap
        self.child_size = child_size
        self.child_overlap = child_overlap

    def _sliding_window(self, tokens: List[str], size: int, overlap: int) -> List[List[str]]:
        step = size - overlap
        if step <= 0:
            raise ValueError("Overlap must be strictly smaller than window size.")
        windows = []
        for i in range(0, len(tokens), step):
            window = tokens[i : i + size]
            if window:
                windows.append(window)
            if i + size >= len(tokens):
                break
        return windows

    def process_document(self, doc_text: str, doc_id: str) -> Dict[str, list]:
        # Note: In production, use tiktoken or AutoTokenizer. Here we use whitespace tokens for demo.
        tokens = doc_text.split()
        
        parents_output = []
        children_output = []

        # Step 1: Generate Parent Windows
        parent_token_windows = self._sliding_window(tokens, self.parent_size, self.parent_overlap)

        for p_idx, p_tokens in enumerate(parent_token_windows):
            parent_id = f"parent_{doc_id}_{p_idx}_{str(uuid.uuid4())[:8]}"
            parent_text = " ".join(p_tokens)
            
            parents_output.append({
                "parent_id": parent_id,
                "doc_id": doc_id,
                "text": parent_text,
                "token_count": len(p_tokens)
            })

            # Step 2: Subdivide this Parent into Child Windows
            child_token_windows = self._sliding_window(p_tokens, self.child_size, self.child_overlap)
            
            for c_idx, c_tokens in enumerate(child_token_windows):
                child_id = f"child_{parent_id}_{c_idx}"
                child_text = " ".join(c_tokens)
                
                # Children carry the foreign-key link to their parent
                children_output.append({
                    "child_id": child_id,
                    "parent_id": parent_id,
                    "doc_id": doc_id,
                    "text": child_text,
                    "token_count": len(c_tokens)
                })

        return {
            "parents": parents_output,      # Stored in Clustered Doc Store (PostgreSQL / MongoDB / S3)
            "children": children_output     # Vectorized & Indexed in Vector DB (HNSW)
        }

# Verification Run
if __name__ == "__main__":
    chunker = ParentChildChunker(parent_size=50, parent_overlap=10, child_size=15, child_overlap=3)
    dummy_text = " ".join([f"word_{i}" for i in range(120)])
    result = chunker.process_document(dummy_text, doc_id="contract_001")
    
    print(f"Generated {len(result['parents'])} parents and {len(result['children'])} children.")
    print("Sample Child Record:")
    print(result['children'][0])
```

---

## K. Revision Notes (Rapid-Recall Deck)

### Key Takeaways
1. **The Precision/Recall Paradox:** Small chunks give high vector search precision; large chunks give rich context for LLM generation.
2. **Fixed-Size is Fragile:** Slicing text blindly damages syntax, tables, and sentence meaning.
3. **Parent-Child Resolves the Tension:** Index small children for vector search; hydrate large parents into LLM prompt context.
4. **Contextual Prepending:** Prepend section breadcrumbs and document titles to raw chunk text before embedding to boost recall by 20%+.

### Important Distinctions
- **Token Count vs. Character Count:** Tokens are BPE subword units; characters are raw string bytes. 1000 characters `!=` 250 tokens in code or structured data.
- **Linear Chunking vs. Hierarchical Chunking:** Linear indexes and retrieves the exact same text block; Hierarchical indexes small child vectors but retrieves larger parent context blocks.

### Compact Mental Model
> *"Chunking is the database indexing strategy of RAG: child chunks are lightweight non-clustered secondary indices; parent chunks are the clustered table rows fetched on hit."*

### 5 Rapid-Recall Questions

1. **Q: Why does embedding a 30-page document as a single vector fail in vector search?**  
   *A:* Mean pooling compresses all 30 pages into a single point, averaging out specific factual details and diluting semantic signals into noise.

2. **Q: How does Recursive Character Chunking choose where to split text?**  
   *A:* It evaluates a priority hierarchy of separators (`\n\n` `->` `\n` `->` `. ` `->` ` `), splitting on the highest-level natural separator that fits within the token limit.

3. **Q: What is the primary operational overhead of Parent-Child chunking?**  
   *A:* It requires dual storage (vector index for children, key-value doc store for parents) and parent-id deduplication logic during prompt assembly.

4. **Q: How does the 'Lost-in-the-Middle' phenomenon dictate chunk count in prompts?**  
   *A:* LLM attention dips on facts in the middle of long contexts; passing 3–5 compact, highly relevant chunks outperforms passing 15 large chunks.

5. **Q: What should you do if an enterprise document contains a table during chunking?**  
   *A:* Treat the entire table as an atomic, non-splittable chunk, or linearize rows into self-contained key-value records with repeated column headers.

### Spaced-Revision Checklist
- [ ] **24 Hours After Study:** Explain the Parent-Child chunking data flow from memory.
- [ ] **3 Days After Study:** Deliver Section B (Short Spoken Answer) aloud in under 90 seconds.
- [ ] **7 Days After Study:** Review Section F (Trade-offs Table) and Section G (Contextual Prepending).
- [ ] **30 Days After Study:** Re-run the ParentChildChunker exercise in Section J.
