---
title: "OpenRFM: Democratizing Frontier Predictive Intelligence on Relational Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.04320"
tags: ["OpenRFM", "关系数据库", "合成预训练"]
---

# OpenRFM: Democratizing Frontier Predictive Intelligence on Relational Data

提出OpenRFM开放配方，仅用合成关系数据库预训练，在32项基准任务上平均排名3.00优于RelAgent。

[阅读原文](https://arxiv.org/abs/2606.04320)

## 内容

arXiv:2606.04320v2 Announce Type: replace-cross
Abstract: Relational databases hold most enterprise data, and predicting on them has long required hand-written feature joins and a model trained for each task. Relational foundation models (RFMs) remove this per-task engineering by predicting on an unseen database from a few labelled examples in one forward pass. However, the strongest RFMs are closed, and open RFMs pre-trained on synthetic data lag far behind. Prior work attributes this gap to the lack of real pre-training data. We find that much of this gap comes from an incomplete synthetic prior and from a sparse context. Existing synthetic priors lack history-dependent labels, so models pre-trained on them do not learn the temporal and relational dynamics behind real tasks. A bounded context also often misses the evidence that a task needs. We present OpenRFM, an open recipe for building an RFM from synthetic databases alone, whose data generator, model and training code are all open. OpenRFM has three components. (1) A relational adapter, pre-trained on synthetic event streams with history-dependent labels, encodes the sampled context of each entity into a feature row and performs in-context learning along the relation axis, over the history of the entity and its related entities. (2) A frozen tabular foundation model predicts from labelled support rows and performs in-context learning along the batch axis. (3) An optional harness, which an LLM agent builds for each task, rewrites the schema so that the evidence a task needs enters the bounded context. On 32 benchmark tasks, OpenRFM achieves the best mean rank, 3.00 against 3.63 for RelAgent and 5.34 for KumoRFM-2. The code is available at https://github.com/Quant-Spirit/openrfm.
