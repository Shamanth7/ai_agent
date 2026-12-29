# AI Security (Eval, Observability & Guardrails)

**AI Development**—covering RAG, AI Agents, LangGraph, MCP Servers, and building projects like the Coding Agent—this module introduces one of the most frequently asked topics in AI engineering interviews: **AI Security and Evaluation**. Just as no traditional software is shipped without security, building an AI system is not enough on its own.

This introductory lecture breaks down the **three pillars of AI Security & Evaluation**—**Eval**, **Observability**, and **Guardrails**—and explains how they work together before implementing and stress-testing them in upcoming sessions.

---

## 1. The 3 Pillars of AI Security & Evaluation

Whenever you build an AI system (a RAG pipeline, an Agentic system, or an MCP server), you must verify two things: that it is **not vulnerable** and that it **performs as expected**. This rests on three core pillars:

```text
                        [ AI SYSTEM ]
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
    1. EVAL           2. OBSERVABILITY        3. GUARDRAILS
 (Overall Result)    (Component-Level Debug) (Security Rules)
  "Did it pass?"      "Where/why did it fail?" "Block misuse"
```

---

## 2. Pillar 1: Eval (Evaluation)

**Eval** (short for Evaluation) is an overall metric for your AI system. You write a suite of test cases to check whether the system is working properly, underperforming, hitting bugs, or incurring excessive costs.

* **Coding Agent Example**: If you pass 15 bugs as test cases to your coding agent and it solves all 15, the system is working correctly. If it only solves 10, you know 5 failed and need attention. Eval also flags cost anomalies—for example, if solving a single bug generates a ₹1 lakh bill, the system is not viable.
* **The Cricket Match Analogy**: Seeing *"India won by 15 runs"* or *"India lost by 15 runs"* is an Eval result. It tells you the high-level outcome—whether things went right or wrong—but it does not tell you **why**.

---

## 3. Pillar 2: Observability

If Eval tells you *"India lost by 15 runs"*, **Observability** lets you inspect the match over-by-over and ball-by-ball to pinpoint the exact component-level failure—such as losing 3 wickets in the 14th over, conceding 36 runs in the 15th over, dropping catches, or an umpiring error in the 10th over.

Observability consists of three building blocks: **Logs**, **Spans**, and **Traces**.

```text
[ Trace: End-to-End Task / Full 20-Over Match ]
   ├── [ Span 1: LLM Call 1   (Input, Output, Tokens/Cost, Latency, Errors) ] ── Over 1
   ├── [ Span 2: Tool Call 1  (Input, Output, $0 Cost, Latency, Errors)     ] ── Over 2
   └── [ Span 3: LLM Call 2   (Input, Output, Tokens/Cost, Latency, Errors) ] ── Over 3
         └── [ Log: Single-line event record (e.g., "LLM called at 10:00 AM") ] ── 1 Ball
```

### 1. Log
* A single-line record printed by software (for example, `"LLM was called at 10:00 AM"`).
* By itself, a log gives minimal diagnostic insight—similar to knowing only that 4 runs were scored on a single ball.

### 2. Span
* The complete breakdown of **one individual call**—whether it is an LLM call or a Python tool/function call.
* A single span captures **five details**:
  1. **Input**: The prompt sent to the LLM or arguments passed to the tool.
  2. **Output**: The response or result returned.
  3. **Cost / Tokens**: Tokens consumed and money spent (applicable to LLM calls; local Python functions do not incur token cost).
  4. **Time**: Latency or execution duration of that step.
  5. **Errors**: Whether any error occurred during the call.
* **Cricket Analogy**: Inspecting what happened across one entire over.

### 3. Trace
* A combination of **all spans across an entire end-to-end task**.
* For example, when a coding agent solves a single bug, it may run $\text{LLM Call 1} \rightarrow \text{Tool Call 1} \rightarrow \text{LLM Call 2}$. Each step produces its own span, and the Trace combines all of those spans into one unified execution record.
* **Cricket Analogy**: Combining all 20 overs' spans into the full 20-over match view so you can pinpoint the exact turning point (such as the 12th over where the match was lost).

---

## 4. Pillar 3: Guardrails

### The Highway & Staircase Railing Analogy
When driving on a mountain highway or walking up stairs, steel fencing or a railing (**guardrail**) prevents cars or people from going off the edge. In AI engineering, **Guardrails** serve the exact same purpose: they are a set of rules and security measures that keep your AI agent from performing dangerous, illegal, or unintended actions.

### Real-World Examples
* **Protecting Your System**: If someone sends a prompt like *"Delete Windows from this laptop"* to your coding agent, guardrails ensure the agent refuses instead of executing the command. Similarly, a coding agent should refuse out-of-scope requests like generating images.
* **Preventing Illegal or Explicit Outputs**: Platforms like ChatGPT and Claude refuse requests to generate explicit sexual content or instructions for hacking websites like IRCTC—even if the user claims it is *"just for learning"* or *"for a hackathon"*.
* **Permission Gates**: When Claude Code asks for explicit user confirmation (e.g., *"I need your permission for this"*) before editing sensitive files, that is a guardrail in action.

### Important Caveat
Guardrails are **not 100% foolproof**—clever prompts (prompt injections/jailbreaks) can sometimes find loopholes to trick an LLM. However, the more detailed and thorough your guardrail rules are, the harder it becomes for anyone to bypass your system.

---

## 5. Summary & Next Steps

| Pillar | Core Question Answered | Key Components / Analogy |
| :--- | :--- | :--- |
| **Eval** | Is the system working overall? | Test cases, pass/fail accuracy, cost checks *(Match Win/Loss)* |
| **Observability** | Where and why did a failure happen? | Logs (single line), Spans (5 details per call), Traces (full task) *(Ball / Over / Match)* |
| **Guardrails** | How do we block misuse and attacks? | Security rules, scope limits, permission checks *(Highway Railing)* |

*(Hands-on implementation and stress-testing of Eval, Observability, and Guardrails are covered in the upcoming sessions.)*