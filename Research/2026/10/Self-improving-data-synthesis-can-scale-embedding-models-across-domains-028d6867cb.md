---
title: "Self-improving data synthesis can scale embedding models across domains and tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14730"
tags: ["SYNTRA", "检索数据合成", "嵌入模型"]
---

# Self-improving data synthesis can scale embedding models across domains and tasks

提出检索数据自改进合成方法SYNTRA，仅需无标注语料与少量查询-文档对，通过迭代优化合成指令，在24个检索数据集、15个领域上提升强嵌入模型，MS MARCO随数据扩至32倍持续提升。

[阅读原文](https://arxiv.org/abs/2610.14730)

## 内容

arXiv:2610.14730v1 Announce Type: cross
Abstract: Adapting embedding models to new tasks requires training data that reflect task-specific information needs and relevance criteria. However, manual data design is costly and difficult to scale. Here we introduce SYNTRA, a novel retrieval data synthesis method whose self-improvement loop iteratively refines reusable synthesis instructions using feedback on trial outputs. This process requires only an unlabelled corpus and a few relevant query-document pairs. Experiments across 24 retrieval datasets spanning 15 domains demonstrate the effectiveness of the synthesized data. These data also improve widely used, strong embedding models on tasks with and without existing labelled training sets. Self-improvement enhances retrieval on all six evaluated tasks, outperforming human calibration on four. Moreover, retrieval performance continues to improve on MS MARCO as we scale the training dataset to 32 times its initial size. Overall, with minimal human intervention, SYNTRA enables scalable adaptation of embedding models across domains and tasks.
