---
title: "EgoWAM: World Action Models Beyond Pixels with In-the-Wild Egocentric Human Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.08436"
tags: ["EgoWAM", "世界动作模型", "人机迁移"]
---

# EgoWAM: World Action Models Beyond Pixels with In-the-Wild Egocentric Human Data

提出EgoWAM人机协同训练框架，对比像素、DINO与3D流世界预测目标，DINO与3D流迁移增益最大。

[阅读原文](https://arxiv.org/abs/2607.08436)

## 内容

arXiv:2607.08436v2 Announce Type: replace-cross
Abstract: Egocentric human data offers scalable supervision for robot manipulation. However, behavior cloning entangles transferable content like objects, scenes, and task semantics, with non-transferable factors like human morphology, head motion, and behavioral style. We study whether World Action Models (WAMs) provide a better training signal by requiring policies to predict not only actions, but also how the scene evolves. The central question is what world representation best enables human-to-robot transfer. We hypothesize that an effective world target should abstract appearance, capture agent-invariant physical effects, and separate camera motion from environment change. We introduce EgoWAM, a controlled human-robot co-training framework that fixes the policy backbone, action head, and data mixture while varying only the world prediction target, comparing Pixel, DINO, and 3D motion flow. Across three real-world bimanual tasks, WAM co-training scales more effectively with in-the-wild egocentric human data than behavior cloning. Pixel-based prediction transfers weakly, while DINO and 3D flow yield substantial gains: DINO improves out-of-distribution object and scene generalization by up to 4x, and 3D flow improves in-domain performance by 20-30%. More details: https://gatech-rl2.github.io/egowam.github.io
