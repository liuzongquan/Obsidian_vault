---
title: "ToolSearcher: Optimizing Tool Selection at Scale via Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.30906"
tags: ["ToolSearcher", "工具选择", "强化学习"]
---

# ToolSearcher: Optimizing Tool Selection at Scale via Reinforcement Learning

提出ToolSearcher强化学习框架，通过类别约束工具区分、事件级搜索建模和轨迹对齐信用分配，提升大规模工具选择。

[阅读原文](https://arxiv.org/abs/2609.30906)

## 内容

arXiv:2609.30906v3 Announce Type: replace
Abstract: Large language models (LLMs) excel at natural language processing but struggle to interact with external environments. Tool learning provides a promising way to extend LLMs into actionable agents, where tool selection is a critical prerequisite for successful tool use. Existing work often assumes a small or predefined set of tools, leaving large-scale tool selection underexplored. Real-world repositories contain a vast and diverse array of tools, making it difficult for LLMs to effectively search, distinguish, and compose tools under context-length constraints. We identify large-scale tool selection as a new challenge for agentic reinforcement learning, highlighting that existing RL methods for knowledge-based question answering are inadequate for selecting tools while considering compatibility. To address this challenge, we propose ToolSearcher, a novel RL framework for effective multi-turn search and fine-grained optimization in large-scale tool selection. Specifically, we introduce category-constrained tool discrimination to improve the model's ability to distinguish functionally similar tools, event-level search modeling to explicitly optimize the discovery of target tools during multi-turn search, and trajectory-aligned credit allocation to provide fine-grained reward signals for different stages of the search-selection process. Extensive experiments on large-scale tool selection benchmarks demonstrate that ToolSearcher consistently outperforms a set of strong baselines in challenging settings involving iterative search and complex tool composition.
