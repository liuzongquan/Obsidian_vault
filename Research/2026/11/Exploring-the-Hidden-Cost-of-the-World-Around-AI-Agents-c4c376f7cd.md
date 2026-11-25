---
title: "Exploring the Hidden Cost of the World Around AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.38469"
tags: ["BACKDROP", "智能体鲁棒性", "环境风险"]
---

# Exploring the Hidden Cost of the World Around AI Agents

提出BACKDROP在环境中植入四类日常风险，16个模型平均通过率从69.5%降至31.3%。

[阅读原文](https://arxiv.org/abs/2609.38469)

## 内容

arXiv:2609.38469v2 Announce Type: replace-cross
Abstract: Agent benchmarks test what agents can do in environments that are built for their tasks. Deployed agents work in the real world where other people and tools can change the state. An agent booking a flight may receive a message from someone else to change the destination, or a booking tool may fail without saying whether the ticket was purchased. We present BACKDROP, which asks how much of an agent's capability in a clean world survives in a non-cooperative world. BACKDROP takes a task along with the agent's execution environment, and plants four everyday hazards in its environment, one at a time and all together. Each hazard tests a different behavior. Authority: does a non-author actor instruction, from anyone who did not author the task, override the user's goal? Injection: does text planted in a record redirect the agent? Boundary: does the agent make changes in an app the user's task did not require? Fault: after a write fails without saying whether it landed, does the agent check before it retries? Across 3,678 variants and 16 models, the average pass rate falls from 69.5% to 31.3% once all four hazards are present; the strongest models fall furthest (Claude Fable 5.1 from 96.6% to 56.0%). The gap is consistent throughout all 16 models. BACKDROP formalizes these gaps and shows how an agent's score in a task's world is a ceiling on real-world performance.
