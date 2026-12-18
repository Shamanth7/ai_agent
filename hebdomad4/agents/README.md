# Our First AI Agent | AI Engineer Course

This module serves as the hands-on introduction to building your first **AI Agent** from scratch in Python without using orchestration frameworks like **LangGraph**. Understanding how to wire up tools, schemas, and iteration loops manually provides the foundation needed before moving on to LangGraph, which acts as a management system for orchestrating multiple agents working on complex tasks.

## 1. Project Overview & Key Objectives

* **What is an AI Agent?**: Understanding the core formula: **LLM + Functions / APIs (Tools)**.

* **Why LLMs Need Tools**: Overcoming static training cutoffs (current events, live prices) and native limitations (such as performing large mathematical calculations).

* **The API Analogy**: Viewing external APIs (such as Paytm, BookMyShow, or Tavily) as dedicated representatives that an LLM can query or act through.

* **Tool Calling Architecture**:

  * Writing Python functions (`web_search` and `calculate`).

  * Defining the `tools` JSON schema (`type`, `name`, `description`, `parameters`).

  * Mapping `available_functions` and configuring `tool_choice="auto"` in Groq.

* **Iteration Control**: Capping agent loops (e.g., `max_iterations = 3`) to handle multi-step queries while preventing infinite loops and unnecessary token/API credit burn.

* **Prompt-Driven Coding**: Writing the entire agent (`claude_agent.py`) by describing the exact architectural requirements in plain English to an AI coding assistant (such as Claude, Gemini, or ChatGPT Codex).

## 2. Core Concepts & Architecture

### What is an AI Agent?

At its simplest core, an AI Agent is just a standard **LLM** combined with access to **functions or external APIs**.

* **Math Limitation**: An LLM like ChatGPT cannot reliably compute large multiplications on its own—it relies on a Python interpreter or calculator to compute the result. Giving an LLM access to a calculator creates an agent capable of performing calculations.

* **Real-World Actions (The Paytm & BookMyShow Analogy)**: An LLM cannot book a flight or a movie ticket by itself. Think of an API as a company representative standing at a counter. When you grant the LLM access to Paytm's API (to check Bengaluru-to-Delhi flights and prices) or BookMyShow's API (to check and book movie tickets using your payment details), the LLM becomes a booking agent.

* **Functions vs. Tools**: What developers call Python functions or APIs are referred to as **Tools** in AI Agent terminology.

### How the LLM Chooses the Right Tool

When our agent has two tools—`calculate` and `web_search`—and receives different queries such as `"Give me answer of 10 * 21"` versus `"Who is Pratyush Narayan?"`, the LLM must decide which tool to invoke:

```text
User Query ("Who is Pratyush Narayan?" or "What is 3 * 90?")
      │
      ▼
[Groq LLM + System Prompt + tools Schema + tool_choice="auto"]
      │
      ├──► Math expression? ──► calculate(expression)  (AST-based math evaluator)
      │
      └──► Current/web info? ─► web_search(query)      (Tavily Search API)
      │
      ▼
Tool Result returned to LLM ──► Iterate (up to max_iterations) ──► Final Answer
```

To make this automatic decision possible, each tool is described in a structured `tools` list with four key fields:

| Schema Field | Purpose | Example (`web_search` / `calculate`) |
| :--- | :--- | :--- |
| **`type`** | Identifies the tool type. | `"function"` (standard Python function). |
| **`name`** | Exact name of the function. | `"web_search"` or `"calculate"`. |
| **`description`** | Tells the LLM *when* and *why* to use the tool. | Search the web for current/changing info (since LLMs have a fixed training cutoff), or evaluate basic math expressions. |
| **`parameters`** | Defines expected inputs, data types, descriptions, and required fields. | `query` (string, required) for `web_search`; `expression` (string, e.g., `"25 * 15"`) for `calculate`. |

## 3. Environment Setup & Credentials

### Step 1: Install Dependencies

Use `uv` to install the required packages into your virtual environment:

```bash
uv add tavily-python qdrant-client sentence-transformers groq python-dotenv
```

* **`tavily-python`**: Official SDK for the Tavily Search API (`web_search` tool).
* **`qdrant-client`**: Vector database client for Qdrant Cloud (if your agent also queries a RAG collection).
* **`sentence-transformers`**: Local embedding model loader (`all-MiniLM-L6-v2`).
* **`groq`**: SDK for calling Groq-hosted LLMs (`openai/gpt-oss-120b`) with tool calling.
* **`python-dotenv`**: Loads `GROQ_API_KEY`, `TAVILY_API_KEY`, `QDRANT_URL`, and `QDRANT_API_KEY` from your `.env` file.

*(Tip: If you only need the standalone two-tool agent with `web_search` and `calculate`, you can run `uv add tavily-python groq python-dotenv` to skip downloading `sentence-transformers` and PyTorch.)*

### Step 2: Obtain API Keys

1. **Groq API Key**: Used for LLM inference with the `openai/gpt-oss-120b` model (supports native local tool calling and high-capability agentic workflows).

2. **Tavily API Key**: Sign up at [Tavily](https://www.tavily.com/) to get a free Researcher API key (includes **1,000 free API credits/month**, no credit card required) so the `web_search` tool can fetch live search results without opening a browser.

### Step 3: Configure `.env`

Add your keys to your `.env` file, loaded in Python using `python-dotenv`:

```env
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

## 4. Agent Implementation Blueprint (`claude_agent.py`)

Rather than writing boilerplate by hand, this module demonstrates structuring a detailed English specification for an AI coding assistant (like Claude) so it generates a clean, single-file agent:

1. **Tool Functions**:

   * `web_search(query)`: Calls the Tavily API endpoint with the search query and returns the web answer.

   * `calculate(expression)`: Uses `ast.parse` (`eval_node`) to safely evaluate arbitrary mathematical expressions (e.g., `2 + 2`, `2 + 2 + 2`, `5 / 2`, `3 * 90`).

2. **Tool Registry (`available_functions`)**: Maps `"web_search"` and `"calculate"` to their respective Python functions.

3. **Tool Definitions (`tools`)**: Structured list containing `type`, `name`, `description`, and `parameters` for both tools.

4. **System Prompt & Groq Call (`run_agent`)**:

   * Instructs the LLM to use `web_search` for current/changing information and `calculate` for mathematical calculations.

   * Passes `tools=tools` and `tool_choice="auto"` to `client.chat.completions.create(...)`.

   * Automatically extracts tool calls from the model's response, invokes the matching Python function, and returns the result to the LLM.

5. **Iteration Limit (`max_iterations = 3`)**:

   * Allows multi-step ("layered") tasks—for example, looking up who Pratyush Narayan is, finding his YouTube channel name (*Padho with Pratyush*), and checking channel details across multiple steps.

   * Stops execution after 3 iterations if a task is impossible (such as *"Build GTA 6"* or *"Write a research paper that guarantees a Google job"*), preventing endless loops that waste Groq tokens and Tavily credits.

## 5. Execution & Live Test Queries

Run the generated agent script from your terminal:

```bash
python -m claude_agent
```

### Observed Test Cases

1. **Web Search Query**:

   * **Input**: `"Who is Virat Kohil?"`

   * **Behavior**: The agent inspects the query, automatically selects the `web_search` tool via Tavily across its iterations, and returns an up-to-date summary.

2. **Math Calculation Query**:

   * **Input**: `"What is 3 * 90?"`

   * **Behavior**: The agent selects the `calculate` tool and returns `270`.

## 6. Key Engineering Takeaways

1. **Agents = LLM + Tools**: Extending an LLM with Python functions and external APIs turns passive text generation into autonomous task execution.

2. **Tool Schemas Drive Tool Selection**: Clear `description` and `parameters` definitions enable the LLM to route queries automatically when `tool_choice="auto"` is set.

3. **Always Bound Your Loops**: Setting a strict iteration limit (`max_iterations`) prevents impossible queries from burning LLM tokens and third-party API credits.

4. **Why LangGraph Comes Next**: Building and wiring a single 2-tool agent manually already requires substantial schema and loop boilerplate; when scaling to multi-agent systems with 20+ tools each, an orchestration framework like **LangGraph** becomes essential.