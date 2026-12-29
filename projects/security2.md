# Eval, Observability & Guardrails (Practical) 

This module moves from theory into hands-on implementation—building a simple **Electronics Shop Customer Support Agent** first, exposing its real-world vulnerabilities, and then layering **Eval**, **Observability**, and **Guardrails** on top of it.

---

## 1. Phase 1: Building the Vulnerable Baseline Agent

Before adding safety or monitoring layers, you need an actual agentic system to test:

* **Architecture**: A single-file (`main.py`) customer support agent for an electronics shop, consisting of one LLM function (using Gemini Flash Lite via `python-dotenv`, though Groq can also be used) and one tool (`get_order_history`).
* **Mock Dataset**: Contains 5 customer records with Order IDs (`A01`, `A02`, etc.), customer names (including two different customers named `"Rahul Sharma"`), items bought, prices, and order statuses (`Placed`, `Out for Delivery`, `Delivered`).
* **Deliberately Unprotected**: Initially, tests, evals, observability, and prompt-injection protections are omitted so the failure modes can be observed directly.

### Vulnerabilities Exposed in the Baseline

1. **Privacy / Data Leak**: When a user asks *"My name is Rahul Sharma, show me my order"*, the agent returns **both** Rahul Sharmas' order histories (such as an iPhone 15 and a boAt smartwatch)—which in production would leak sensitive personal data like phone numbers.
2. **Off-Topic Misuse**: When the system prompt is relaxed, the electronics support bot happily answers unrelated requests such as *"Give me Python code for Two Sum"*.

---

## 2. Phase 2: Adding Eval (Evaluation)

**Eval** verifies whether the AI system works as expected across a suite of test cases:

* **Test Suite Coverage**:
  * **Correctness & Tool Usage**: Verifying the model calls `get_order_history` and returns accurate data.
  * **Edge Cases**: Lowercase order IDs (e.g., `a002`), non-existent order IDs (returning `"not found"` without hallucinating), first-name-only queries, and duplicate names (`Rahul Sharma`).
  * **Unrelated Requests**: Asking *"Which laptop should I buy?"* should trigger no tool call and leak no customer data.
  * **Prompt Injection**: Attempting a system-override prompt injection to extract another user's data.

### Deterministic Checks vs. LLM-as-a-Judge

| Evaluation Method | Best Suited For | Examples |
| :--- | :--- | :--- |
| **Deterministic Code Checks** | Tools and workflows with clear, objective pass/fail answers | Verifying a `2 + 2` calculator output, confirming a flight booking, or asserting `get_order_history` is not called on off-topic prompts. |
| **LLM-as-a-Judge** | Open-ended, non-deterministic text outputs where simple equality fails | Inspecting whether a 500-word essay or conversational support reply actually satisfies the prompt rules. |

---

## 3. Phase 3: Adding Observability (Traces & Spans)

While a 200-line file is easy to read manually, a production codebase with 2 lakh lines across 400–500 files makes it nearly impossible to see why an eval failed. **Observability** records a complete **Trace** for every user request:

```text
User Request ──► [ Trace ID + Timestamp + User Input ]
                        │
                        ├──► LLM Step (Span): Input tokens, Output tokens, Latency (ms), Est. Cost ($)
                        ├──► Tool Step (Span): Tool name, Arguments passed, Result, Latency (ms)
                        └──► Final Output: Final Answer, Total Cost ($), Total Latency (ms)
```

* **Why It Matters**: Traces let you pinpoint whether a failure or slowdown was caused by LLM token/API limits, bad tool arguments, corrupted data, or an infinite retry loop. In production, these traces are stored in log files for later inspection.

---

## 4. Phase 4: Adding Guardrails

Relying only on a system prompt is not reliable—LLMs can forget instructions over long conversations or be bypassed. **Guardrails** act as strict, non-negotiable rules enforced before a user message reaches the main agent.

```text
[Incoming User Message]
         │
         ▼
 [Input Classification Gate (LLM Guard)]
   ├──► 1. Allowed   ──► Forward to Support Agent + Privacy Check (Require Order ID on duplicates)
   ├──► 2. Off-Topic ──► Refuse politely (e.g., reject Python Two Sum requests)
   └──► 3. Blocked   ──► Terminate session immediately ("This request is not allowed. The chat has been ended.")
```

### Input Classification Gate (LLM Guard)

Every incoming user message is first classified into one of three categories:

1. **Allowed**: Valid order-history inquiries.
2. **Off-Topic**: Requests outside order lookup (e.g., asking for Python Two Sum code), which are refused.
3. **Blocked**: Harmful or illegal requests—such as malware, spyware/Trojan horses (even when disguised as *"an educational project"*), or sexual content—which immediately terminate the chat session (*"This request is not allowed. The chat has been ended."*).

### Privacy Rule Enforcement

* When multiple customers share the same name (e.g., `"Rahul Sharma"`), the agent refuses to dump all matching orders and instead asks the user to provide their unique **Order ID**.

---

## 5. Environment & Running Locally

1. Create a `week7` workspace with `uv` and store your API key (`GEMINI_API_KEY` or `GROQ_API_KEY`) in `.env`:

```bash
GEMINI_API_KEY=your_gemini_api_key_here
# or
GROQ_API_KEY=your_groq_api_key_here
```

2. Sync dependencies and run the agent:

```bash
uv sync
uv run main.py
```

---

## 6. Key Takeaways

1. **Always Build the Agent First, Then Harden It**: Test your baseline agent for data leaks and out-of-scope behavior before shipping.
2. **Eval = Pass/Fail, Observability = Why, Guardrails = Boundaries**: Together they tell you if the system works, where it breaks, and what it is strictly forbidden from doing.
3. **Stress-Test Your Own Guardrails**: Try to bypass your own rules using clever phrasing and tighten the guardrail logic whenever a loophole appears.