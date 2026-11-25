---
title: "From Synthetic Priors to Model Behavior: Structural Coverage in Tabular Foundation Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.06912"
tags: ["表格基础模型", "合成先验", "结构覆盖"]
---

# From Synthetic Priors to Model Behavior: Structural Coverage in Tabular Foundation Models

重建四个表格基础模型的合成数据生成器，用结构覆盖度分析其与下游基准任务的匹配关系。

[阅读原文](https://arxiv.org/abs/2609.06912)

## 内容

arXiv:2609.06912v2 Announce Type: replace-cross
Abstract: Tabular foundation models (TFMs) are commonly pretrained on large collections of procedurally generated synthetic tasks, yet it remains unclear how well these synthetic pretraining priors support the downstream tasks on which the models are evaluated. We study this from a distribution-level attribution perspective. We recover or reconstruct the synthetic data generators of four TFMs and compare their generated tasks with datasets from two widely used tabular benchmarks. Each dataset is represented by a common set of structural descriptors capturing schema, feature distributions, dependence structure, response properties, and feature--response relationships. We then measure how broadly and repeatedly each synthetic prior reaches benchmark tasks using structural coverage and normalized density, and examine whether stronger local support is associated with better predictive performance. We find substantial differences across synthetic pretraining priors: some generators provide broader and denser support for benchmark tasks than others. Moreover, stronger synthetic-to-benchmark support is generally associated with better relative model performance, although this association is largely driven by the model with the broadest support and mostly disappears once each model's average support is removed. These results suggest that structural coverage provides a useful diagnostic for characterizing synthetic pretraining priors, whereas its relationship to downstream model behavior mainly reflects differences between models and remains confounded with architecture and training.
