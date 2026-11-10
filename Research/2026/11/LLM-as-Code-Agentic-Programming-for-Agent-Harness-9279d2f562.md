---
title: "LLM-as-Code: Agentic Programming for Agent Harness"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.15874"
tags: ["LLM-as-Code", "控制流", "Agentic编程"]
---

# LLM-as-Code: Agentic Programming for Agent Harness

提出Agentic Programming范式，由程序掌控控制流、LLM仅在需推理处作为组件调用，以计算机使用智能体案例验证长序列稳定性提升。

[阅读原文](https://arxiv.org/abs/2606.15874)

## 内容

arXiv:2606.15874v3 Announce Type: replace
Abstract: Every major LLM agent framework gives the LLM the role of orchestrator; the model decides what to do next, when to call tools, and when to stop. We argue that token explosion, control-flow hallucination, and unreliable completion are not implementation bugs but architectural consequences of assigning the deterministic work of looping, branching, and sequencing to a probabilistic system. A better prompt or a stronger model cannot guarantee the reliability of the LLM agent. We therefore propose Agentic Programming, in which the program governs all control flow, and the LLM is itself part of it, an adaptive component we call LLM-as-Code and invoke only where a task calls for reasoning or generation. Within each call the model keeps full flexibility, but it cannot alter the program's execution path. With control in the program, the LLM's context is built from the execution history's call tree and forms a directed acyclic graph (DAG). Each call's context length is then determined by its call depth rather than by accumulation over steps. A case study of computer-use agents shows that the design is practical, not just a theoretical stance, substantially improving the stability of long visual operation sequences.Code is available at https://github.com/FuzzyKuji/OpenProgram.
