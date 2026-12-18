# RAG Evaluation (The Most Important AI Interview Topic)

Building a RAG pipeline (embedding a knowledge base, storing vectors in Qdrant, and querying an LLM) is only half the job. In production—and in AI engineering interviews—the most critical question is: **Is your RAG system actually working correctly, and if it fails, where is the bug?**

This module breaks down **RAG Evaluation** layer by layer, introducing the **Golden Dataset**, the **5 Core Evaluation Metrics** (splitting **Retrieval** vs. **Generation**), **LLM-as-a-Judge** automation, and the exact tuning actions used to fix each failure mode.

---

## 1. Why RAG Evaluation Matters

### The LeetCode Test Case Analogy
When you solve a Data Structures & Algorithms (DSA) problem on LeetCode, you don't just write code and assume it works—LeetCode runs your code against a suite of **test cases** (expected output for a given input) to verify correctness. **RAG Evaluation** is the exact same concept for your AI pipeline.

### The Student & Teacher Analogy (Why Debugging RAG is Tricky)
If a student fails an exam, people often assume the student lacks ability. However, there are two distinct possibilities:
1. **The Teacher's Fault**: The teacher taught the wrong notes (e.g., *"Newton has 4 laws"*), and the student faithfully wrote what they were taught.
2. **The Student's Fault**: The teacher taught the correct notes, but the student misunderstood or made things up on the exam.

In a RAG system, **Qdrant (Retrieval)** is the teacher providing the notes (context), and the **LLM (Generation)** is the student writing the final answer:

```text
User Query
   │
   ▼
[1. RETRIEVAL LAYER (Teacher / Qdrant)]  ──► Evaluated via: Context Precision & Context Recall
   │  (Returns Top-K Context Chunks)
   ▼
[2. GENERATION LAYER (Student / LLM)]    ──► Evaluated via: Faithfulness, Relevancy & Correctness
   │
   ▼
Final Answer
```

If the final answer is wrong, you cannot blindly blame the LLM—you must evaluate both layers independently.

---

## 2. Step 1: Building a Golden Dataset

Before running evaluations, you create a **Golden Dataset** (your test suite, analogous to LeetCode test cases). Each entry in the Golden Dataset contains:
- **`question`**: A representative user query.
- **`ground_truth`**: The verified, factually correct answer derived directly from your knowledge base (e.g., `knowledge.json`).
- **`expected_information`**: Key facts that must appear in a relevant response (used to verify that the LLM doesn't ramble about unrelated topics).

```json
[
  {
    "id": 1,
    "question": "How many vacation days do I get?",
    "ground_truth": "Employees in India receive 24 days of paid leave per year.",
    "expected_information": "The retrieved context should contain information that employees receive 24 days of paid leave per year."
  }
]
```

Every test question in the Golden Dataset is executed through your live RAG pipeline, recording both the retrieved chunks from Qdrant and the generated answer from the LLM.

---

## 3. Step 2: The 5 Core RAG Evaluation Metrics

RAG Evaluation splits into **2 Retrieval Metrics** (evaluating Qdrant/context) and **3 Generation Metrics** (evaluating the LLM).

### Layer 1: Retrieval Metrics (Evaluating Context)

#### 1. Context Precision (Accuracy of Retrieved Chunks)
Measures how many of the retrieved chunks are actually relevant to the user's question.

$$\text{Context Precision} = \frac{\text{Number of Relevant Chunks Retrieved}}{\text{Total Chunks Retrieved}}$$

#### 2. Context Recall (Completeness of Retrieval)
Measures whether Qdrant successfully retrieved all the relevant facts that exist in your knowledge base.

$$\text{Context Recall} = \frac{\text{Number of Relevant Chunks Retrieved}}{\text{Total Actual Relevant Chunks in Knowledge Base}}$$

- **Precision vs. Recall Trap**:
  - If your knowledge base has 2 relevant lines (`12 normal` + `3 sick`) and Qdrant returns only 1, **Precision is 100%** ($1/1$), but **Recall is 50%** ($1/2$).
  - Conversely, if only 1 relevant line exists and Qdrant returns that 1 line plus 2 irrelevant lines, **Recall is 100%** ($1/1$), while **Precision is 33%** ($1/3$).

---

### Layer 2: Generation Metrics (Evaluating the LLM)

#### 3. Faithfulness (Groundedness to Context)
Measures whether the LLM's answer is strictly derived from the retrieved context—without hallucinating outside or fabricated facts.

#### 4. Answer Correctness (Alignment with Ground Truth)
Measures whether the final generated answer factually matches the `ground_truth` in your Golden Dataset.

#### 5. Answer Relevancy (Directly Answering the Prompt)
Measures whether the LLM's response directly addresses what the user asked without drifting into unasked information.

---

## 4. Diagnostic Playbook: How to Fix Low Scores

| Failing Metric | Root Cause | Engineering Fix |
| :--- | :--- | :--- |
| **Low Context Precision** | Qdrant is returning noisy/irrelevant chunks alongside relevant ones. | Decrease `top_k` (e.g., from `3` to `1` or `2`) **OR** increase the similarity score threshold (e.g., `score >= 0.4`). |
| **Low Context Recall** | Qdrant is missing relevant chunks that exist in the knowledge base. | Increase `top_k` (e.g., from `1` to `3`) **OR** lower the similarity score threshold. |
| **Low Faithfulness** | The LLM is ignoring the retrieved context and hallucinating. | Strengthen the System Prompt (`"Answer ONLY based on the provided context."`). |
| **Low Answer Correctness** | Final answer disagrees with Ground Truth (despite high faithfulness). | Audit the Knowledge Base for misprints/errors and improve Context Precision & Recall. |
| **Low Answer Relevancy** | The LLM misunderstands the query or adds unasked filler. | Refine the System Prompt (`"Answer to the point. Do not include unrequested details."`). |

---

## 5. Complete Implementation (`rag_eval.py`)

```python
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
    PayloadSchemaType,
)
from sentence_transformers import SentenceTransformer
from groq import Groq


# ============================================================
# PART 2 — LOAD ENVIRONMENT
# ============================================================

load_dotenv()

QDRANT_URL = os.getenv("QDRANT_URL")
QDRANT_API_KEY = os.getenv("QDRANT_API_KEY")
GROQ_API_KEY = os.getenv("GROQ_API_KEY")


# ============================================================
# PART 3 — CONNECT TO QDRANT
# ============================================================

client = QdrantClient(
    url=QDRANT_URL,
    api_key=QDRANT_API_KEY
)

print("Connected to Qdrant Cloud!")


# ============================================================
# PART 4 — CREATE QDRANT COLLECTION
# ============================================================

COLLECTION_NAME = "rag_eval"
EMBEDDING_SIZE = 384

if client.collection_exists(COLLECTION_NAME):
    print(f"Deleting existing collection: {COLLECTION_NAME}")
    client.delete_collection(COLLECTION_NAME)

client.create_collection(
    collection_name=COLLECTION_NAME,
    vectors_config=VectorParams(
        size=EMBEDDING_SIZE,
        distance=Distance.COSINE
    )
)

print(f"Created collection: {COLLECTION_NAME}")


# ============================================================
# PART 5 — CREATE CATEGORY INDEX
# ============================================================

client.create_payload_index(
    collection_name=COLLECTION_NAME,
    field_name="category",
    field_schema=PayloadSchemaType.KEYWORD
)


# ============================================================
# PART 6 — LOAD KNOWLEDGE
# ============================================================

with open("knowledge.json", "r", encoding="utf-8") as f:
    documents = json.load(f)

print(f"Loaded {len(documents)} knowledge documents.")


# ============================================================
# PART 7 — CREATE EMBEDDINGS
# ============================================================

print("Loading embedding model...")
model = SentenceTransformer("all-MiniLM-L6-v2")
print("Embedding model ready!")

texts = [document["text"] for document in documents]
embeddings = model.encode(texts)

print(f"Generated {len(embeddings)} embeddings.")
print(f"Embedding size: {len(embeddings[0])}")


# ============================================================
# PART 8 — CREATE QDRANT POINTS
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
# PART 9 — UPLOAD KNOWLEDGE TO QDRANT
# ============================================================

client.upsert(
    collection_name=COLLECTION_NAME,
    points=points
)

print(f"Uploaded {len(points)} documents to Qdrant!")


# ============================================================
# PART 10 — SEARCH QDRANT
# ============================================================

def search(query, top_k=3):
    query_vector = model.encode(query).tolist()
    results = client.query_points(
        collection_name=COLLECTION_NAME,
        query=query_vector,
        limit=top_k,
        with_payload=True
    ).points
    return results


# ============================================================
# PART 11 — CONNECT TO GROQ
# ============================================================

groq_client = Groq(api_key=GROQ_API_KEY)


# ============================================================
# PART 12 — ASK THE LLM
# ============================================================

def ask_llm(question, context):
    prompt = f"""
Answer the question using only the information
provided in the context.

Context:
{context}

Question:
{question}

If the answer is not present in the context,
say:

"I don't know based on the provided information."
"""
    response = groq_client.chat.completions.create(
        model="openai/gpt-oss-120b",
        messages=[{"role": "user", "content": prompt}]
    )
    return response.choices[0].message.content


# ============================================================
# PART 13 — GOLDEN DATASET
# ============================================================

golden_dataset = [
    {
        "id": 1,
        "question": "How many vacation days do I get?",
        "ground_truth": "Employees in India receive 24 days of paid leave per year.",
        "expected_information": "The retrieved context should contain information that employees receive 24 days of paid leave per year."
    },
    {
        "id": 2,
        "question": "What is the work from home policy?",
        "ground_truth": "Employees work from the office three days every week on Tuesday, Wednesday and Thursday.",
        "expected_information": "The retrieved context should contain the hybrid work policy and the three office days: Tuesday, Wednesday and Thursday."
    },
    {
        "id": 3,
        "question": "How much internet reimbursement do employees receive?",
        "ground_truth": "Employees receive Rs 2000 per month for home internet reimbursement.",
        "expected_information": "The retrieved context should contain the Rs 2000 monthly internet reimbursement."
    },
    {
        "id": 4,
        "question": "When do promotions happen?",
        "ground_truth": "Promotions happen twice every year during March and September.",
        "expected_information": "The retrieved context should contain that promotions happen in March and September."
    },
    {
        "id": 5,
        "question": "What is the gym benefit?",
        "ground_truth": "Employees receive Rs 3000 every month for gym memberships or fitness apps.",
        "expected_information": "The retrieved context should contain the Rs 3000 monthly wellness benefit for gym or fitness apps."
    }
]


# ============================================================
# PART 14 — LLM AS A JUDGE
# ============================================================

def llm_judge(prompt):
    response = groq_client.chat.completions.create(
        model="openai/gpt-oss-120b",
        messages=[{"role": "user", "content": prompt}],
        response_format={"type": "json_object"},
        temperature=0
    )
    return json.loads(response.choices[0].message.content)


# ============================================================
# PART 15 — CONTEXT PRECISION
# ============================================================

def context_precision(question, retrieved_docs):
    relevant_chunks = 0
    for i, doc in enumerate(retrieved_docs):
        chunk = doc.payload["text"]
        prompt = f"""
You are evaluating the retrieval quality
of a RAG system.

Question:
{question}

Retrieved chunk:
{chunk}

Is this chunk relevant to answering
the question?

Return ONLY JSON:

{{
    "relevant": true,
    "reason": "short explanation"
}}

Return true if the chunk contains information
that is useful for answering the question.

Return false if it is unrelated.
"""
        result = llm_judge(prompt)
        if result["relevant"]:
            relevant_chunks += 1

    if len(retrieved_docs) == 0:
        return 0.0
    return relevant_chunks / len(retrieved_docs)


# ============================================================
# PART 16 — CONTEXT RECALL
# ============================================================

def context_recall(question, context, ground_truth):
    prompt = f"""
You are evaluating the retrieval quality
of a RAG system.

Question:
{question}

Ground Truth Answer:
{ground_truth}

Retrieved Context:
{context}

Does the retrieved context contain enough
information to produce the ground truth answer?

Return ONLY JSON:

{{
    "score": 0.0,
    "reason": "short explanation"
}}

Scoring:
1.0 = All important information needed for the answer is present.
0.7 = Most important information is present, but some details are missing.
0.5 = Some important information is present.
0.0 = The required information is absent.
"""
    return llm_judge(prompt)


# ============================================================
# PART 17 — FAITHFULNESS
# ============================================================

def evaluate_faithfulness(question, context, answer):
    prompt = f"""
You are evaluating a RAG system.

Question:
{question}

Retrieved Context:
{context}

Generated Answer:
{answer}

Determine whether the claims in the
generated answer are supported by
the retrieved context.

Return ONLY JSON:

{{
    "score": 0.0,
    "reason": "short explanation"
}}

Scoring:
1.0 = All claims are supported.
0.7 = Mostly supported with minor issues.
0.5 = Some claims are supported.
0.0 = Unsupported or contradictory.
"""
    return llm_judge(prompt)


# ============================================================
# PART 18 — ANSWER RELEVANCY
# ============================================================

def evaluate_relevancy(question, answer):
    prompt = f"""
You are evaluating a RAG system.

Question:
{question}

Generated Answer:
{answer}

Does the generated answer actually
answer the question?

Return ONLY JSON:

{{
    "score": 0.0,
    "reason": "short explanation"
}}

Scoring:
1.0 = Directly answers the question.
0.7 = Mostly answers the question.
0.5 = Partially answers the question.
0.0 = Completely off-topic.
"""
    return llm_judge(prompt)


# ============================================================
# PART 19 — ANSWER CORRECTNESS
# ============================================================

def evaluate_correctness(answer, ground_truth):
    prompt = f"""
You are evaluating a RAG system.

Generated Answer:
{answer}

Ground Truth Answer:
{ground_truth}

Determine whether the generated answer
is factually correct compared with
the ground truth.

Return ONLY JSON:

{{
    "score": 0.0,
    "reason": "short explanation"
}}

Scoring:
1.0 = Completely correct.
0.7 = Mostly correct with minor omissions.
0.5 = Partially correct.
0.0 = Incorrect or contradictory.
"""
    return llm_judge(prompt)


# ============================================================
# PART 20 — RUN COMPLETE EVALUATION
# ============================================================

def run_evaluation():
    print("\n")
    print("=" * 70)
    print("                    RAG EVALUATION")
    print("=" * 70)

    all_scores = {
        "precision": [],
        "recall": [],
        "faithfulness": [],
        "relevancy": [],
        "correctness": []
    }

    for test in golden_dataset:
        question = test["question"]
        print("\n" + "-" * 70)
        print(f"QUESTION: {question}")

        results = search(question, top_k=3)

        print("\nRetrieved Documents:")
        for i, result in enumerate(results):
            print(f"\nChunk {i + 1}")
            print(f"Score: {result.score:.3f}")
            print(result.payload["text"])

        context = "\n".join(result.payload["text"] for result in results)
        answer = ask_llm(question, context)

        print("\nGenerated Answer:")
        print(answer)

        precision = context_precision(question, results)
        recall = float(context_recall(question, context, test["ground_truth"])["score"])
        faithfulness = float(evaluate_faithfulness(question, context, answer)["score"])
        relevancy = float(evaluate_relevancy(question, answer)["score"])
        correctness = float(evaluate_correctness(answer, test["ground_truth"])["score"])

        all_scores["precision"].append(precision)
        all_scores["recall"].append(recall)
        all_scores["faithfulness"].append(faithfulness)
        all_scores["relevancy"].append(relevancy)
        all_scores["correctness"].append(correctness)

        print("\nScores")
        print(f"Context Precision : {precision:.2f}")
        print(f"Context Recall    : {recall:.2f}")
        print(f"Faithfulness      : {faithfulness:.2f}")
        print(f"Answer Relevancy  : {relevancy:.2f}")
        print(f"Answer Correctness: {correctness:.2f}")

        print("\nDiagnosis")
        if precision < 0.7:
            print("❌ Retrieval is returning irrelevant chunks.")
        if recall < 0.7:
            print("❌ Retrieval is missing important information.")
        if faithfulness < 0.7:
            print("❌ Answer is not properly grounded.")
        if relevancy < 0.7:
            print("❌ Answer is not sufficiently relevant.")
        if correctness < 0.7:
            print("❌ Answer is not sufficiently correct.")

        if all(m >= 0.7 for m in [precision, recall, faithfulness, relevancy, correctness]):
            print("✅ Good RAG response.")

    print("\n" + "=" * 70)
    print("                    FINAL SUMMARY")
    print("=" * 70)
    for metric, values in all_scores.items():
        average = sum(values) / len(values)
        print(f"{metric.capitalize():20}: {average:.2f}")


if __name__ == "__main__":
    run_evaluation()
```

---

## 6. Terminal Execution & Evaluation Report

```text
Connected to Qdrant Cloud!
Created collection: rag_eval
Loaded 8 knowledge documents.
Loading embedding model...
Loading weights: 100%|████████████████████████████████████████████████████████████████████████████████████████████████████████████| 103/103 [00:00<00:00, 8236.83it/s]
Warning: You are sending unauthenticated requests to the HF Hub. Please set a HF_TOKEN to enable higher rate limits and faster downloads.
Embedding model ready!
Generated 8 embeddings.
Embedding size: 384
Uploaded 8 documents to Qdrant!


======================================================================
                    RAG EVALUATION
======================================================================


----------------------------------------------------------------------
QUESTION: How many vacation days do I get?

Retrieved Documents:

Chunk 1
Score: 0.491
Employees in India receive 24 days of paid leave per year. Employees also receive 12 public holidays every year.

Chunk 2
Score: 0.337
Promotion cycles happen twice every year during March and September. Employees usually become eligible after spending at least two years at their current level.

Chunk 3
Score: 0.288
Akamai follows a hybrid work model. Employees work from office three days every week on Tuesday, Wednesday and Thursday.

Generated Answer:
You get 24 days of paid vacation leave per year.

Scores
Context Precision : 0.33
Context Recall    : 1.00
Faithfulness      : 1.00
Answer Relevancy  : 1.00
Answer Correctness: 0.70

Diagnosis
❌ Retrieval is returning irrelevant chunks.


----------------------------------------------------------------------
QUESTION: What is the work from home policy?

Retrieved Documents:

Chunk 1
Score: 0.390
Employees can claim Rs 2000 per month for home internet reimbursement using the ExpenseIt portal before the 5th of every month.

Chunk 2
Score: 0.384
Akamai follows a hybrid work model. Employees work from office three days every week on Tuesday, Wednesday and Thursday.

Chunk 3
Score: 0.262
Planned leave should be applied through Workday before taking leave.

Generated Answer:
Akamai follows a hybrid work model. Employees are required to work from the office three days each week—Tuesday, Wednesday, and Thursday—and can work from home on the remaining days. (Employees can also claim up to Rs 2000 per month for home-internet expenses through the ExpenseIt portal.)

Scores
Context Precision : 0.67
Context Recall    : 1.00
Faithfulness      : 1.00
Answer Relevancy  : 1.00
Answer Correctness: 1.00

Diagnosis
❌ Retrieval is returning irrelevant chunks.


----------------------------------------------------------------------
QUESTION: How much internet reimbursement do employees receive?

Retrieved Documents:

Chunk 1
Score: 0.562
Employees can claim Rs 2000 per month for home internet reimbursement using the ExpenseIt portal before the 5th of every month.

Chunk 2
Score: 0.346
Employees receive Rs 3000 every month as a wellness benefit for gym memberships or fitness app subscriptions.

Chunk 3
Score: 0.324
Employees in India receive 24 days of paid leave per year. Employees also receive 12 public holidays every year.

Generated Answer:
Employees can claim **Rs 2000 per month** for home internet reimbursement.

Scores
Context Precision : 0.33
Context Recall    : 1.00
Faithfulness      : 1.00
Answer Relevancy  : 1.00
Answer Correctness: 1.00

Diagnosis
❌ Retrieval is returning irrelevant chunks.


----------------------------------------------------------------------
QUESTION: When do promotions happen?

Retrieved Documents:

Chunk 1
Score: 0.666
Promotion cycles happen twice every year during March and September. Employees usually become eligible after spending at least two years at their current level.

Chunk 2
Score: 0.247
Employees receive Rs 3000 every month as a wellness benefit for gym memberships or fitness app subscriptions.

Chunk 3
Score: 0.196
Employees receive learning and development benefits for certifications, courses and professional development.

Generated Answer:
Promotions happen twice every year, during March and September.

Scores
Context Precision : 0.33
Context Recall    : 1.00
Faithfulness      : 1.00
Answer Relevancy  : 1.00
Answer Correctness: 1.00

Diagnosis
❌ Retrieval is returning irrelevant chunks.


----------------------------------------------------------------------
QUESTION: What is the gym benefit?

Retrieved Documents:

Chunk 1
Score: 0.508
Employees receive Rs 3000 every month as a wellness benefit for gym memberships or fitness app subscriptions.

Chunk 2
Score: 0.369
Employees receive learning and development benefits for certifications, courses and professional development.

Chunk 3
Score: 0.156
All employees must complete mandatory security awareness training every quarter.

Generated Answer:
Employees receive Rs 3000 each month as a wellness benefit for gym memberships (or fitness-app subscriptions).

Scores
Context Precision : 0.33
Context Recall    : 1.00
Faithfulness      : 1.00
Answer Relevancy  : 1.00
Answer Correctness: 1.00

Diagnosis
❌ Retrieval is returning irrelevant chunks.


======================================================================
                    FINAL SUMMARY
======================================================================
Precision           : 0.40
Recall              : 1.00
Faithfulness        : 1.00
Relevancy           : 1.00
Correctness         : 0.94
```

### Interpreting Your Results
- **Generation Layer is Rock Solid**: `Faithfulness` (`1.00`), `Relevancy` (`1.00`), and `Correctness` (`0.94`) show that the LLM is accurately reading the context and answering without hallucinating.
- **Retrieval Layer Needs Threshold Tuning**: `Recall` is `1.00` (Qdrant never missed the right answer), but **`Precision` is `0.40`**, because `top_k=3` forces Qdrant to return 3 chunks even when only 1 chunk actually matches.
- **Immediate Fix**: Add `score_threshold=0.38` inside `client.query_points(...)` (or lower `top_k` to `1` or `2`). This will filter out noisy chunks like `0.156` and `0.196` and push Context Precision close to `1.00` while preserving Recall.

---

## 7. Key Interview Takeaways

1. **Always Separate Retrieval from Generation**: Explain that RAG failures can originate in the Vector DB (Retrieval) or the LLM (Generation).
2. **Start with a Golden Dataset**: Grounded evaluation requires `question` + `ground_truth` + `expected_information` test cases.
3. **Know All 5 Metrics & Their Fixes**:
   - **Retrieval**: Context Precision (tune `top_k` down / threshold up) & Context Recall (tune `top_k` up / threshold down).
   - **Generation**: Faithfulness (anti-hallucination system prompt), Answer Relevancy (to-the-point prompt), & Answer Correctness (audit knowledge base & retrieval).
4. **Structured LLM-as-a-Judge Output**: Using `response_format={"type": "json_object"}` and `temperature=0` guarantees deterministic, parseable evaluation scores.