---
title: "SurgTransfer: Multi-Step Latent Action Modeling for Action Transfer in Surgical World Model"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05443"
tags: ["SurgTransfer", "手术世界模型", "潜动作"]
---

# SurgTransfer: Multi-Step Latent Action Modeling for Action Transfer in Surgical World Model

提出多步潜动作建模框架，从无标注手术视频学习可迁移潜动作以构建手术世界模型。

[阅读原文](https://arxiv.org/abs/2611.05443)

## 内容

arXiv:2611.05443v1 Announce Type: cross
Abstract: Surgical world models have the potential to provide intra-operative guidance, accelerate risk-free training and facilitate transfer of expert surgical maneuvers. However, the use of world models for transferring surgical expertise has been largely unexplored. Moreover, recent approaches in this domain have mainly relied on ground truth kinematics actions or expert annotations for specific tasks, limiting their applicability beyond the narrow range of tasks with ground-truth annotations. In contrast, existing works in the natural domain have shown promising results in learning latent actions solely from unlabeled videos and transferring the learned actions across contexts. We observe that this paradigm is short-sighted for the surgical domain, failing to capture the hierarchical and goal-directed structure of surgical procedures. Thus, we propose a novel multi-step action learning framework to learn context-invariant latent actions that are easily transferable across various surgical contexts. We perform extensive experiments on the publicly available datasets, SurgToolLoc-2022 and PitVis-2023, verifying our approach with both quantitative metrics and qualitative evaluation by surgical experts. We have published our code and the implementation details at https://github.com/bhattarailab/Surgical-Vision-World-Model.
