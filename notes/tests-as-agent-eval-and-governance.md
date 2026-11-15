---
title: "Tests as Agent Eval and Governance, Not Developer TDD"
maturity: alpha
description: Why mock-heavy unit TDD stalls AI-built codebases, and how reframing automated tests as immutable agent evals and boundary governance unlocks higher autonomy.
tags:
  - ai-workflow
  - agent-evals
  - software-engineering
date: 2026-11-15
---

### Inquiry

When building software with AI coding agents, do traditional unit tests help or hurt—and what role should automated tests play as you move toward higher agentic autonomy?

### Understanding

In an AI-authored project, traditional TDD paired with a blanket **Test Immutability** rule stalls iteration—mock-heavy assertions lock in internal call sequences during refactors while real integration bugs still slip through.

Moving up in agentic autonomy (from human-gated planning to unattended loops or parallel swarms) still requires fast, deterministic verification, split into two distinct roles instead of developer TDD:

- **Governance (Boundary & Invariant Checks):** Minimal, unmocked tests guarding irreversible boundaries—rollback safety, state transitions, and tamper-resistant gates. Protect these assertions; leave volatile internals free to change.
- **Agent Evaluation (Frozen Eval Suite):** A small, immutable benchmark (replay snapshots, seeded bugs, component metrics) that coding agents cannot edit, giving autonomous loops an objective hill-climbing signal.

### Opinion

This view feels very similar to **improving a classification model's accuracy in a traditional ML pipeline**—except instead of humans manually driving that metric up via feature engineering or hyperparameter tuning, an autonomous agent can now iterate and improve the codebase automatically against the test/eval suite.

*(This note is `Alpha`—see [[learning-in-public-with-ai]], [[note-maturity]], and [[atomic-notes-and-mocs]].)*
