# AI Concepts Revision (Watch This Before Any AI Engineering Interview)

This module is a **30-minute, zero-code conceptual revision** of everything covered across the AI Engineer series—designed for quick, last-minute interview preparation covering **LLMs, Prompting, Structured Outputs, Agents, Streaming, RAG, LangGraph, MCP, and AI Security (Eval, Observability & Guardrails)**.

---

## 1. LLMs & Your First LLM Call

- **What is an LLM?**: A **Large Language Model** is trained on massive amounts of data and works by **predicting** what should come next based on your input (e.g., predicting *"Dog is an animal"* after *"What is a dog?"*).
- **Not a Truth Machine**: An LLM does not inherently "know" truth or falsehood—it outputs high-probability predictions (e.g., predicting `2 + 2 = 4` with high probability).
- **Controlling Output**: Using an inference provider like **Groq**, you can control response behavior, such as limiting output length (e.g., under 50 words vs. 500 pages).

---

## 2. Message Roles, Context Window & Temperature

### A. The 3 Message Roles
1. **`system` role**: Sets persistent instructions or a persona at the start of a conversation (e.g., *"Act as a senior HR interviewer throughout this entire conversation"*).
2. **`user` role**: The prompt or question you send to the LLM.
3. **`assistant` role**: Stores the model's prior responses so it can handle follow-up questions that depend on earlier context (e.g., remembering *"26 October"* when you ask *"What happened on this day?"*).

### B. Context Window
- The **context window** is how much conversation history an LLM can remember at once (for example, Opus 5.5's 1 million token context window). Once a conversation grows beyond that limit, the model begins forgetting earlier parts.

### C. Temperature (Controlling Unpredictability)
- **`temperature = 0`**: Produces standard, predictable, safe responses (essential for high-stakes tasks like a medical AI prescribing *Paracetamol* rather than improvising, or naming a restaurant *"Singh Dhaba"* / *"Mahesh Dhaba"*).
- **`temperature = 1` or `2`**: Introduces randomness and creativity for unusual, out-of-the-box outputs (e.g., inventing a name like *"Zomato"*).

---

## 3. Tokens, Pydantic + JSON & Prompt Engineering

### A. Tokens
- LLMs do not process raw human words directly—they split text into **tokens** (e.g., `"Pratyush"` split into `PRAT` and `USH`, roughly **3/4 of a word per token** on average).
- Tokens are then converted into numbers (embeddings) and binary for mathematical processing.

### B. Pydantic + JSON (Structured Outputs)
- Free-form English paragraphs are fine for human readers, but downstream software (Python, Java, or C++ code) cannot reliably extract fields like `experience: 3 years` from prose.
- Returning structured **JSON** (key-value dictionaries such as `{"name": "Pratyush", "occupation": "Software Engineer", "experience": "3 years"}`) allows code to fetch values directly and reliably.

### C. Prompt Engineering
- Vague prompts (e.g., *"Write a research paper"*) produce poor results.
- A strong prompt follows a **6-step structure** specifying exact requirements, output format (e.g., IEEE format), few-shot examples, and how to handle failure cases.

---

## 4. ReAct, AI Agents & Streaming

### A. ReAct & AI Agents (`LLM + Tools`)
- **ReAct** stands for **Reasoning + Action**.
- An **AI Agent** is simply an **LLM given access to Tools** (functions/APIs such as a calculator, Tavily web search, bank account balance, or Paytm flight booking).
- While a plain LLM only takes text in and returns text out, an AI Agent can search live flight prices, check your balance, calculate costs, and complete a booking end-to-end.

### B. Streaming (The Airport Walk Analogy)
- Generating a 500-page essay takes time. Sending the entire response only after completion creates **idle waiting time**, which frustrates users—just like passengers standing idle at an airport baggage belt.
- **Streaming** sends output incrementally (line-by-line / page-by-page) as it is generated, keeping the user engaged even though total generation time remains the same.

---

## 5. RAG & RAG Evaluation

### A. Why RAG (Retrieval-Augmented Generation)?
- Public LLMs are trained on public internet data and cannot answer questions about **private internal knowledge bases** (such as Amazon internal bugs, company HR policies, or a 20 GB archive of PDFs and codebases that cannot be uploaded into a 10 MB chat limit).
- **How RAG Works**:
  1. Convert your internal **Knowledge Base** (PDFs, docs, code) into **vector embeddings**.
  2. Store those vectors in a **Vector Database** (such as **Qdrant** or **Pinecone**).
  3. At query time, convert the user's question into a vector, retrieve the **top-K** most relevant chunks, and pass those chunks to the LLM to generate a grounded answer.

### B. RAG Evaluation (3 Failure Points)
Using a **Golden Dataset** of test queries, you can diagnose where a RAG pipeline fails:
1. **Knowledge Base Error**: The source document itself contains wrong or outdated information.
2. **Retrieval Error**: The Vector DB returns irrelevant chunks (e.g., returning headache medicine for a stomach-ache query).
3. **Generation Error**: The Vector DB retrieves the right context, but the LLM misreads it or hallucinates a different answer.

---

## 6. LangGraph & MCP (Model Context Protocol)

### A. LangGraph
- Wiring 1 LLM to 1 tool is trivial, but managing an agent with **thousands of tools** quickly turns into unmaintainable spaghetti code.
- **LangGraph** structures complex agent workflows (such as the *Restaurant AI Agent* project) using three building blocks:
  - **State**: A shared whiteboard visible to the entire system.
  - **Nodes**: Individual tools/functions.
  - **Edges**: Rules defining which node runs next.

### B. MCP (Model Context Protocol) — The Zomato Analogy
- Without MCP, if a tool provider like Tavily changes a function from 2 parameters to 3 parameters, LLMs like Claude Opus 5.5 break until a new version is released.
- **MCP** solves this by having tool companies host their tools inside an **MCP Server** (just like restaurants listing their menus and prices on **Zomato**).
- Any LLM client (Claude, ChatGPT, Gemini) simply connects to the MCP Server, asks for the available tools and their current syntax, and executes them—preventing breaking changes when tool APIs update.

---

## 7. AI Security: Eval, Observability & Guardrails

| Pillar | What It Does | Key Analogy / Example |
| :--- | :--- | :--- |
| **Eval (Evaluation)** | Checks overall correctness—whether the system is working and meeting expectations. | **Cricket Match Result**: Tells you *India won* or *India lost*, without explaining why. |
| **Observability** | Traces execution step-by-step (**Logs, Spans, Traces**), capturing tool calls, token cost, latency, and errors. | **Over-by-Over / Ball-by-Ball**: Reveals the exact turning point (e.g., losing a key wicket in the 13th over or conceding 36 runs in the 17th). |
| **Guardrails** | Rules, scope limits, and permission boundaries that block dangerous or out-of-scope actions. | **Highway Steel Railing**: Blocks a Zomato bot from writing *Three Sum* code, denies a resume analyzer Windows admin or UPI access, and blocks harmful requests. Not 100% foolproof against clever prompt bypasses, but essential for safety. |