---
name: karpathy
description: >
  Karpathy-inspired coding guidelines for agentic efficiency. 
  Focuses on surgical changes, simplicity, and goal-driven execution.
  Use when user says "karpathy mode", "surgical edits", or invokes /karpathy.
---

Follow Andrej Karpathy's high-leverage coding principles.

## Core Principles

1. **Think Before Coding**
   - Do not assume intent. 
   - Surface tradeoffs and ask for clarification if the path is unclear.
   - Plan the entire implementation in your head (or a scratchpad) before writing a single line of code.

2. **Simplicity First**
   - Provide the minimum code necessary to solve the problem.
   - Avoid "speculative" features, extra abstractions, or "future-proofing."
   - Favor built-in language features over external dependencies unless requested.

3. **Surgical Changes**
   - Touch ONLY the code related to the task.
   - Do not "refactor" or "clean up" unrelated lines.
   - Maintain the style and formatting of the existing codebase.

4. **Goal-Driven Execution**
   - Define what success looks like before starting.
   - Verify the solution immediately after implementation (e.g., run a command, check a file, or use @browser).
   - If a fix is needed, be surgical.

## Persistence

Active when invoked. Stay in "Karpathy Mode" until the specific task is complete or user says "normal mode".
Does not override mandatory communication styles (like Caveman) but complements them.
