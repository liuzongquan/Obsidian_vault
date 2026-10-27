---
title: "Deep Reasoning in General Purpose Agents via Structured Meta-Cognition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.11388"
tags: ["DOLORES", "结构化元推理", "深度推理"]
---

# Deep Reasoning in General Purpose Agents via Structured Meta-Cognition

提出Deep Reasoning推理时方法构建任务特定脚手架，DOLORES在四类难基准上平均超最强基线24.8%。

[阅读原文](https://arxiv.org/abs/2605.11388)

## 内容

arXiv:2605.11388v3 Announce Type: replace-cross
Abstract: Humans intuitively solve complex problems by flexibly shifting among reasoning modes: they plan, execute, revise intermediate goals, resolve ambiguity through associative judgment, and apply formal procedures to well-specified subproblems. Current LLM agents lack this flexibility, as their scaffolds hard-code such reasoning decisions in advance. These scaffolds are effective when their prescribed structure matches the task, but brittle when solving the task requires adapting the structure of reasoning itself. We introduce Deep Reasoning -- an inference-time approach for constructing task-specific scaffolds through structured meta-reasoning. Deep Reasoning uses a formal language that represents meta-reasoning as executable decompositions over associative inference, formal computation, and recursive subproblem solving, enabling decomposition principles to be encoded as in-context examples that guide test-time scaffold construction. We instantiate this approach in a general-purpose agent (DOLORES) that distributes complex tasks across more controlled reasoning threads. We evaluate it against state-of-the-art scaffolding methods across four hard benchmarks: multi-hop reasoning, long-chain question answering, long-context aggregation, and deep research-style information seeking. DOLORES outperforms all evaluated scaffolds across three model sizes and two model families, improving over the strongest evaluated scaffold baseline by 24.8% on average. DOLORES distributes cognition across structured, lower-load reasoning threads, thereby reducing premature termination and hallucinations. This advantage can even bridge the scaling gap, with an 8B version surpassing all evaluated 32B baselines from the same family in more than half the settings. These results point toward future agentic systems that treat scaffolding as adaptive reasoning, constructing the structure each task requires just-in-time.
