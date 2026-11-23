---
title: "CodeTeam: An LLM-Powered Multi-Agent Framework for Repository-Level Code Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.22082"
tags: ["CodeTeam", "多智能体", "仓库级代码生成"]
---

# CodeTeam: An LLM-Powered Multi-Agent Framework for Repository-Level Code Generation

提出CodeTeam多智能体框架分阶段完成自然语言到仓库生成，在SketchEval上结构分比CodeS高3.84分。

[阅读原文](https://arxiv.org/abs/2606.22082)

## 内容

arXiv:2606.22082v2 Announce Type: replace-cross
Abstract: Natural language to repository generation (NL2Repo) requires a system to construct an entire software repository from a natural-language requirements document. Compared with function-level code generation, this task demands longer planning horizons, stable interfaces across files, and iterative debugging of cross-file inconsistencies. To address these challenges, we propose CodeTeam, an LLM-based multi-agent framework that separates planning, decision making, and implementation into distinct, coordinated stages. In the planning stage, multiple Architect agents draft competing software design sketches (SDSs), optionally grounded by retrieved design references. A cto (Chief Technical Officer) agent then evaluates, selects, and normalizes the most promising SDS into a machine-checkable contract that specifies file ownership, public interfaces, and dependency constraints. In the implementation stage, Developer agents generate code under a dependency-aware scheduler with bounded context and lightweight Git-based coordination, while a qa agent runs tests and drives iterative repairs. On the synthesis-based SketchEval benchmark, we compare CodeTeam's prompt-engineering (PE) variant with CodeS and five representative baselines across 19 repositories under a retrieval-free protocol, where CodeTeam improves the mean structural score by 3.84 absolute points over CodeS (53.88 versus 50.04). CodeTeam and the experimental results are available at https://github.com/WhitenWhiten/CodeTeam
