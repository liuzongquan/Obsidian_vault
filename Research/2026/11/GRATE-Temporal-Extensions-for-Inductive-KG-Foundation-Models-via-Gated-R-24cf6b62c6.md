---
title: "GRATE: Temporal Extensions for Inductive KG Foundation Models via Gated Rotary Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.10197"
tags: ["GRATE", "时序知识图谱", "旋转注意力"]
---

# GRATE: Temporal Extensions for Inductive KG Foundation Models via Gated Rotary Attention

提出无新增参数的GRATE时间编码消息函数，按相对时间差旋转边消息并加查询门控，使知识图谱基础模型支持跨数据集时序迁移。

[阅读原文](https://arxiv.org/abs/2607.10197)

## 内容

arXiv:2607.10197v2 Announce Type: replace
Abstract: Knowledge graph foundation models such as Ultra and Trix achieve strong inductive transfer by learning relation-graph representations that generalise to unseen entities and relations. Extending this transferability to temporal knowledge graphs (TKGs) remains challenging: existing temporal models tie their parameters to dataset-specific entities, relations, or timestamps and are not designed to transfer to TKGs with disjoint vocabularies. We propose GRATE (Gated Rotary Attention for Temporal Encoding), an entity-side message function that adds no learnable parameters and encodes time through relative time differences by rotating each edge message according to its time gap to the query and applying a query-conditioned gate to select temporally relevant signals. GRATE integrates into NBFNet-style KG foundation models while preserving structural transferability. Existing TKG benchmarks evaluate within shared train/test vocabularies and cannot directly test cross-dataset temporal transfer; we therefore construct GDELTIndT and WIKIIndT, inductive transfer benchmark suites with disjoint entities, relations, and timestamps spanning both interpolation and extrapolation. Across these benchmarks and held-out forecasting datasets, a single jointly pretrained GRATE checkpoint improves over the static base model in most settings.
