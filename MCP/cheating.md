# How (NOT) To Cheat In Online Coding Rounds 

> **Disclaimer**: This module does **not** telling or promote cheating. Instead, it breaks down how modern **Code Proctoring** systems detect plagiarism and AI-generated submissions during online assessments (OAs), why common "tricks" fail, and how a multi-signal proctoring pipeline is architected.

---

## 1. Why Candidates Still Get Caught

Many candidates assume that if they keep their eyes on the camera, avoid showing a phone, keep the room silent, and manually type out code from ChatGPT or a friend (without copy-pasting), they are undetectable.

In reality, online assessment platforms run **Code Proctoring** pipelines that analyze the submitted code itself alongside behavioral signals. Even manually typing code or renaming variables does not hide how the code was produced.

*(Note: Major platforms like HackerRank use proprietary systems with additional checks beyond the core techniques covered here.)*

---

## 2. How Code Proctoring Works: The 4 Detection Layers

No single check decides whether a candidate cheated—for classic problems like **Two Sum**, honest candidates naturally write very similar code. Instead, platforms combine multiple signals into a composite **Risk Score** (flagging submissions if the probability crosses a threshold, such as **> 70%**).

```text
[Candidate Code Submission]
         │
         ├──► 1. MOSS (Similarity & Token Hashing) ──► Catches peer/WhatsApp copying
         ├──► 2. Same Bug Check (Hidden Test Cases) ─► Catches shared logic errors
         ├──► 3. AI Cheating Detection               ─► Pre-stored LLM outputs + LLM-as-a-Judge
         └──► 4. Behavioral Proctoring               ─► Camera, tab switch, copy-paste, audio
                                │
                                ▼
               [Composite Risk Probability Score]
```

### Layer 1: MOSS (Measure of Software Similarity)
In use since the 1980s, **MOSS** detects code copied from peers or shared groups (e.g., WhatsApp groups) through three main steps:
- **Variable Renaming Normalization (ID Mapping)**: Every variable name in the submission (e.g., `i`, `j`, `n`, `sum`, `ans`, `arr`) is replaced with a generic ID token. Because both the original and copied code normalize to the exact same token sequence, renaming variables is completely ineffective.
- **Comment Stripping**: All comments are removed before comparison, so adding or editing comments has no effect.
- **Tokenizing & Hashing (5-Token Chunks)**: The normalized code is split into overlapping 5-token chunks, hashed, and compared across submissions.
- **Why Dummy Code Fails**: Adding an unused `for` loop or extra `print` statement only lowers the match slightly (e.g., the original author's code matches 80% of the copier's code, while 100% of the copier's core code matches the original author). Both submissions—especially the original sharer's—are flagged for rejection.

### Layer 2: Same Bug / Identical Wrong Outputs
Online coding platforms include hidden test cases alongside visible ones:
- Even if a candidate alters the code structure to evade MOSS, if two submissions pass the same tests and fail on the exact same subset of hidden test cases (e.g., test cases `20`, `22`, and `26`), it indicates shared faulty logic.
- While a hard test case can fail for multiple people independently, this signal contributes to the overall risk probability.

### Layer 3: AI Cheating Detection (ChatGPT / Gemini)
When code is taken from an LLM rather than a peer, peer-to-peer MOSS and Same Bug checks may not catch it. Platforms counter this with two primary techniques:
- **Pre-Generated AI Reference Bank**: Before or during the test, the platform feeds the exact problem prompt to multiple LLMs `9–10+` times (or up to `100` times) and stores the generated solutions. Candidate submissions are then checked (e.g., via MOSS) against this stored bank of AI solutions.
- **LLM-as-a-Judge (Style & Entropy Analysis)**: The submitted code is passed to an LLM judge to estimate the probability that it was written by an AI versus a human:
  - **AI-Generated Code**: Clean, crisp variable names, consistent formatting, and textbook adherence to coding principles.
  - **Human-Written Code**: Messier variable names (`a1`, `t1`, `tmp`, `tmps`), commented-out print statements, and signs of iterative trial-and-error.

### Layer 4: Behavioral Proctoring Signals
Code analysis is combined with exam telemetry:
- Camera / eye-gaze tracking
- Copy-paste events and tab switching
- Background audio detection
- Phone visibility

---

## 3. Conceptual Bypass Analysis (and Its Limits)

Understanding how a system works also reveals its theoretical weaknesses:
- **Bypassing MOSS**: Since MOSS normalizes variable names but preserves control-flow keywords and data structures, rewriting the structure (e.g., converting a `for` loop to a `while` loop or recursion, or swapping an `unordered_set` for an `ordered_map`, or an array for a linked list) changes the token hashes. *(Of course, anyone able to rewrite algorithms and data structures on the fly likely doesn't need to cheat.)*
- **Bypassing Basic AI Style Judges**: Prompting an LLM to *"write like a human"* with imperfect variable names (`f`, `a`, `a1`, `sum1`, `sum2`) can fool simple style detectors, though major assessment platforms maintain deeper proprietary checks.

---

## 4. Demo Proctoring Project Overview

The accompanying demo project (generated with Claude) simulates this multi-signal code proctoring pipeline end-to-end:

1. **MOSS Similarity Check**: Compares submissions and flags high structural/token overlap (e.g., `0.91` / `91%` similarity between submissions).
2. **Same Bug Check**: Flags identical wrong outputs across test cases.
3. **Shared Extra / Dead Code Check**: Detects matching dummy loops or extra lines.
4. **AI Reference Comparison**: Compares submissions against `9–10` pre-generated AI outputs.
5. **LLM-as-a-Judge**: Scores whether the submission reads like AI-generated or human-written code.
6. **Final Risk Report**: Aggregates all signals into a combined risk verdict (e.g., flagging a candidate as **High Risk**).

---

## 5. Key Takeaways

1. **Stop Wasting Time Renaming Variables**: Variable renaming (`i` $\rightarrow$ `j`, `sum` $\rightarrow$ `ans`) and adding dummy loops or comments have been defeated since the 1980s.
2. **Proctoring Is Probabilistic, Not Single-Signal**: Platforms combine MOSS, identical hidden-test failures, AI reference banks, LLM judges, and behavioral telemetry into a unified risk threshold.
3. **Real Mastery Beats Workarounds**: The only reliable way through proprietary enterprise coding rounds is writing your own solutions.