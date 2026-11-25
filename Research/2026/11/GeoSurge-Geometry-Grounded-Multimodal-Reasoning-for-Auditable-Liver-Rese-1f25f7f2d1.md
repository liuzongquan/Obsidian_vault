---
title: "GeoSurge: Geometry-Grounded Multimodal Reasoning for Auditable Liver Resection Planning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32657"
tags: ["GeoSurge", "肝切除规划", "约束满足率"]
---

# GeoSurge: Geometry-Grounded Multimodal Reasoning for Auditable Liver Resection Planning

提出解剖学接地的多模态框架GeoSurge，用曲面-动作语法生成可执行可编辑切除面，CRLM约束满足率由73%升至100%。

[阅读原文](https://arxiv.org/abs/2611.32657)

## 内容

arXiv:2611.32657v1 Announce Type: new
Abstract: Surgical resection planning centers on generating executable resection surfaces from anatomical evidence and operative constraints. Medical multimodal foundation models enable anatomical understanding, and segmentation models predict resection regions, but neither translates these capabilities into explicitly constrained, executable resection surfaces. We present GeoSurge, an anatomy-grounded framework that combines mask-derived metrics with structure-aware point-cloud tokens to generate executable, editable resection surfaces. To make resection geometry learnable and editable, GeoSurge maps actions to parametric geometry through a surface-action grammar. Using this grammar, anatomy-oriented and tumor-centered templates generate candidates, which are filtered by hard constraints and semantic deduplication. Training supervision is then derived from candidate-expert geometric agreement and independently recomputed feasibility metrics. At inference, the reasoner uses patient evidence and surgical requirements to select or revise an action, which an independent geometry engine subsequently materializes and verifies. GeoSurge achieves the best overall scores on DeepTumour Liver and CRLM-QA, improving the constraint satisfaction rate from 73% to 100% on CRLM and from 56% to 99% on GeoSurge-Bench.
