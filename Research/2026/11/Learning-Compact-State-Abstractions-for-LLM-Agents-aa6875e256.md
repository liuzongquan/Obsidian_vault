---
title: "Learning Compact State Abstractions for LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31800"
tags: ["LLM Agent", "状态抽象", "ALFWorld"]
---

# Learning Compact State Abstractions for LLM Agents

用LLM引导遗传搜索学习紧凑状态抽象程序，ALFWorld与ScienceWorld策略输入分别减少71%和57%。

[阅读原文](https://arxiv.org/abs/2611.31800)

## 内容

arXiv:2611.31800v1 Announce Type: cross
Abstract: LLM agents commonly use the full interaction history as a proxy for state, retaining all past observations and actions regardless of whether they remain relevant. We instead ask what information an agent actually needs to carry forward. We define agent state as a compact abstraction of interaction history that preserves the competence of a fixed reference agent, with the minimal such abstraction as the ideal. Because matching the reference agent's behavior is unnecessarily restrictive and difficult for black-box policies, we define sufficiency through task performance rather than behavior matching. We represent state abstractions as deterministic recursive programs and search over them using an LLM-guided genetic algorithm. Across ALFWorld and ScienceWorld, the learned abstractions preserve near-reference task success while reducing mean policy input by up to 71% and 57%, respectively. The resulting programs are directly inspectable, providing an explicit account of what information is retained, updated, and discarded during interaction.
