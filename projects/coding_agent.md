# Project: Design Your Coding Agent

This project guides you through designing your own **Coding Agent**—similar to Claude Code, Codex, or Gemini's coding agent—so you understand how AI coding assistants inspect codebases, apply targeted edits, request approval, and run tests under the hood, both for building projects and for answering technical interview questions.

---

## 1. Why Pasting Whole Codebases Fails

For small, self-contained problems like a 40-line LeetCode *Two Sum* solution, copying and pasting code directly into ChatGPT works. At a large company like Amazon—with 10 lakh (1 million) lines of code, 5,000 files, and multiple Git repositories—pasting the entire codebase is impossible.

- **Context Window Limits**: Every LLM has a finite context window (for example, 1 million tokens) that limits how much information it can process at once.
- **Information Overload**: Just as a human cannot absorb a 40-hour video all at once without forgetting earlier details, dumping a massive codebase into an LLM causes it to lose track or stop working effectively.

---

## 2. The Core Mental Model: The Intern Analogy

A coding agent simulates how a new human **intern** troubleshoots a bug on their first day at a large company without prior knowledge of the codebase.

Suppose a senior engineer reports a bug in plain English: the Amazon website's Diwali sale discount button is supposed to give a **10% discount**, but users are only getting **5%**, and it needs to be fixed and merged. Without being told which file to open, the intern does not read the entire codebase from start to finish. Instead, they follow a targeted workflow:

1. **Search the Codebase**: Open VS Code and search for `"discount"` to narrow the project down to only the relevant files (for example, 5 files).
2. **Search Inside Target Files**: Even if a single file has 5 lakh lines, search within that file for `"discount"` to locate the exact function (such as `calculate_discount`, where `5%` was written instead of `10%`).
3. **Edit Only the Faulty Line**: Replace only the specific erroneous value rather than erasing and rewriting the entire file.
4. **Ask for Senior Approval**: Show the proposed change to a senior engineer to confirm it looks right.
5. **Run Tests & Iterate**: Run unit tests to verify users actually receive 10%. If the tests fail, investigate and fix again; once they pass, push the fix.

---

## 3. System Architecture: LLM + 5 Core Tools

A coding agent consists of an **LLM** (such as Groq) paired with **5 operational tools** that mirror the intern's workflow:

```text
User Bug Report (English)
        │
        ▼
   [ LLM Brain ] ◄─────────────────────────────────────────────┐
        │                                                      │
        ├──► 1. Search Codebase (keyword) ──► Matching files   │
        ├──► 2. Search File (file, keyword) ► Line numbers     │
        ├──► 3. Replace Line (file, line_no, new_code)         │
        ├──► 4. Human Approval (Accept / Reject)               │
        └──► 5. Run Tests ──────────────────► Pass / Fail ─────┘ (Loop if Fail)
                                                   │
                                                 (Pass)
                                                   ▼
                                          [ Bug Fixed / Done ]
```

### Tool Responsibilities

| Tool | Responsibility | Key Rule |
| :--- | :--- | :--- |
| **1. Search Codebase** | Finds which files in the codebase contain a target keyword (e.g., `"discount"`). | Avoids reading unrelated files. |
| **2. Search File** | Searches inside a specific file to return exact matching line numbers and functions. | Prevents loading huge files (e.g., 5 lakh lines) into the LLM's context. |
| **3. Replace Line** | Replaces a single target line (e.g., line 70 in `server.py`) with the updated code. | Never delete and rewrite the entire file. |
| **4. Human Approval** | Prompts the user with an `Accept` / `Reject` confirmation before finalizing changes. | Simulates the senior engineer review step. |
| **5. Run Tests** | Executes the codebase's test suite and returns pass/fail results. | If tests fail, the failure is sent back to the LLM to inspect and fix again. |

*(Production assistants like Claude Code and Codex add layers such as MCP servers, context management, and sandboxing, but they are built on this same core architecture.)*

---

## 4. How to Build & Test Your Project

1. **Implement the LLM and Tools**: Wire up an LLM with the 5 tools above (`search_codebase`, `search_file`, `replace_line`, `human_approval`, and `run_tests`).
2. **Create a Buggy Test File**: Write a sample file and intentionally introduce a simple or complex bug along with tests.
3. **Verify End-to-End**: Give your coding agent the bug description in English and verify that it searches for files, pinpoints the line, replaces only that line, asks for your approval, and passes the tests.