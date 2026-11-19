---
title: "Continual Tool-Space Extension Learning for Multimodal Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23810"
tags: ["COTEX", "多模态智能体", "工具扩展"]
---

# Continual Tool-Space Extension Learning for Multimodal Agents

论文提出COTEX，以适配器级代价持续扩展多模态智能体工具空间，十项基准提升且旧工具最多降0.3点。

[阅读原文](https://arxiv.org/abs/2611.23810)

## 内容

arXiv:2611.23810v1 Announce Type: new
Abstract: Multimodal agents largely rely on generic tools such as cropping, search, and code execution, leaving specialist vision models outside their tool space. However, bringing such a model into an already trained agent is not straightforward. The challenge is to learn each new tool efficiently while retaining the ability to use existing ones. This work proposes COTEX, continual tool-space extension learning, that adds new tools at efficient adapter-level cost. COTEX locates two sets of parameter directions; one triggers a tool call and thereby opens a multi-turn reasoning trajectory, while the other determines which tool is chosen. The adapter of a new tool is restricted to the calling directions that leave earlier tool choices unaffected by orthogonal constraint. We further introduce a protocol that converts specialist models' existing task-specific annotations into verified tool-use trajectories. Experiments on two representative agents and three specialist tools show gains on ten vision-language benchmarks, with at most a 0.3-point drop on existing tools.
