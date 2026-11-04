---
title: "SPELUNKA: A Framework for Finding Unanticipated Associations in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.23979"
tags: ["SPELUNKA", "VLM偏见", "检索关联"]
---

# SPELUNKA: A Framework for Finding Unanticipated Associations in Vision-Language Models

提出推理期框架SPELUNKA，自动发现VLM检索中的非预期虚假关联。

[阅读原文](https://arxiv.org/abs/2610.23979)

## 内容

arXiv:2610.23979v2 Announce Type: replace
Abstract: Vision-Language Models (VLMs) are the backbone of many state-of-the-art multimodal systems, but often encode spurious and harmful associations from their training data. While prior work focuses on removing known biases from VLMs, methods for discovering unanticipated associations for retrieval tasks remain underexplored. We introduce SPELUNKA, an automated, inference-time framework for finding unanticipated distributional biases for retrieval tasks in VLMs without pre-specified labeled subgroups, inference-time human supervision, or model fine-tuning. Given a concept of interest, SPELUNKA generates captions for related images, extracts relevant entities from captions, and selects semantically meaningful associations. A frequency-based detection rule then identifies spurious associations by measuring over- or under-representation of these attributes in a VLM's top-ranked outputs relative to their full dataset distribution. We evaluate SPELUNKA across four datasets, and find that it 1) successfully recovers both synthetic and naturally occurring spurious correlations, 2) achieves an average AUROC of 0.93 across four datasets in identifying images strongly associated with a query, and 3) outperforms baselines in finding features that are strongly associated with a given query.
