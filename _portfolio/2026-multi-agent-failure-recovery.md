---
title: "Failure Propagation and Recovery in Multi-Agent LLM Systems"
excerpt: "Measures how far a fault from one agent spreads through a researcher → planner → executor workflow, and how well standard recovery methods repair it. Every message, artifact and tool action is traced back to its cause. [Code](https://github.com/Chan-Li/multi-agent-failure-recovery)"
collection: portfolio
date: 2026-11-01
---

CSE 291 course project, UC San Diego, Fall 2026.

When one agent in a multi-agent workflow produces a wrong result, the agents after it usually trust it. This project injects faults into a researcher → planner → executor workflow acting on a shared, changing world, measures how far each fault propagates, and compares recovery methods. A full dependency graph of messages, artifacts and tool actions lets each downstream effect be traced back to its source.

[GitHub repository](https://github.com/Chan-Li/multi-agent-failure-recovery)
