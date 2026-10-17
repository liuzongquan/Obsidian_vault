---
title: "Language-Based Agent Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.12863"
tags: ["LBAC", "Agent控制", "类型检查"]
---

# Language-Based Agent Control

提出语言式Agent控制编程模型，要求Agent生成类型良好的程序，不安全程序在执行前被类型检查器拒绝。

[阅读原文](https://arxiv.org/abs/2605.12863)

## 内容

arXiv:2605.12863v2 Announce Type: replace-cross
Abstract: This paper introduces language-based agent control (LBAC), a new programming model for agentic applications that brings techniques from programming languages and language-based security to the problem of agent control. In conventional programming, combinations of static typing and runtime enforcement have long been used to guarantee that well-typed programs satisfy user-specified policies, including policies for access control, information flow, data provenance, and more. The key idea behind LBAC is to extend these guarantees to agentic applications by requiring agents to generate programs that are themselves well typed in the context of the surrounding scaffolding code. Unsafe programs are rejected by the type-checker before execution, allowing policies to apply uniformly across the entire application, including both agent-generated behavior and developer-written scaffolding. At the same time, LBAC preserves substantial expressiveness: agents may perform arbitrary side-effect-free computation and recursively invoke subagents, which retain full tool access subject to the same -- or potentially more restrictive -- policies. We demonstrate LBAC with three case studies: I/O sandboxing via filesystem capabilities, data provenance, and information-flow control.
