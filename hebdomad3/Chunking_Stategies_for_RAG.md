# Chunking Strategies for RAG | Splitting Documents for Accurate Retrieval

Our RAG knowledge bases consisted of simple 6-line text files or clean JSON arrays where every single line represented one self-contained fact. Real-world documents, however, are never that neat—they arrive as **300-page novels, 794-page PDFs, or massive multi-thousand-line codebases**.

This module explores **Chunking**: the art and engineering of breaking large knowledge bases into optimal, embeddable pieces. Just like choosing between an array and a linked list in Data Structures & Algorithms (DSA), there is no single "best" chunking strategy—it depends entirely on your use case and data structure.

---

## 1. Project Overview & Key Objectives

- **Why Chunking Matters**:
  - Why you cannot embed an entire 300-page novel (100,000+ words, 20,000+ lines, 700+ paragraphs) into a single 384-dimensional vector.
  - Why arbitrary splitting (1 page, 2 pages, half page) breaks consistency.
- **The DSA Intuition**: Understanding why chunking is an engineering intuition built through experimentation rather than a one-size-fits-all formula.
- **The 4 Core Chunking Strategies**:
  1. **Fixed-Size Chunking** (`CharacterTextSplitter`)
  2. **Separator / Paragraph-Based Chunking** (`CharacterTextSplitter` with `\n\n`)
  3. **Recursive Character Splitting with Overlap** (`RecursiveCharacterTextSplitter`)
  4. **Semantic Chunking** (Meaning-based splitting)
- **Failure Modes & Edge Cases**:
  - **The Amusement Park Ride Analogy**: Why strict fixed-size limits destroy sentence meaning.
  - **Too Small vs. Too Big**: Losing context vs. diluting vector representations across 10+ concepts.
  - **The Shakespeare Problem**: Why uneven paragraph lengths (20 lines vs. 2,000 lines) break naive paragraph chunking.
- **Hands-On Implementation**:
  - Splitting text and code using `langchain-text-splitters`.
  - Observing **Chunk Overlap** in action.

---

## 2. Core Concepts & Chunking Strategies

### What is Chunking?

A **chunk** simply means a piece or portion (like a *chunk of land*). In RAG, **Chunking** is the process of dividing a large knowledge base into smaller, meaningful segments so that each segment can be converted into its own embedding vector and stored in a Vector Database.

```text
[ 300-Page Novel / Large Codebase ]
                │
                ▼  (Chunking Strategy)
   ┌────────────┼────────────┐
   ▼            ▼            ▼
[Chunk 1]   [Chunk 2]   [Chunk 3] ...
   │            │            │
   ▼            ▼            ▼
[Vec 1]     [Vec 2]     [Vec 3]   ──► Stored in Vector DB (e.g., Qdrant)
```

---

### Strategy 1: Fixed-Size Chunking

Splits text strictly every $N$ words or characters (e.g., every 50 words or 100 characters), regardless of punctuation or sentence boundaries.

#### The Amusement Park Ride Analogy
Imagine a ride with a strict 4-foot height limit. If a 6-foot person shows up, you don't saw them in half at the 4-foot mark! Fixed-size chunking is that rigid—it cuts right through the middle of words (e.g., splitting `"Windows"` in half) and sentences.

#### Why It Fails (Meaning Loss)
Consider this crucial sentence in a mystery novel:
> `"The man who did the crime was John."`

If your fixed limit cuts right after `"was"`:
- **Chunk 1**: `"The man who did the crime was"`
- **Chunk 2**: `"John."`

When a user asks **"Who did the crime?"**, Chunk 1 has the highest cosine similarity and gets sent to the LLM. Because `"John"` was severed into Chunk 2 (which has no similarity to `"crime"`), the LLM never receives the culprit's name and fails to answer.

- **Too Small** (e.g., 10 words): Leaves sentences incomplete and in suspense.
- **Too Big** (e.g., 5,000 words): Bundles 10 different plot twists or concepts into one chunk, making it impossible for a single embedding vector to represent all of them accurately.

---

### Strategy 2: Separator / Paragraph-Based Chunking

Splits text whenever a structural separator—such as a paragraph break (`\n\n`)—is encountered.

- **Advantage**: Keeps related sentences (like `"The man who did the crime was John."`) together in the same chunk.
- **Failure Mode (The Shakespeare Problem)**: Authors do not write uniform paragraphs for your RAG pipeline. One paragraph might be 20 lines (too small, containing trivial detail), while the next paragraph is 2,000 lines (too big, containing half a chapter). Modern splitters still enforce a `chunk_size` ceiling, which falls back to cutting oversized paragraphs mid-sentence.
- **In Code**: A function (`def sum(a, b): ...`) acts like a paragraph, which could be 7 lines or 700,000 lines long.

---

### Strategy 3: Recursive Character Splitting + Overlap

**Recursive Splitting** improves on paragraph splitting by using a **prioritized list of separators** alongside a `chunk_size` limit and `chunk_overlap`:

1. First, it tries to split on the highest-level separator (e.g., paragraph `\n\n`).
2. If a resulting piece is still larger than `chunk_size`, it recursively falls back to the next separator (e.g., full stop `.`, comma `,`, space ` `).
3. For **Code**, separators follow logical syntax boundaries (`def`, `:`, `if`, `else`, `{`).

#### How Chunk Overlap Solves Boundary Cuts
If a sentence still has to be split across two chunks, **Chunk Overlap** copies the last $K$ characters or words of Chunk 1 into the beginning of Chunk 2:

```text
Original Text: "The man who did the crime was John"

Chunk 1: "The man who did the"
Chunk 2: "who did the crime was John"   <-- 3-word overlap ("who did the")
```

By repeating boundary context across adjacent chunks, key entities are preserved even when a split occurs.

---

### Strategy 4: Semantic Chunking (Meaning-Based)

Instead of relying on fixed character counts or overlap windows, **Semantic Chunking** uses a model or tool to detect where the topic or meaning shifts.

**Example:**
Suppose a single paragraph in an Apple report reads:
> `"We launched iPhone 18 today. It has a 200MP camera. Apple's revenue went up by 18%."`

Even though these sentences sit side-by-side in the same paragraph:
- **Chunk 1 (Product Specs)**: `"We launched iPhone 18 today. It has a 200MP camera."`
- **Chunk 2 (Financials)**: `"Apple's revenue went up by 18%."`

---

### Comparison Summary

| Strategy | Splitting Rule | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Fixed-Size** | Strict count ($N$ chars/words) | Simple, predictable chunk sizes | Cuts words and sentences in half; destroys meaning |
| **Paragraph-Based** | Structural separator (`\n\n`) | Preserves natural paragraph meaning | Fails on uneven paragraphs (20 lines vs. 2,000 lines) |
| **Recursive + Overlap** | Prioritized separators (`\n\n`, `.`, `,`, ` `) + overlap | Balances size limits with natural boundaries; overlap protects context | Requires tuning `chunk_size` and `chunk_overlap` |
| **Semantic** | Topic / meaning shift detection | Highest semantic coherence per chunk | Slower; requires extra embedding/model passes to split |

---

## 3. Environment Setup & Installation

This project uses [`uv`](https://docs.astral.sh/uv/) for fast virtual environment and package management.

### Step 1: Initialize Workspace & Virtual Environment

```bash
# Navigate to your workspace
cd week3

# Initialize project folder
uv init day17-chunking
cd day17-chunking

# Create Python 3.11 virtual environment
uv venv --python 3.11

# Activate virtual environment
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1

# macOS / Linux:
source .venv/bin/activate
```

### Step 2: Install Dependencies

```bash
uv add langchain-text-splitters
```

---

## 4. Implementation Code (`chunking_demo.py`)

Save the following code as `chunking_demo.py`:

```python
"""
chunking_demo.py
Demonstrates Fixed-Size, Paragraph-Based, and Recursive Chunking (with Overlap)
using langchain-text-splitters.
"""

from langchain_text_splitters import (
    CharacterTextSplitter,
    RecursiveCharacterTextSplitter,
)

# Sample multi-paragraph mystery text
SAMPLE_TEXT = """The detective entered the silent room where the blood-stained letter that revealed the truth lay on the desk.

The man who did the crime was John. He had planned everything meticulously for weeks before disappearing into the night without leaving a single trace behind on the Windowsills or the wooden floor."""


def demo_fixed_size():
    print("=" * 75)
    print("1. FIXED-SIZE CHUNKING (separator='', chunk_size=100, overlap=0)")
    print("=" * 75)

    splitter = CharacterTextSplitter(
        separator="",
        chunk_size=100,
        chunk_overlap=0,
    )
    chunks = splitter.split_text(SAMPLE_TEXT)

    for idx, chunk in enumerate(chunks, start=1):
        print(f"\n[Chunk {idx}] (Length: {len(chunk)} chars):")
        print(repr(chunk))


def demo_paragraph_based():
    print("\n" + "=" * 75)
    print("2. PARAGRAPH-BASED CHUNKING (separator='\\n\\n', chunk_size=100, overlap=0)")
    print("=" * 75)

    splitter = CharacterTextSplitter(
        separator="\n\n",
        chunk_size=100,
        chunk_overlap=0,
    )
    chunks = splitter.split_text(SAMPLE_TEXT)

    for idx, chunk in enumerate(chunks, start=1):
        print(f"\n[Chunk {idx}] (Length: {len(chunk)} chars):")
        print(repr(chunk))


def demo_recursive_with_overlap():
    print("\n" + "=" * 75)
    print("3. RECURSIVE CHUNKING WITH OVERLAP (chunk_size=100, chunk_overlap=20)")
    print("=" * 75)

    splitter = RecursiveCharacterTextSplitter(
        chunk_size=100,
        chunk_overlap=20,
    )
    chunks = splitter.split_text(SAMPLE_TEXT)

    for idx, chunk in enumerate(chunks, start=1):
        print(f"\n[Chunk {idx}] (Length: {len(chunk)} chars):")
        print(repr(chunk))


if __name__ == "__main__":
    demo_fixed_size()
    demo_paragraph_based()
    demo_recursive_with_overlap()
```

---

## 5. What to Observe When Running

Run the script from your terminal:

```bash
python chunking_demo.py
```

1. **Fixed-Size**: Cuts strictly at 100 characters, slicing mid-word and mid-sentence.
2. **Paragraph-Based**: Respects the `\n\n` boundary for the first paragraph, but if a paragraph exceeds `chunk_size=100`, it still has to break it.
3. **Recursive + Overlap**: Automatically uses `\n\n`, `.`, and spaces in priority order. Notice how the last ~20 characters of one chunk appear at the start of the next chunk, preserving continuity.

---

## 6. Key Engineering Takeaways

1. **No Universal "Best" Strategy**: Never memorize one chunking method as "the best." Just like selecting a data structure in DSA, your chunking strategy depends on your document type (novels, legal PDFs, Python codebases, or transcripts).
2. **Chunking Directly Drives RAG Accuracy**: Poor chunking guarantees poor retrieval, no matter how powerful your LLM or Vector Database is.
3. **Experiment & Measure with RAG Eval**: Test different separators, `chunk_size` values, and `chunk_overlap` settings, then measure actual retrieval accuracy using RAG Evaluation (RAG Eval) pipelines.