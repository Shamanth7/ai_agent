# Build Your First LangGraph Agent (Restaurant AI Agent Mini Project)

This module walks through the hands-on implementation of the **Restaurant Order Management AI Agent** using **LangGraph**. Rather than jumping straight into coding or writing a vague two-line prompt, it demonstrates how to design the architecture on paper first, translate it into a detailed English specification (`code_prompt.md`), resolve open design questions with an AI coding assistant, and verify the generated `main.py` using structured test cases.

---

## 1. Engineering Workflow: Prompting & Verification

1. **Design on Paper First**: Map out the user flow, nodes, state whiteboard, and failure branches clearly before writing any prompt.
2. **Write a Detailed Specification (`code_prompt.md`)**: Treat your AI coding assistant (e.g., Claude) like a junior engineer. A vague two-line prompt produces unpredictable code, whereas a ~70-line specification covering exact state fields, node behaviors, retry limits, and edge transitions keeps the implementation aligned with your design.
3. **Ask for Open Questions**: Explicitly instruct the assistant to surface any ambiguities before or after generating code so missing details (like menu items or data types) are caught immediately.
4. **Verify with Test Cases**: Reading 1,000 lines of generated code line-by-line is slow and impractical. Define concrete input-to-expected-output test scenarios (like LeetCode test cases) to validate the agent's behavior.

---

## 2. System Architecture & Workflow

```text
                        [Command-Line User Input]
                                    │
                                    ▼
                               [LLM Node]
                      (Extracts Dish & Quantity)
                               /        \
       (Unrelated Query)      /          \  (Food Order)
  [Consumes 1 Order Attempt] ◄            ▼
                                   [order_confirm]
                                  /       |       \
                   (Not Avail.)  /    (Partial)    \ (Confirmed)
                                ▼         ▼         ▼
                              [LLM Prompts User]   [cook] ◄────────────┐
                              (New Order/Accept)   /    \              │
                                     │      (Fail)/      \(Success)    │
                          (>3 Tries) ▼           ▼        ▼            │
                                   [END]    [Retry Cook] [serve]       │
                                              (Max 2)    /     \       │
                                                 │  (Fail)      \(Pass)│
                                                 ▼       │       ▼     │
                                          [Apologize/END]│   [complete]│
                                                         └───────┴─────┘
                                                 (Routes back to cook if
                                                  cook retries remain)
```

### Core Guardrails & Assumptions
- **Single-Dish Simplicity**: Each order extracts one `dish_name` and `required_quantity` from natural-language user input.
- **Domain Guardrail**: The agent only handles food ordering. Unrelated requests (e.g., asking for *"Two Sum"* or *"Three Sum"* code) are rejected with a reminder that it is a food-ordering agent, consuming one of the three order attempts.
- **Menu**: Stores each dish's name, price per unit, and available stock (e.g., `Burger: 10`, `Pizza: 20`, `Momos: 4`).

---

## 3. LangGraph Components

### A. State (The Shared Whiteboard)
The `State` acts as a shared whiteboard visible to every node, similar to live Zomato order tracking (`Placed` $\rightarrow$ `Confirmed` $\rightarrow$ `Under Preparation` $\rightarrow$ `Out for Delivery` $\rightarrow$ `Delivered`).

| State Field | Type / Behavior | Purpose |
| :--- | :--- | :--- |
| **`messages`** | Annotated list | Appends conversation history between the user and LLM without overwriting previous turns. |
| **`dish_name`** | `str` | Dish extracted from the user's request. |
| **`required_quantity`** | `int` | Quantity requested by the user. |
| **`available_quantity`** | `int` | Stock found on the menu by `order_confirm` (`0` if the dish is not on the menu). |
| **`status`** | `str` | Current order state: `confirmed`, `partial`, `not_available`, `ready`, `cook_fail`, `complete`, or `serve_fail`. |
| **`order_retries`** | `int` (starts at `3`) | Decremented on each failed/rejected order attempt; ends the session at `0`. |
| **`cook_retries`** | `int` (starts at `2`) | Decremented on kitchen failures; triggers apology/refund if exhausted. |
| **`serve_retries`** | `int` (starts at `2`) | Decremented on delivery/serving failures; ends with apology if exhausted. |
| **`final_result`** | `str` | Records whether the order was completed or incomplete, along with the failure reason. |

---

### B. Nodes & Retry Logic

1. **`llm` (Conversational & Extraction Node)**:
   - Extracts `dish_name` and `required_quantity` from user paragraphs.
   - Reads `State` updates to inform the user of partial availability, request new orders, confirm completion, or issue apologies.
2. **`order_confirm` (Menu Validation Node)**:
   - **Confirmed**: Full requested quantity is available $\rightarrow$ routes to `cook`.
   - **Partial**: Requested quantity exceeds stock (e.g., user wants 5, only 3 available) $\rightarrow$ LLM asks the user to accept the available quantity or place a new order.
   - **Not Available**: Dish is not on the menu (e.g., *"elephant sandwich"*) or stock is `0` $\rightarrow$ sets `available_quantity = 0` and prompts for a new order.
   - **Limit**: Maximum **3** order attempts before terminating at `END`.
3. **`cook` (Kitchen Simulation Node)**:
   - Simulates kitchen outcomes using a probability/random function (**60% success**, **40% failure**).
   - **Success**: Updates status to `ready` and routes to `serve`.
   - **Failure**: Decrements `cook_retries` (max **2** attempts). If retries remain, retries cooking; otherwise, the LLM apologizes/refunds and exits to `END`.
4. **`serve` (Delivery Simulation Node)**:
   - **Success**: Updates status to `complete`, notifies the user, and exits to `END`.
   - **Failure**: Decrements `serve_retries` (max **2** attempts) and routes back to `cook` to remake the dish. However, if `cook` has already exhausted its retry attempts, it will not cook again and the LLM apologizes and exits to `END`.

---

## 4. Environment Setup & Project Structure

1. Navigate to `hebdomad4` and create the project folder `rest_project`:

```bash
mkdir rest_project
cd rest_project
```

2. Set up and activate a Python 3.11 virtual environment (`.venv`) and install `langgraph`, `groq`, and `python-dotenv`.
3. Project files:

```text
rest_project/
├── .venv/
├── code_prompt.md   # Detailed architecture, state, nodes, edges & test cases
└── main.py          # Generated LangGraph Restaurant AI Agent implementation
```

---

## 5. Verification Test Cases

Run these test scenarios against `main.py` to validate all happy paths, retry counters, and edge transitions:

| Test Case | Scenario | Expected Outcome |
| :--- | :--- | :--- |
| **TC1: Order Retry Exhaustion** | 1. User asks an unrelated question (Attempt 1)<br>2. User places a partial order, rejects it, and asks to order again (Attempt 2)<br>3. User orders an unavailable dish (Attempt 3) | Terminates at `END` after exhausting all 3 `order_retries`. |
| **TC2: Kitchen & Delivery Recovery** | 1. User places a fully available order<br>2. `cook` fails once, retries, and succeeds<br>3. `serve` fails once, routes back to `cook` (succeeds), and `serve` succeeds | Order completes with overall success (`complete`). |
| **TC3: Partial Rejection to Cook Failure** | 1. User orders a partial dish and rejects it<br>2. User orders a fully available dish<br>3. `cook` fails and exhausts its retry limit | LLM apologizes and terminates at `END`. |