---
title: "Data Strategies for Large Language Models: A Unified Perspective on the Training Lifecycle"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21681"
tags: ["数据策略", "训练生命周期", "综述"]
---

# Data Strategies for Large Language Models: A Unified Perspective on the Training Lifecycle

综述将LLM数据策略表述为训练预算分配策略，按决策粒度、模型依赖与时间自适应性组织方法。

[阅读原文](https://arxiv.org/abs/2610.21681)

## 内容

arXiv:2610.21681v1 Announce Type: new
Abstract: Data strategy plays a central role in training large language models (LLMs). It governs the selection, weighting, and scheduling of training data, thereby determining the capabilities a model can acquire from a fixed data budget. We treat high-quality data as having high training-dependent utility, which depends on the target objective, the model, and its training state rather than on the text alone. Research in this area now spans pretraining and post-training, but related ideas use inconsistent terminology and evaluation protocols. This work reviews data strategies across the training lifecycle and formulates them as policies that allocate a training budget over candidate examples. We organise methods by their decision granularity, model dependence, and temporal adaptivity, then compare their computational requirements and empirical support. Fine-grained or state-dependent policies offer more control but incur additional scoring, search, or rollout costs. Evidence for transfer across model scales and comparable end-to-end cost remains limited. A continuously updated list of papers, along with their public implementations, is available at https://github.com/xuyj233/data\_strategy\_survey.
