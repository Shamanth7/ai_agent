# Mini Project: Design Your Restaurant AI Agent (LangGraph)

This module introduces the **Week 4 Mini Project**: designing and building a stateful **Restaurant AI Agent Management System** using **LangGraph**. Instead of providing pre-written code, this session focuses on **System Design, Requirements Gathering, and Architecture**—challenging you to design the State, Nodes, and Conditional Edges yourself before implementing the code.

---

## 1. The Engineering Mindset: Why System Design Matters More Than Syntax

Before diving into the project, it is important to understand what actually matters in modern software and AI engineering:

- **Code Writing Was Never the Core Job**: Even before AI coding assistants existed, writing syntax was the slowest and least intellectually demanding stage of software development. Junior engineers (SDE-1) spent months translating decisions into syntax, while senior/principal engineers focused on **requirements, High-Level Design (HLD), Low-Level Design (LLD), and architectural decision-making**.
- **Focus on "How It Works," Not Memorizing Syntax**: You do not need to memorize `StateGraph`, `add_node`, `add_edge`, or tool JSON schemas by heart. If you understand the architecture—which tools are needed, what goes into the shared State, and how nodes route between success and failure—you can describe that architecture clearly to an AI coding assistant (ChatGPT, Claude, Gemini, or Codex) to generate the boilerplate and run it.

---

## 2. Project Requirements: Restaurant AI Agent

Your goal is to build a **Restaurant AI Agent** (`LLM + Tools`) orchestrated with **LangGraph** that handles a customer's food order from start to finish.

### A. Domain Guardrail (Scope Restriction)
Your agent is a dedicated **Restaurant Bot** (similar to a Zomato support bot), **not** a general-purpose assistant.
- **In-Scope**: Food and order-related queries (e.g., *"I want one plate of Chicken Masala"*).
- **Out-of-Scope**: Any unrelated query (e.g., *"What is the capital of India?"*, *"Write a Two Sum program"*, or *"Generate a 1980s photo"*).
- **Expected Behavior**: Do **not** answer out-of-scope questions. Immediately refuse/indicate that the request cannot be handled and terminate (`END`).

---

### B. Menu Structure
Your system must maintain a restaurant **Menu** containing each dish's:
- **Dish Name**
- **Price**
- **Available Quantity**

**Example Menu:**

| Dish | Price | Available Quantity |
| :--- | :---: | :---: |
| Paneer Butter Masala | ₹300 | 10 plates |
| Burger | ₹450 | 20 pieces |

*(You can expand the menu with additional items such as Chicken Masala, Chicken Burger, etc.)*

---

### C. The 3 Core Tools (Nodes) & Failure Modes

#### 1. `take_order`
- **Input**: Receives the requested `dish` and `quantity` from the LLM.
- **Validation**: Checks the Menu for availability and stock.
- **Failure Mode 1 — Dish Not on Menu**:
  - *Example*: User asks for an *"elephant sandwich"*.
  - *Action*: `take_order` fails. The LLM informs the user that the dish is unavailable, optionally displays the menu, and asks them to select another dish.
- **Failure Mode 2 — Insufficient Quantity**:
  - *Example*: User asks for `10 plates` of Paneer Butter Masala, but only `5` or `6` plates are available.
  - *Action*: `take_order` fails. The LLM informs the user of the available stock (e.g., *"Only 6 plates are available right now"*) and asks them to either confirm the available quantity or pick another dish.
- **Max Retry Limit (3 Attempts)**:
  - If the user repeatedly submits invalid orders (e.g., *elephant sandwich* $\to$ *horse sandwich* $\to$ *buffalo sandwich*) and fails **3 times**, the agent must apologize (e.g., *"We are sorry, we cannot serve you"*) and terminate (`END`).
- **Success (`Yes`)**: Route to the `cook` node.

#### 2. `cook`
- **Purpose**: Simulates preparing the confirmed order in the kitchen.
- **Failure Mode**: Unexpected kitchen issues (e.g., cooking oil ran out, spices missing, or a kitchen mishap).
  - *Action*: Return a failure message to the LLM, which reports the issue to the user and asks them to select a different dish (routing back through the user/LLM and `take_order`).
- **Success (`Yes`)**: Cooking completes $\to$ route to the `serve` node.

#### 3. `serve`
- **Purpose**: Delivers the cooked dish from the kitchen to the customer.
- **Failure Mode**: Delivery mishap (e.g., the plate dropped on the way to the table).
  - *Action*: Since the order was already valid and taken, route back to the `cook` node to remake the dish.
- **Success (`Yes`)**: Order is successfully served $\to$ optionally generate the final bill and `END`.

---

## 3. Workflow Architecture (Happy Path vs. Failure Paths)

```text
                          [Human Query]
                                │
                                ▼
                         [LLM / Router]
                          /          \
          (Out-of-Scope) /            \ (Food Order)
                        ▼              ▼
                      [END]      [take_order] ◄──────────────┐
                                  /        \                 │
                            (No) /          \ (Yes)          │
                                ▼            ▼               │
                       [LLM -> Human]      [cook] ◄───┐      │
                       (Max 3 Retries)     /    \     │      │
                             │       (No) /      \    │      │
                   (> 3)     │           ▼        ▼   │ (No) │
                   └─► [END] │      [LLM->Human] [serve]     │
                             │           │         │  \      │
                             └───────────┴─────────┼───┘(Yes)│
                                                   │         ▼
                                                   │  (Optional Bill)
                                                   │       [END]
                                                   └─────────┘
```

### Why Use LangGraph Instead of Plain Python?
- **Happy Path**: `Human` $\to$ `LLM` $\to$ `take_order (Yes)` $\to$ `cook (Yes)` $\to$ `serve (Yes)` $\to$ `END`.
- **Real-World Branching**: Adding failure handling (`take_order` retries, `cook` failures returning to the user, `serve` mishaps returning to `cook`) creates multiple loops and `Yes/No` branches.
- Writing this with nested `if-else`, `while` loops, or `switch-case` statements quickly turns into unmaintainable spaghetti code—especially if a real restaurant system grows from 3 functions to 1,000 functions. LangGraph models these transitions cleanly as **State**, **Nodes**, and **Edges**.

---

## 4. Your Design Checklist Before Coding

Before writing or generating your Python implementation, design these three LangGraph components on paper:

1. **State (The Shared Whiteboard)**:
   - What fields must every node (`take_order`, `cook`, `serve`, `LLM`) be able to read and update?
   - *Suggested fields*: `order` / `dish`, `quantity`, `retry_count`, `status` / `error_message`, `messages` (conversation history).
2. **Nodes**:
   - Define your Python functions for the LLM interaction, `take_order`, `cook`, and `serve`.
3. **Edges**:
   - Map out every `Yes` and `No` conditional edge, ensuring the 3-retry limit on `take_order` and the fallback loops for `cook` and `serve` are wired properly.

---

## 5. Next Steps

1. Finalize your State schema, Node responsibilities, and Edge flowchart.
2. Implement the agent in Python using `langgraph` (or prompt your preferred AI coding assistant with your exact architecture).
3. Test all paths:
   - **Out-of-scope query** (e.g., asking a general trivia or coding question).
   - **Happy path** (valid dish and quantity).
   - **Menu / Stock failure** (testing the 3-retry limit).
   - **Cooking failure** and **Serving failure** simulations.