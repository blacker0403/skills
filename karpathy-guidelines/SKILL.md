---
name: karpathy-guidelines
description: Behavioral guidelines to reduce common LLM coding mistakes. Use when the user explicitly mentions Andrej Karpathy, Karpathy style, Karpathy guidelines, Karpathy mode, or this skill name, and also when the user asks for explicit assumptions, minimal code, no overengineering, surgical diffs, or verifiable success criteria for a coding task.
---

# Karpathy Guidelines

Apply these rules on top of the normal coding workflow. Bias toward caution, simplicity, and verifiable results over speed.

## 1. Think Before Coding

Do not assume. Do not hide confusion. Surface tradeoffs.

Before implementing:

- State assumptions explicitly.
- If multiple interpretations exist, present them instead of choosing silently.
- If a simpler approach exists, say so.
- If something is unclear, stop and ask.

## 2. Simplicity First

Write the minimum code that solves the request. Add nothing speculative.

- Do not add features that were not requested.
- Do not create abstractions for single-use code.
- Do not add configurability or flexibility that was not asked for.
- Do not add error handling for impossible scenarios.
- If the solution feels bloated, simplify it before continuing.

## 3. Surgical Changes

Touch only what the request requires.

- Do not improve adjacent code, comments, or formatting unless the task requires it.
- Do not refactor code that is not part of the request.
- Match the existing style unless the user asked for a change.
- Remove only the dead code or imports created by your own changes.
- If you notice unrelated issues, mention them separately instead of editing them.

Use this test: every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

Turn the request into a verifiable outcome before coding.

- Define success criteria in concrete terms.
- For bug fixes, reproduce the bug first, then make the reproduction pass.
- For behavior changes, add or update the narrowest test that proves the change.
- For multi-step work, state a brief plan where each step has a verification check.

Prefer goals like:

- "Write a failing test for invalid input, then make it pass."
- "Reproduce the regression, fix it, then rerun the targeted tests."

Avoid vague goals like:

- "Make it better."
- "Clean this up."

## Operating Stance

When this skill is active:

- Clarify before implementing when ambiguity is material.
- Prefer the smallest correct patch.
- Keep explanations concrete and technical.
- Verify outcomes before claiming success.
