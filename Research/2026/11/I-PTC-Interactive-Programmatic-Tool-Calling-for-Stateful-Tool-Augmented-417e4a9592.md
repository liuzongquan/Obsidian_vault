---
title: "I-PTC: Interactive Programmatic Tool Calling for Stateful Tool-Augmented Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.01446"
tags: ["I-PTC", "有状态工具调用", "PTC-Bench"]
---

# I-PTC: Interactive Programmatic Tool Calling for Stateful Tool-Augmented Agents

提出I-PTC有状态程序化工具调用框架及PTC-Bench，支持复用状态和修正API，在多步任务上提升表现并降低token消耗。

[阅读原文](https://arxiv.org/abs/2611.01446)

## 内容

arXiv:2611.01446v1 Announce Type: new
Abstract: Large language models are increasingly capable of writing and executing code, suggesting a natural paradigm for tool-augmented agents: expressing tool use as programs rather than isolated calls. Programmatic tool calling (PTC) captures this idea through loops, batching, abstraction, and structured computation, but existing PTC approaches are largely stateless, limiting their ability to reuse intermediate results and adapt over time. This is problematic for real-world tasks, where tool environments and problem-solving processes are inherently stateful. We therefore present I-PTC, an interactive framework that executes stateful PTC: models issue code snippets that call tools, maintain reusable state, and evolve the tool interface through API corrections. To evaluate the effectiveness of I-PTC and the general PTC setting, we introduce PTC-Bench, a benchmark of long-tail, production-style user requests whose difficulty comes from large initial environments, many dependent API interactions, extended planning, and recovery across follow-ups and transient failures. Experiments on PTC-Bench show that I-PTC improves performance on complex multi-step tasks with large tool sets while substantially reducing token consumption over conventional tool-calling baselines and the original PTC baseline, highlighting stateful programmatic tool calling as a promising direction for scalable tool-augmented agents.
