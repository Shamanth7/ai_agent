# Multi-Tenant RAG with Qdrant | HNSW, Payload Indexing & Metadata Filtering

We connected a local embedding pipeline to **Qdrant** using a flat `knowledge.txt` file. In real-world production systems, however, knowledge bases are rarely flat text files—they contain structured JSON metadata (categories, active/deprecated flags, timestamps, and tenant/company identifiers) and scale to millions of vectors.

This module dives into three production-grade RAG concepts:
1. **HNSW (Hierarchical Navigable Small World)**: How Qdrant searches millions of vectors in milliseconds instead of minutes.
2. **Metadata Filtering & Payload Indexing**: Implementing `must` (`AND`), `must_not` (`NOT`), and `should` (`OR`) filters to enable **Multi-Tenant RAG** (isolating data by company, category, or active status).
3. **Week 3 Minor Project Idea**: Building a **YouTube DSA Course Revisor** using transcript chunks, video URLs, and timestamps stored in Qdrant payloads.

---

## 1. Project Overview & Key Objectives

- **Qdrant Quick Recap**:
  - `Collection` = collection of `Points` (analogous to a SQL Table vs. Rows).
  - `Point` = `id` + `vector` (384-dimensional array) + `payload` (actual text and metadata).
  - `upsert` = upload + insert.
- **How Vector Search Scales (`HNSW`)**:
  - Why $O(N)$ linear search breaks at 10 crore (100M) vectors.
  - The **Bangalore to Delhi (Kalyan Jewellers) Analogy** for hierarchical graph navigation.
- **Production Data Formats (`knowledge.json`)**:
  - Transitioning from plain text lines to structured JSON objects with `text`, `category`, `is_active`, and tenant fields (e.g., `company`).
- **Payload Indexing & Filtering**:
  - Why `create_payload_index()` is required before filtering.
  - Filtering with `Filter`, `FieldCondition`, `MatchValue`, `must`, `must_not`, and `should`.
- **Groq Model Update**:
  - Migrating from decommissioned LLaMA models to Groq's recommended `openai/gpt-oss-120b` model.

---

## 2. Core Concepts & Architecture

### A. HNSW (Hierarchical Navigable Small World)

When Qdrant holds only 6 vectors, computing Cosine Similarity against every single vector (`Linear Search`) takes microseconds. However, if your database scales to **100 million (10 crore) vectors** of 384 dimensions each, linear search takes **5 to 20+ minutes per query**—completely unusable in production.

Qdrant solves this automatically under the hood using the **HNSW** algorithm.

#### The Kalyan Jewellers Analogy (Linear Search vs. HNSW)

Imagine you are in **Bangalore** and want to reach **Kalyan Jewellers in Connaught Place, Delhi**:

- **Linear Search (Brute Force)**:
  You step outside in Bangalore, walk into every shop on your street, and ask, *"Are you Kalyan Jewellers?"* After checking every street in Bangalore, you walk to the next city and check every single shop along the way to Delhi. You will eventually find it, but the process takes forever.
- **HNSW (Hierarchical Hops)**:
  1. **Hop 1**: Go straight from Bangalore to the **Airport** (skipping 100,000+ local shops at once).
  2. **Hop 2**: Fly directly to **Delhi Airport** (skipping crores of shops across all intermediate cities).
  3. **Hop 3**: Travel directly to **Connaught Place** (skipping another 100,000+ shops in Delhi).
  4. **Local Search**: Check the last 10–20 shops in Connaught Place and find Kalyan Jewellers immediately.

```text
LINEAR SEARCH (O(N)):
Query ---> [Check Vec 1] -> [Check Vec 2] -> ... -> [Check Vec 100,000,000]  (20+ mins)

HNSW GRAPH SEARCH (Sub-Linear):
Layer 2 (Coarse Regions)  : Query ---> [Jump to Target Region]
                                                 |
Layer 1 (Sub-Regions)     :                      v
                                       [Jump to Sub-Region]
                                                 |
Layer 0 (Local Neighbors) :                      v
                                       [Check Top Local Vectors] ---> Match! (ms)
```

*(Note: You do not need to implement HNSW manually in Python—Qdrant applies it automatically during `query_points`.)*

---

### B. Multi-Tenancy, Payload Indexing & Filtering

In production, documents carry metadata alongside text. Consider an HR knowledge base:
- Policies belong to categories (`leave`, `workplace`, `reimbursement`, `career`).
- Old policies get deprecated (`"is_active": false`, e.g., 12 days of leave from 2 years ago) while current ones remain active (`"is_active": true`, e.g., 24 days of leave).
- In a **Multi-Tenant** setup, a single Qdrant collection might store HR policies for multiple companies (`Google`, `Akamai`, `Microsoft`).

Instead of scanning all 10 million vectors (even with HNSW), **Metadata Filtering** narrows the search space *first*—searching only the matching subset (e.g., 10 vectors belonging to Akamai's active leave policies).

#### 1. Payload Indexing (`create_payload_index`)
Before Qdrant can filter on a field (such as `category`, `is_active`, or `company`), you must create a **Payload Index** on that field. Just like the index page of a dictionary, Qdrant pre-records which Point IDs belong to each field value (`reimbursement` -> Points 4, 5; `career` -> Point 6) so it doesn't have to scan payloads at query time.

#### 2. The Three Filter Operators

| Qdrant Filter Key | Logical Equivalent | Behavior |
| :--- | :---: | :--- |
| **`must`** | **`AND`** | **All** listed `FieldCondition`s must be true (e.g., `category == "reimbursement"` AND `is_active == True`). |
| **`must_not`** | **`NOT`** | **Excludes** any point matching the condition (e.g., exclude `category == "reimbursement"`). |
| **`should`** | **`OR`** | At least **one** of the listed `FieldCondition`s must be true. |

---

## 3. Environment Setup & Installation

This project uses [`uv`](https://docs.astral.sh/uv/) for fast virtual environment and package management.

### Step 1: Initialize Workspace & Virtual Environment

```bash
# Navigate to your workspace
cd hebdomad3

# Initialize project folder
uv init period16
cd period16

# Create virtual environment
uv venv

# Activate virtual environment
# Linux:
source .venv/bin/activate
```

### Step 2: Install Dependencies

```bash
uv add qdrant-client sentence-transformers groq python-dotenv
```

### Step 3: Configure Environment Variables

Create a `.env` file in the project root:

```env
GROQ_API_KEY=your_actual_groq_api_key_here
QDRANT_URL=your_qdrant_cluster_url_here
QDRANT_API_KEY=your_actual_qdrant_api_key_here
```

---

## 4. Implementation Code

### Step A: Prepare Structured Knowledge Base (`knowledge.json`)

Create a `knowledge.json` file in your project root:

```json
[
  {
    "text": "Employees receive 24 days of paid leave per year.",
    "category": "leave",
    "is_active": true
  },
  {
    "text": "Employees receive 12 days of paid leave per year.",
    "category": "leave",
    "is_active": false
  },
  {
    "text": "Employees can work from home on Mondays and Fridays.",
    "category": "workplace",
    "is_active": true
  },
  {
    "text": "The office provides a monthly internet stipend of ₹3000.",
    "category": "reimbursement",
    "is_active": true
  },
  {
    "text": "Travel expenses for client visits are reimbursed up to ₹5000 per trip.",
    "category": "reimbursement",
    "is_active": true
  },
  {
    "text": "Annual performance appraisals take place in the month of December.",
    "category": "career",
    "is_active": true
  }
]
```

*(Tip: To extend this to a multi-company tenant setup, add a `"company"` key such as `"Google"`, `"Akamai"`, or `"Microsoft"` to each JSON object and create a payload index for `"company"` as well.)*

---

### Step B: Filtered & Multi-Tenant RAG (`filtered_rag.py`)

Save the following code as `filtered_rag.py`:

```python
"""
filtered_rag.py
Demonstrates Qdrant Payload Indexing and Metadata Filtering (must, must_not, should)
for Multi-Tenant and Category-Isolated RAG pipelines.
"""

# ============================================================
# PART 1 — IMPORTS AND ENVIRONMENT
# ============================================================

import os
import json

from dotenv import load_dotenv
from qdrant_client import QdrantClient
from qdrant_client.models import (
    Distance,
    VectorParams,
    PointStruct,
    Filter,
    FieldCondition,
    MatchValue,
    MatchAny,
    PayloadSchemaType,
)
from sentence_transformers import SentenceTransformer
from groq import Groq

# Load variables from .env
load_dotenv()

QDRANT_URL = os.getenv("QDRANT_URL")
QDRANT_API_KEY = os.getenv("QDRANT_API_KEY")
GROQ_API_KEY = os.getenv("GROQ_API_KEY")


# ============================================================
# PART 2 — CONNECT TO QDRANT
# ============================================================

client = QdrantClient(
    url=QDRANT_URL,
    api_key=QDRANT_API_KEY
)

print("Connected to Qdrant Cloud!")


# ============================================================
# PART 3 — CREATE QDRANT COLLECTION & PAYLOAD INDEX
# ============================================================

COLLECTION_NAME = "knowledge_filter"
EMBEDDING_SIZE = 384


# Delete collection if it already exists
if client.collection_exists(COLLECTION_NAME):
    print(f"Deleting existing collection: {COLLECTION_NAME}")
    client.delete_collection(COLLECTION_NAME)


# Create collection
client.create_collection(
    collection_name=COLLECTION_NAME,
    vectors_config=VectorParams(
        size=EMBEDDING_SIZE,
        distance=Distance.COSINE,
    ),
)

print(f"Created collection: {COLLECTION_NAME}")
print(f"Vector size: {EMBEDDING_SIZE}")
print("Distance: COSINE")

# Index the 'category' field so Qdrant can filter on it efficiently
client.create_payload_index(
    collection_name=COLLECTION_NAME,
    field_name="category",
    field_schema=PayloadSchemaType.KEYWORD,
)


# ============================================================
# PART 4 — LOAD OUR STRUCTURED JSON KNOWLEDGE
# ============================================================

with open("knowledge.json", "r", encoding="utf-8") as f:
    documents = json.load(f)


# ============================================================
# PART 5 — CREATE EMBEDDINGS
# ============================================================

print("Loading embedding model...")

model = SentenceTransformer("all-MiniLM-L6-v2")  # 384 dimensions

print("Embedding model ready!")

texts = [document["text"] for document in documents]
embeddings = model.encode(texts)

print(f"Generated {len(embeddings)} embeddings")
print(f"Embedding size: {len(embeddings[0])}")


# ============================================================
# PART 6 — CREATE QDRANT POINTS
# ============================================================

points = []

for i in range(len(documents)):
    point = PointStruct(
        id=i + 1,
        vector=embeddings[i].tolist(),
        payload=documents[i]
    )
    points.append(point)


# ============================================================
# PART 7 — UPLOAD TO QDRANT
# ============================================================

client.upsert(  # upload + insert
    collection_name=COLLECTION_NAME,
    points=points
)

print(f"Uploaded {len(points)} documents to Qdrant!")


# ============================================================
# PART 8 — SEARCH QDRANT (UNFILTERED & FILTERED)
# ============================================================

def search(query, top_k=3):
    # Convert the question into an embedding
    query_vector = model.encode(query).tolist()

    # Search Qdrant for similar vectors
    results = client.query_points(
        collection_name=COLLECTION_NAME,
        query=query_vector,
        limit=top_k,
        with_payload=True,
    ).points

    return results


def search_with_filter(query, query_filter=None, top_k=3):
    query_vector = model.encode(query).tolist()

    results = client.query_points(
        collection_name=COLLECTION_NAME,
        query=query_vector,
        limit=top_k,
        with_payload=True,
        query_filter=query_filter,
    ).points

    return results


reimbursement_filter = Filter(
    must=[
        FieldCondition(
            key="category",
            match=MatchValue(value="reimbursement")
        )
    ]
)


# ============================================================
# PART 9 — TEST FILTERED SEARCH
# ============================================================

query = "How many vacation days do I get?"

results = search_with_filter(query, reimbursement_filter, top_k=3)

print("\nSearch results:")

for result in results:
    print(f"Score: {result.score:.3f}")
    print(result.payload["text"])
    print()


# ============================================================
# PART 10 — CONNECT TO GROQ
# ============================================================

groq_client = Groq(
    api_key=GROQ_API_KEY
)


# ============================================================
# PART 11 — ASK THE LLM
# ============================================================

def ask_llm(question, context):
    prompt = f"""
Answer the question using only the information provided below.

Context:
{context}

Question:
{question}

If the answer is not present in the context, say:
"I don't know based on the provided information."
"""

    response = groq_client.chat.completions.create(
        model="openai/gpt-oss-120b",
        messages=[
            {
                "role": "user",
                "content": prompt
            }
        ]
    )

    return response.choices[0].message.content


# ============================================================
# PART 12 — COMPLETE RAG PIPELINE
# ============================================================

question = "How many vacation days do I get?"

results = search(question, top_k=3)

# Extract text from the search results
context = "\n".join(
    result.payload["text"]
    for result in results
)

answer = ask_llm(question, context)

print("\nFinal Answer:")
print(answer)
```

---

## 5. Terminal Execution & Output

```text
Connected to Qdrant Cloud!
Created collection: knowledge_filter
Vector size: 384
Distance: COSINE
Loading embedding model...
Loading weights: 100%|██████████████████████████████████████████████████████████████████████████████████████████████████████████████████████████| 103/103 [00:00<00:00, 2027.24it/s]
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
Embedding model ready!
Generated 6 embeddings
Embedding size: 384
Uploaded 6 documents to Qdrant!

Search results:
Score: 0.177
Employees receive Rs 3000 per month for gym reimbursement.

Score: 0.134
Employees can claim Rs 2000 per month for home internet.


Final Answer:
You get 24 vacation days per year.
```

---
## 6. Deep-Dive Code Breakdown (`filtered_rag.py`)

### Part 1–2: Imports, Environment & Qdrant Connection
* **New imports vs. Episode 15:** Adds `Filter`, `FieldCondition`, `MatchValue`, `MatchAny`, and `PayloadSchemaType` from `qdrant_client.models`, plus Python's built-in `json` module.
  * *(Note: `MatchAny` is imported here for multi-value `OR` matching, though it isn't used in the current filter yet.)*
* **`load_dotenv()` & `QdrantClient`:** Loads `QDRANT_URL`, `QDRANT_API_KEY`, and `GROQ_API_KEY` from `.env` and connects to your Qdrant Cloud cluster.

### Part 3: Collection Setup & Payload Indexing
```python
client.create_payload_index(
    collection_name=COLLECTION_NAME,
    field_name="category",
    field_schema=PayloadSchemaType.KEYWORD,
)
```
* **Fresh reset:** Checks `client.collection_exists("knowledge_filter")`, deletes it if present, and recreates it with `384`-dimensional vectors and `Distance.COSINE`.
* **Why `create_payload_index` matters:** Qdrant requires an index on any metadata field you filter on (in Qdrant Cloud, filtering on an unindexed field raises an error). Setting `field_schema=PayloadSchemaType.KEYWORD` tells Qdrant to treat `category` as an exact-match string key (like `"reimbursement"`, `"leave"`, `"career"`).

### Part 4–5: Loading JSON & Generating Embeddings
```python
with open("knowledge.json", "r", encoding="utf-8") as f:
    documents = json.load(f)

texts = [document["text"] for document in documents]
embeddings = model.encode(texts)
```
* Instead of reading raw lines from `knowledge.txt`, `json.load(f)` loads a list of dictionaries—each holding `text`, `category`, and `is_active`.
* The list comprehension pulls out **only** the `text` strings into `texts` because you want `all-MiniLM-L6-v2` to embed the human-readable sentence, not the JSON braces or metadata flags.

### Part 6–7: Building & Upserting Points
```python
point = PointStruct(
    id=i + 1,
    vector=embeddings[i].tolist(),
    payload=documents[i]
)
```
* **Full metadata as payload:** Unlike Episode 15 (which stored `{"text": documents[i]}`), this stores the entire dictionary (`text`, `category`, and `is_active`) inside `payload`.
* **`.tolist()`:** Converts each NumPy `float32` array into a plain Python list so `qdrant-client` can serialize it as JSON over HTTP.
* **`client.upsert(...)`:** Inserts all 6 points (or overwrites them if IDs `1`–`6` already exist).

### Part 8: Filtered vs. Unfiltered Search
* **`search(query, top_k=3)`:** Standard vector similarity search across all 6 points in the collection.
* **`search_with_filter(query, query_filter=None, top_k=3)`:** Passes `query_filter=query_filter` into `client.query_points(...)`. Qdrant narrows the candidate set using the payload index *before* returning the top cosine-similarity matches.
* **The `Filter` object:**
  ```python
  reimbursement_filter = Filter(
      must=[
          FieldCondition(
              key="category",
              match=MatchValue(value="reimbursement")
          )
      ]
  )
  ```
  * `must` acts as logical **`AND`**. Every returned point must have `payload["category"] == "reimbursement"`.

### Part 9: Testing the Filtered Search
* Runs `search_with_filter("How many vacation days do I get?", reimbursement_filter, top_k=3)`.
* Even though the query is about **vacation days**, the filter locks Qdrant to the `"reimbursement"` bucket. That is why only the 2 reimbursement documents came back—with very low cosine scores (`0.177` and `0.134`), confirming they are semantically unrelated to vacation.

### Part 10–12: Groq Connection & Full RAG Pipeline
* **`ask_llm(question, context)`:** Sends the retrieved text inside a strict grounding prompt to `openai/gpt-oss-120b` via Groq, telling it to say `"I don't know based on the provided information."` if the answer isn't present.
* **Why the Final Answer still said `24 vacation days`:**
  In Part 12, the script calls the **unfiltered** function:
  ```python
  results = search(question, top_k=3)
  ```
  Because `search()` does not pass `reimbursement_filter`, it searches the entire collection, finds the active leave policy (`24 days of paid leave`), and passes that to the LLM.
  * If you change Part 12 to `search_with_filter(question, reimbursement_filter, top_k=3)`, the LLM will only see the gym and internet reimbursement lines and respond with `"I don't know based on the provided information."`

> **Tip for Your Next Iteration:** Since `knowledge.json` also has an `"is_active"` boolean field, you can index it with `PayloadSchemaType.BOOL` and add a second `FieldCondition` inside `must=[...]` so deprecated policies (`"is_active": false`, like the old 12-day leave rule) are excluded from RAG answers.


---

## 7. Key Code Breakdown

1. **Payload Indexing (`create_payload_index`)**: Creating a `PayloadSchemaType.KEYWORD` index on `"category"` allows Qdrant to jump straight to matching document IDs without scanning every point payload at query time.
2. **Structured JSON Payloads**: Passing `payload=documents[i]` stores not just the raw `"text"`, but all associated metadata fields (`"category"`, `"is_active"`, etc.) inside each Qdrant `PointStruct`.
3. **Filtered vs. Unfiltered Retrieval**:
   - In **Part 9**, `search_with_filter(query, reimbursement_filter, top_k=3)` restricts retrieval strictly to `"reimbursement"` documents. Even though the question is about vacation days, Qdrant only returns reimbursement entries (notice the low cosine scores `0.177` and `0.134`).
   - In **Part 12**, `search(question, top_k=3)` runs an unfiltered semantic search, retrieving the leave policy and enabling `openai/gpt-oss-120b` to answer `"You get 24 vacation days per year."`

---

## 8. Key Engineering Takeaways

1. **HNSW Powers Sub-Linear Scale**: Instead of scanning every vector linearly, HNSW navigates hierarchical graph layers to jump directly to the nearest neighborhood in milliseconds.
2. **Always Index Filter Fields**: Call `create_payload_index` on any metadata key (`category`, `is_active`, `company`) before passing it inside `Filter`.
3. **Multi-Tenancy via Payload Isolation**: Keep multiple tenants (e.g., `Google`, `Akamai`, `Microsoft`) safely isolated in a single Qdrant collection using `must` filters on tenant keys.
4. **Boolean Logic in Filters**:
   - `must` = `AND`
   - `must_not` = `NOT`
   - `should` = `OR`