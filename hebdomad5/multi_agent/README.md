# Build Multi-Agent AI System From Scratch 

This module covers the hands-on implementation of a **Multi-Agent System from scratch in Python without LangGraph**, comparing it directly against a **Single-Agent System** on token usage, LLM call count, and communication overhead.

## 1. Concept Recap: Single-Agent vs. Multi-Agent

* **Single-Agent System**: One person running an entire YouTube channel alone—teaching, editing, and uploading—is a single-agent setup. In code, this means a single `ask_llm` function that has access to all tools (such as web search and a calculator) and decides on its own which tool to call and how many times.

* **Multi-Agent System**: A **Manager** sits at the top and coordinates specialized workers (such as a Teacher, an Editor, and an Uploader). In code, the Manager LLM has **no direct access to any tools**; instead, it delegates subtasks to specialized helper LLMs and tracks their responses in a notes file.

```text
Single-Agent Architecture:
  User Query ──► [ ask_llm ] ──► Tools: web_search (Tavily), calculate (Python)

Multi-Agent Architecture (No LangGraph):
  User Query ──► [ ask_manager_llm ] (No tools; maintains notes file)
                     ├──► [ ask_search_llm ] ──► web_search (Tavily only)
                     └──► [ ask_math_llm ]   ──► calculate (Python only)
```

## 2. System Design & Components

### A. Single-Agent Baseline (`single_agent.py`)

* Uses a single `ask_llm` function connected to Groq (`openai/gpt-oss-120b`).

* Equipped with two tools:

  1. `web_search`: Uses Tavily to fetch live or changing information.

  2. `calculate`: A Python calculator tool for arithmetic.

* Enforces `max_attempts = 5` so impossible or looping queries terminate safely.

### B. Multi-Agent System (Without LangGraph)

The multi-agent version splits responsibility across three separate `ask_llm` functions, each configured via its own system prompt:

1. **`ask_manager_llm` (Orchestrator)**:

   * Has **no access to tools**.

   * Decides which helper LLM to invoke next based on the query.

   * Maintains a notes file to keep track of intermediate responses returned by helper LLMs across up to 5 rounds.

2. **`ask_search_llm` (Search Specialist)**:

   * Has access **only** to the `web_search` tool.

3. **`ask_math_llm` (Math Specialist)**:

   * Has access **only** to the `calculate` tool and is explicitly instructed to use `calculate` for every step rather than computing in its head.

> **Model Flexibility**: You can use the same client and model across all three agents, or assign different models based on task complexity (for example, a stronger reasoning model for the Manager or research tasks, and a lighter or free model for simpler tasks).

## 3. Environment Setup

1. Create a Week 5 workspace folder (e.g., `hebdomad5/multi_agent`) and activate your Python virtual environment (`.venv`).

2. Store your Groq and Tavily API keys inside a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key_here
TAVILY_API_KEY=your_tavily_api_key_here
```

## 4. Test Query & Live Benchmark Results

Both systems were tested on a multi-step query requiring web search followed by two separate calculations:

> *"Search the height in metres of the Eiffel Tower and of the Burj Khalifa. Then calculate (1) what percentage of the Burj Khalifa's height the Eiffel Tower is, and (2) how many Eiffel Towers stacked on top of each other would reach the Burj Khalifa's height."*

### Observed Token & Call Comparison

| Metric / Dimension | Single-Agent (`single_agent.py`) | Multi-Agent (From Scratch) |
| :--- | :--- | :--- |
| **LLM Call Count** | **5 calls** (`agent`: 5) | **9 calls** (`manager`: 3, `search_llm`: 3, `maths_llm`: 3) |
| **Prompt Tokens** | 4,034 | 4,546 (`1,891 + 1,645 + 1,010`) |
| **Completion Tokens** | 871 | 1,737 (`930 + 428 + 379`) |
| **Total Tokens** | **4,905 tokens** | **6,283 tokens** (**+1,378 tokens / +28.1% higher**) |
| **State Tracking** | Internal message list | Explicit notes file managed across Manager rounds |

### Key Observations from the Benchmark Run

* **Clean Tool Routing**: Both architectures fetched the exact figures ($330\text{ m}$ and $828\text{ m}$) and computed identical results ($39.86\%$ and $2.51$ towers).
* **Orchestration Overhead**: Because the Multi-Agent system routes every subtask through `manager` and requires `search_llm` and `maths_llm` to summarize findings back, completion tokens nearly doubled ($871 \rightarrow 1,737$) and total LLM calls rose from $5$ to $9$.

## 5. Terminal Execution Output (`python -m main`)

```text
============================================================
QUERY: Search the height in metres of the Eiffel Tower and of the Burj Khalifa. Then calculate (1) what percentage of the Burj Khalifa's height the Eiffel Tower is, and (2) how many Eiffel Towers stacked on top of each other would reach the Burj Khalifa's height.

============================================================
SINGLE AGENT
============================================================
  [agent] attempt 1
  [agent]   -> web_search({'query': 'Eiffel Tower height metres'}) = 'Title: Eiffel Tower Facts: Height, Weight, Steps & Records\nURL: https://www.eiff'
  [agent] attempt 2
  [agent]   -> web_search({'query': 'Burj Khalifa height metres'}) = 'Title: https://dreamfree.net/what-is-the-height-of-burj-khalifa/\nURL: https://dr'
  [agent] attempt 3
  [agent]   -> calculate({'expression': '(330 / 828) * 100'}) = '39.85507246376812'
  [agent] attempt 4
  [agent]   -> calculate({'expression': '828 / 330'}) = '2.5090909090909093'
  [agent] attempt 5

FINAL ANSWER:
- Eiffel Tower height: **330 m**【https://www.eiffeltower-paris.info/information-and-facts】  
- Burj Khalifa height: **828 m**【https://dreamfree.net/what-is-the-height-of-burj-khalifa】  

Calculations (using exact figures from the sources):

1. **Eiffel Tower as a percentage of Burj Khalifa**  
   (330 ÷ 828) × 100 = 39.86%

2. **Number of Eiffel Towers needed to reach Burj Khalifa**  
   828 ÷ 330 = 2.51  

**Answer:** The Eiffel Tower is about **39.9 %** as tall as the Burj Khalifa, and you would need roughly **2.5 Eiffel Towers stacked** to equal the Burj Khalifa’s height.

============================================================
MULTI AGENT
============================================================

[manager] round 1
[manager] -> ask_search_llm: Find the official height in metres of the Eiffel Tower in Paris, France, and the official height in metres of the Burj Khalifa in Dubai, United Arab Emirates. Provide the heights as numeric values (in metres) and the source URLs where the information was obtained.
  [search_llm] attempt 1
  [search_llm]   -> web_search({'query': 'Eiffel Tower official height in metres'}) = 'Title: Eiffel Tower Facts: Height, Weight, Steps & Records\nURL: https://www.eiff'
  [search_llm] attempt 2
  [search_llm]   -> web_search({'query': 'Burj Khalifa official height metres'}) = 'Title: https://www.ncesc.com/geographic-pedia/how-tall-is-burj-khalifa/\nURL: htt'
  [search_llm] attempt 3

[manager] round 2
[manager] -> ask_maths_llm: Calculate the following using the given numbers:

1) What percentage of the Burj Khalifa's height (828 metres) is the Eiffel Tower's height (330 metres)? Compute (330 / 828) * 100 and give the result as a percentage rounded to two decimal places.

2) How many Eiffel Towers (each 330 metres tall) would need to be stacked to reach or exceed the Burj Khalifa's height of 828 metres? Compute 828 / 330 and give the result rounded to two decimal places.
  [maths_llm] attempt 1
  [maths_llm]   -> calculate({'expression': '(330 / 828) * 100'}) = '39.85507246376812'
  [maths_llm] attempt 2
  [maths_llm]   -> calculate({'expression': '828 / 330'}) = '2.5090909090909093'
  [maths_llm] attempt 3

[manager] round 3

FINAL ANSWER:
**Heights**

| Structure | Height (metres) | Source |
|-----------|----------------|--------|
| Eiffel Tower (Paris, France) | **330 m** | https://factually.co/fact-checks/science/how-tall-is-the-eiffel-tower-e44d45 |
| Burj Khalifa (Dubai, United Arab Emirates) | **828 m** | https://www.ncesc.com/geographic-pedia/how-tall-is-burj-khalifa |

**Calculations**

1. **What percentage of the Burj Khalifa’s height is the Eiffel Tower?**  
   (330 m / 828 m) × 100 = 39.855072%  
   Rounded to two decimal places: **39.86 %**.

2. **How many Eiffel Towers stacked would reach the Burj Khalifa’s height?**  
   828 m / 330 m = 2.5090909  
   Rounded to two decimal places: **2.51** Eiffel Towers.  

   (Since you can’t have a fraction of a tower in practice, at least **3** Eiffel Towers would be needed to exceed the Burj Khalifa’s height.)

**Answer**

- The Eiffel Tower is **330 m** tall.  
- The Burj Khalifa is **828 m** tall.  
- The Eiffel Tower’s height is **39.86 %** of the Burj Khalifa’s height.  
- About **2.51** Eiffel Towers stacked would reach the Burj Khalifa’s height (i.e., three full towers would exceed it).

============================================================
COMPARISON
============================================================

--- Token usage: single agent ---
LLM            calls    prompt  completion     total
agent              5      4034         871      4905
TOTAL              5                            4905

--- Token usage: multi agent ---
LLM            calls    prompt  completion     total
manager            3      1891         930      2821
search_llm         3      1645         428      2073
maths_llm          3      1010         379      1389
TOTAL              9                            6283

Single: 4905 tokens over 5 LLM calls
Multi:  6283 tokens over 9 LLM calls
The single agent used fewer tokens (by 1378, 28% of single).
```

## 6. Common Pitfalls & Debugging Notes

* **Tool Choice Enforcement**: Some models (such as `openai/gpt-oss-120b`) may ignore `tool_choice="none"` or occasionally invent invalid browser-style tool calls that Groq rejects.

* **Free-Tier Rate Limits**: Running multiple chained LLM calls in quick succession can hit Groq's free-tier limit (e.g., 8,000 tokens per minute, returning `429` wait errors).

* **Excessive Re-Verification**: Instruct search agents to take the first reasonable number and avoid re-verifying facts repeatedly so they do not exhaust the 5-attempt cap.

* **Human Oversight**: When using AI coding assistants to generate and run agent code, review what is being built and how bugs are fixed rather than letting it run blindly.

## 7. Key Engineering Takeaways

1. **Start Single-Agent First**: If a single-agent system achieves around **85% accuracy** and works reliably, keep it simple—*"If something is working, don't touch it."*

2. **Expect Higher Cost with Multi-Agent**: Splitting work across agents increases communication overhead, LLM call count, and token bills.

3. **Next Step**: **Agent Evaluation**—measuring and benchmarking agent accuracy systematically, similar to RAG Evaluation.