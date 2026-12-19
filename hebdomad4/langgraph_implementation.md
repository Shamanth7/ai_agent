# LangGraph Implementation

This module is the hands-on "Hello World" implementation of **LangGraph**, following the conceptual introduction from the previous session. **No AI or LLM is used in this project**—the sole focus is understanding how LangGraph code works, how its components connect, and how it replaces messy `if-else` logic with a clean, flowchart-like framework.

---

## 1. Project Overview & Problem Statement

LangGraph is simply a Python framework that structures complex branching and looping workflows—turning what would otherwise be 200 lines of tangled `if-else` code into a clear graph.

To see how LangGraph works without any AI complexity, this project solves a simple DSA-style problem:

* **Input**: A starting integer (e.g., `5`).
* **Rule**: Keep doubling the number as long as it is **less than 100** (`< 100`).
* **Exit**: As soon as the number reaches or exceeds `100`, print it and finish the program.

---

## 2. Core Building Blocks in Code

LangGraph models a flowchart using three core components:

```text
[Entry: "double"] ──► (Doubles number)
      ▲                      │
      │                      ▼
      └── (< 100) ─── [decision(state)] ─── (>= 100) ──► ["finish"] ──► [END]
```

### 1. State (`TypedDict`)

* **Concept**: A shared whiteboard visible to every worker in the program. Whenever data changes (such as `number` going from `5` to `10` to `20`), it is updated on this board.
* **In Code**: Defined as a Python `TypedDict` class:

  ```python
  class State(TypedDict):
      number: int
  ```

* Nodes can only read and update keys that are explicitly declared in `State`.

### 2. Nodes (Python Functions)

* **Concept**: The workers (analogous to engineers on a team) that directly read and modify the data on the `State` whiteboard.
* **In Code**: Standard Python functions that:
  1. Accept `state: State` as an argument.
  2. Return a dictionary (`dict`) with key-value pairs for the `State` fields they want to update.
* **Nodes vs. Helper Functions**: A function that does not directly modify `State` and does not return a `dict` (such as our `decision` router function, or an office chai server who isn't working on the project board) is a general helper function, not a node.

### 3. Edges (Direct & Conditional Routing)

* **Concept**: The lines connecting nodes in the graph.
* **Conditional Edges (`add_conditional_edges`)**: Route execution dynamically based on a decision function's output. Here, `decision(state)` checks if `state["number"] < 100` and returns `"double"` (looping back) or `"finish"` (exiting the loop).
* **Direct Edges (`add_edge`)**: Fixed transition from one node to the next—here, routing `"finish"` directly to `END`.

---

## 3. Environment Setup

Running locally on your own machine (e.g., with `uv`) is recommended over Google Colab to avoid editor autocomplete and execution hiccups.

```bash
# Create and activate a virtual environment, then install dependencies
uv add langgraph
```

---

## 4. Implementation Code (`main.py`)

```python
"""
main.py
"Hello World" LangGraph Implementation (No LLM/AI).
Doubles an input number until it reaches or exceeds 100 using State, Nodes, and Edges.
"""

from typing import TypedDict
from langgraph.graph import StateGraph, END


# 1. Define the Shared State (Whiteboard)
class State(TypedDict):
    number: int


# 2. Define Nodes (Must accept State and return a dict)
def double(state: State) -> dict:
    """Reads the current number from State, doubles it, and updates State."""
    board_num = state["number"]
    new_num = board_num * 2
    print(f"In double: {new_num}")
    return {"number": new_num}


def finish(state: State) -> dict:
    """Reads and prints the final number without modifying it."""
    board_num = state["number"]
    print(f"In finish: {board_num}")
    return {"number": board_num}


# 3. Define Helper / Routing Function (Not a Node; returns a string)
def decision(state: State) -> str:
    """Determines whether to keep doubling or finish."""
    if state["number"] < 100:
        return "double"
    else:
        return "finish"


# 4. Build and Compile the Graph
builder = StateGraph(State)

# Add nodes (keeping node name and function name identical avoids confusion)
builder.add_node("double", double)
builder.add_node("finish", finish)

# Set starting node
builder.set_entry_point("double")

# Add conditional loop edge from 'double'
builder.add_conditional_edges(
    "double",
    decision,
    {
        "double": "double",
        "finish": "finish",
    },
)

# Add direct exit edge from 'finish' to END
builder.add_edge("finish", END)

# Compile into an executable graph
graph = builder.compile()


# 5. Invoke the Graph
if __name__ == "__main__":
    result = graph.invoke({"number": 5})
    print(f"Final State: {result}")
```

---

## 5. Execution Output & Trace

Running `python main.py` with initial state `{"number": 5}` produces:

```text
In double: 10
In double: 20
In double: 40
In double: 80
In double: 160
In finish: 160
Final State: {'number': 160}
```

1. Execution starts at `double`, which reads `5`, doubles it to `10`, prints it, and updates `State`.
2. `decision` sees `10 < 100` and routes back to `double`.
3. This repeats through `20`, `40`, `80`, and `160`.
4. Once `number` reaches `160` (`>= 100`), `decision` returns `"finish"`, routing to `finish`, which prints `160` and exits via `END`.

---

## 6. Key Takeaways

* **Pure Python Logic First**: LangGraph is not tied exclusively to AI/LLMs—any stateful branching program can be modeled as a graph.
* **Strict Node Contract**: Every node takes `State` and returns a `dict` containing only keys defined in `State`.
* **Experiment**: Try adding new nodes, updating multiple fields in `State`, and mixing normal edges with conditional edges to build intuition before wiring in LLMs.