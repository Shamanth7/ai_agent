# AI Agent Evaluation Interview 

This module covers the core concepts of **AI Agent Evaluation**—specifically the key areas tested in AI engineering interviews. Rather than jumping straight into ready-made evaluation libraries or writing evaluation code, this session builds a clear conceptual foundation covering why agents are hard to test, the three levels of agent evaluation, who performs the evaluation, and how to construct a Golden Dataset.

---

## 1. Why Is Evaluating AI Agents Hard?

An AI agent at its core is an **LLM with access to tools**. Traditional software testing relies on determinism, which breaks down when applied to LLM-based agents:

### Traditional Software (Deterministic)
- You know the exact expected path and output in advance.
- **Amazon Example**: A user views an item, completes payment, and receives the delivery; if payment succeeds without delivery, that is clearly a bug.
- **PhonePe Example**: Sending ₹100 to Rajesh must deduct ₹100 from your account and credit ₹100 to Rajesh's account; any other outcome is wrong.
- Because behavior is deterministic, standard **unit tests** (testing individual functions) and **integration tests** work reliably.

### AI Agents (Non-Deterministic)
- Just like an LLM, an AI agent does not produce identical outputs every time.
- **ChatGPT Example**: Asking *"Who is Pratyush Narayan?"* in two separate tabs can yield two different responses—one describing him as a software engineer at Akamai and a YouTuber, and another describing him as an Instagram creator with 250K followers. Both answers are factually correct, yet they are not identical line-by-line.
- Because multiple distinct outputs can all be valid (or partially valid, or all wrong), rigid deterministic pass/fail checks fail to evaluate AI agents.

---

## 2. The 3 Levels of AI Agent Evaluation

Evaluating an AI agent requires checking more than just whether it returned an answer. Agent evaluation is broken into three levels:

```text
User Task ("Book a 3-star hotel in a city with a beach")
   │
   ├──► Level 3: Component / Unit Test ──► Does each tool work in isolation? (e.g., valid JSON)
   │
   ├──► Level 2: Trajectory (Path)     ──► Optimal tool order & arguments? No infinite loops?
   │
   └──► Level 1: Final Output          ──► Was a 3-star hotel actually booked in a beach city?
```

### Level 1: Final Output / Outcome Check
Checks strictly whether the requested task was completed correctly, without inspecting how the agent achieved it.
- **Example Task**: *"Book a 3-star hotel in a city which has a beach"* using a hotel-booking tool (e.g., Paytm) and a location tool (e.g., Google Maps).
- **Pass**: A 3-star hotel is booked in a city that has a beach.
- **Fail**: Booking a 3-star hotel in Patna (no beach), booking a 5-star hotel in Chennai (has a beach, wrong star rating), or failing to book any hotel.

### Level 2: Trajectory (Path) Evaluation
Evaluates **how** the agent reached the final outcome—which tools it called, in what order, with what arguments, and whether it wasted steps.
- **Comparing Two Valid Paths for the Hotel Task**:
  1. **Trajectory 1 (Optimal)**: First call the city/location tool to find cities with beaches (e.g., ~3,000 cities), then call the hotel tool to search and book a 3-star hotel in one of those cities.
  2. **Trajectory 2 (Suboptimal / Brute Force)**: First search all 3-star hotels worldwide (e.g., 3 lakh or 2 crore hotels), then filter for which ones are located in a beach city.
  - Even though both trajectories produce a valid 3-star hotel booking in Chennai, **Trajectory 1** is far better because there are vastly fewer cities than hotels.
- **Catching Redundant Calls & Infinite Loops**:
  - Trajectory evaluation also catches agents that call the same tool repeatedly (for example, calling the city tool three times in a row after already receiving the city list on the first call) or get stuck in an infinite failure loop.
  - Unnecessary tool calls directly increase latency and API token cost.
- **DSA Analogy**: Checking the final outcome is like checking whether your code passed LeetCode test cases; evaluating the trajectory is like checking whether you solved it with **brute force** or an **optimal approach**.

### Level 3: Single Component / Unit Testing
Tests complex individual tools or components in isolation, just like unit testing a `sum(a, b)` function in traditional software engineering.
- Simple tools like a calculator rarely fail on their own.
- Complex tools—such as a **resume parser** that reads a PDF, extracts fields like `name`, `email`, and `phone`, and converts them into valid JSON—have many potential failure points.
- Level 3 tests these complex components individually with sample inputs to verify they work reliably on their own before evaluating the full agent.

---

## 3. Who Evaluates the Agent?

Depending on how deterministic a component or step is, evaluation is performed by one of three evaluators:

| Evaluator | Best Suited For | Examples |
| :--- | :--- | :--- |
| **1. Code** | Deterministic tools and structural validation | Verifying a calculator returns `4` for `2 + 2`, or checking that a resume parser outputs valid JSON with required fields (`name`, `email`, `phone`). |
| **2. LLM-as-a-Judge** | Non-deterministic outputs where rigid string-matching code cannot be written | Judging whether a web search tool (e.g., Tavily) accurately answered *"Who is Pratyush Narayan?"* and estimating its accuracy. |
| **3. Human Review** | Complex, nuanced evaluations | Inspecting agent trajectories to verify whether the sequence of tool calls makes logical sense. |

---

## 4. Building a Golden Dataset

A **Golden Dataset** is your curated suite of test scenarios defining how the agent should behave across real-world situations.

For example, if you are building a **Zomato customer-support AI agent**, scenarios might include refund requests, order cancellations, rescheduling, complaints, requests to speak to a human, photo uploads, or out-of-scope queries (such as asking for a Python program).

Every entry in a Golden Dataset contains **four components**:

1. **Input (Scenario)**: The user request or event (e.g., *"The food wasn't good, give me a ₹300 refund"*).
2. **Expected Tools**: The specific tools the agent is expected to invoke (e.g., if the Zomato bot is not allowed to issue refunds autonomously, it must call `call_human` or `email_human` for approval before processing the refund).
3. **Expected Arguments**: The exact parameters or messages passed to those tools (e.g., telling the human agent that the customer wants a refund along with the `order_id`—not mistakenly sending a cancellation request).
4. **Success Check**: Verification that the overall task succeeded.

### Example Golden Dataset Entry (JSON)

```json
[
  {
    "id": 1,
    "input": "The food wasn't good, give me a ₹300 refund for order #ZMT-9042.",
    "expected_tools": ["email_human"],
    "expected_arguments": {
      "order_id": "ZMT-9042",
      "reason": "Customer requested a ₹300 refund due to poor food quality"
    },
    "success_check": "Escalated refund request with valid order_id to human support without issuing an unauthorized autonomous refund."
  }
]
```

### How Large Should a Golden Dataset Be?
The size scales with system complexity:
- **Simple Agent**: `2–10` test cases
- **Mid-Scale Production Agent (e.g., Zomato support)**: `~1,000` test cases
- **Enterprise / Web-Scale System (e.g., Google)**: `~100,000` test cases

---

## 5. Key Interview Takeaways

1. **Non-Determinism Breaks Exact-Match Testing**: Agents require behavioral and semantic evaluation rather than brittle string matching.
2. **Evaluate All 3 Levels**: Don't stop at **Final Output**—check **Trajectory** (tool order, arguments, cost/loops) and **Component Unit Tests** (schema/JSON integrity).
3. **Match the Evaluator to the Task**: Use **Code** for deterministic/structural checks, **LLM-as-a-Judge** for semantic outputs, and **Human Review** for nuanced trajectory audits.
4. **Structure Your Golden Dataset Properly**: Always define `input`, `expected_tools`, `expected_arguments`, and `success_check`, scaling dataset size to system complexity.