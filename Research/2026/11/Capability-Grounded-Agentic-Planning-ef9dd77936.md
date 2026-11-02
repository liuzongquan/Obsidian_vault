---
title: "Capability-Grounded Agentic Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41040"
tags: ["CGAP", "PDDL规划", "工具调用"]
---

# Capability-Grounded Agentic Planning

提出CGAP把工具目录编译为PDDL模型并由经典规划器求解，四个基准上最多超标准工具调用智能体28.9分。

[阅读原文](https://arxiv.org/abs/2610.41040)

## 内容

arXiv:2610.41040v1 Announce Type: new
Abstract: LLM agents serve natural-language requests through tools, data sources, and other agents, and even simple requests often need several interdependent calls. Typically, the LLM picks these calls by trial and error, with no guarantee of an executable plan. We present Capability-Grounded Agentic Planning (CGAP), which instead reasons about what a request requires and what tools provide. CGAP compiles the tool catalog deterministically into a PDDL model, uses an LLM to turn the request into goals, and solves the model with a classical planner. Since tool outputs are unknown in advance, the model is abstract, tracking which inputs are available, not their values. During execution, an LLM adds entity-specific calls that abstract plans omit, and deterministic checks reject any that break the plan. Every argument is drawn from a cited source, such as a conversation span or an earlier tool response, and each requested result counts as delivered only after an LLM verifier checks it against the request. With three LLMs on ToolSandbox, ComplexFuncBench, BFCL multi-turn, and $\tau^2$-bench retail, CGAP outperforms a standard tool-calling agent by up to 28.9 points.
