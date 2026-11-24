---
title: "SG-DOR: Learning Scene Graphs with Direction-Conditioned Occlusion Reasoning for Pepper Plants"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.06512"
tags: ["SG-DOR", "方向遮挡推理", "胡椒采摘"]
---

# SG-DOR: Learning Scene Graphs with Direction-Conditioned Occlusion Reasoning for Pepper Plants

提出方向条件遮挡推理场景图SG-DOR，用于胡椒采摘目标叶片排序，遮挡预测F1达0.73。

[阅读原文](https://arxiv.org/abs/2603.06512)

## 内容

arXiv:2603.06512v2 Announce Type: replace-cross
Abstract: Robotic harvesting in dense crop canopies requires effective interventions that depend not only on geometry, but also on explicit, direction-conditioned relations identifying which organs obstruct a target fruit. We present SG-DOR (Scene Graphs with Direction-Conditioned Occlusion Reasoning), a relational framework that, given instance-segmented organ point clouds, infers a scene graph encoding physical attachments and direction-conditioned occlusion. We introduce an \emph{occlusion ranking} task for retrieving and ranking candidate leaves for a target fruit and approach direction, and propose a direction-aware graph neural architecture with per-fruit leaf-set attention and union-level aggregation. Experiments on a multi-plant synthetic pepper dataset show improved occlusion prediction (F1=0.73, NDCG@3=0.85) and attachment inference (edge F1=0.83) over strong ablations, yielding a structured relational signal for downstream intervention planning.
