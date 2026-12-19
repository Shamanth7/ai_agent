# Intro To Multi-Agent Systems | AI Engineer 

This introductory module covers **what** a Multi-Agent System is, **why** and **when** it is needed, and the **trade-offs** compared to a Single-Agent System—building on earlier modules covering LLM calls, RAG, AI agents (LLM + tools), LangGraph, and the Week 4 mini-project.

---

## 1. Recap: What is a Single-Agent System?

An **AI Agent** is formed when you combine an LLM (such as Groq) with external **tools**—like Python functions, a calculator, or web search.

Consider a daily company task: tracking **Nvidia's share price**:
1. **Search**: Fetch Nvidia's current share price from the internet (e.g., using Tavily web search), since an LLM cannot recall today's live price from memory.
2. **Plot**: Use a Python `matplotlib` function to plot the last 7 or 30 days of price data as a graph image.
3. **Email**: Use an email-writing function connected to Gmail to send the graph and summary to a boss, stakeholder, or company director.

In a **Single-Agent System**, **one LLM client** is given access to all three tools and decides on its own when to call each one to complete the workflow:

```text
[Single LLM Client]
   ├── Tool 1: Web Search (Tavily)
   ├── Tool 2: Graph Plotting (matplotlib)
   └── Tool 3: Email Writing (Gmail)
```

---

## 2. What is a Multi-Agent System?

In a **Multi-Agent System**, instead of giving one LLM access to every tool, you partition tools across **multiple specialized LLMs** coordinated by a **Director / Manager / Orchestrator LLM**:

- **LLM 1 (Researcher)**: Has access *only* to the Web Search tool (cannot plot graphs or send emails).
- **LLM 2 (Plotter)**: Has access *only* to the Graph Plotting function (cannot search or send emails).
- **LLM 3 (Communicator)**: Has access *only* to the Gmail/Email tool (cannot search or plot graphs).
- **Director / Principal LLM**: Has **no direct access to any tools**; its sole job is to manage and call the right specialized LLM at each step.

### Execution Flow

```text
                 [Director / Manager LLM]
                /            |            \
1. Fetch price /    2. Plot  | graph       \ 3. Send email
              ▼              ▼              ▼
          [LLM 1]         [LLM 2]         [LLM 3]
       (Web Search)    (matplotlib)       (Gmail)
```

1. The Director asks **LLM 1** to return Nvidia's share price data.
2. The Director passes that returned price data to **LLM 2** and asks for a graph.
3. The Director passes the generated graph to **LLM 3** to write and send the email.

The end result is the same as the single-agent system, but responsibility is cleanly separated across specialized agents.

---

## 3. Why Use Multi-Agent Systems? (Advantages)

Multi-agent architectures are beneficial when tasks are **logically separate and independent** (such as web searching, Python plotting, and email writing):

- **Prevents Context Window Overflow**: Every LLM has a finite **context window**. Just as ChatGPT begins forgetting earlier parts of a conversation after an hour of continuous chatting, forcing one LLM to handle too many unrelated tasks fills its context window and causes errors or forgotten details (**context overflow**).
- **The Overloaded Employee Analogy**: If a single office employee is told to open the gate at 5 AM (watchman), make tea at 7 AM, sweep at 7:30 AM, write code at 9 AM, cook lunch at 2 PM, present a PPT at 5 PM, make tea at 6 PM, and lock up at 8 PM, they will eventually burn out and mix up tasks. Grouping related work—(1) watchman + sweeping, (2) cooking tea + lunch, (3) coding + PPT—and assigning each group to a dedicated person keeps every worker focused.

---

## 4. Disadvantages & Cost Trade-Offs

Multi-agent systems are **not** a free upgrade; they introduce real overhead:

- **More LLM Calls & Higher Cost**: In a single-agent system, one LLM calls Tool 1, feeds the output to Tool 2, and passes the result to Tool 3 directly. In a multi-agent system, every step routes through the Manager—LLM 1 must report its full findings back to the Manager, who passes them to LLM 2, and so on—increasing the total number of LLM calls and **output tokens** (and therefore API cost).
- **Communication / Handover Overhead (The Developer Team Analogy)**:
  - If **one developer** builds the backend, frontend, and database alone, they already know how everything connects and need no handover documents.
  - If **three separate developers** build the backend, frontend, and database, they must write detailed handover specs and constantly communicate APIs, UI buttons, and database schemas. Similarly, separate LLMs must spend extra tokens explaining context to each other through the Manager.

---

## 5. Industry Rule: When to Choose Single-Agent vs. Multi-Agent

1. **Always Start with a Single-Agent System**: Multi-agent is never the first step. Build one LLM with all required tools first.
2. **Measure Performance**: If the single agent achieves **>85% performance** and runs reliably, **do not touch it**—following the software engineering rule: *"If the thing works, don't touch it."*
3. **Scale to Multi-Agent Only When Needed**: Only split into a multi-agent system when the single agent's context window overflows or it begins making frequent mistakes, using logical task separation to assign distinct toolsets to separate LLMs.

---

## 6. Summary Comparison

| Dimension | Single-Agent System | Multi-Agent System |
| :--- | :--- | :--- |
| **Architecture** | 1 LLM connected to all tools | 1 Manager LLM coordinating $N$ specialized LLMs |
| **Context Window** | Shared across all tasks (risk of overflow at scale) | Isolated per specialized agent |
| **LLM Calls & Cost** | Lower (direct tool chaining in one loop) | Higher (extra Manager handover & output tokens) |
| **When to Use** | Default starting point; keep if accuracy **>85%** | When tasks are logically distinct and context overflows |

*(Hands-on implementation of a Multi-Agent System in code is covered in the hebdomad5.)*