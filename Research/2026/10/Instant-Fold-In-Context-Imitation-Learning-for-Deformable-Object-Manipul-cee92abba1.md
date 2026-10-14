---
title: "Instant-Fold: In-Context Imitation Learning for Deformable Object Manipulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.04269"
tags: ["Instant-Fold", "模仿学习", "可变形物体"]
---

# Instant-Fold: In-Context Imitation Learning for Deformable Object Manipulation

提出Instant-Fold，单次人类演示即可上下文模仿学习可变形物体操作，仿真训练零样本迁移真机。

[阅读原文](https://arxiv.org/abs/2606.04269)

## 内容

arXiv:2606.04269v2 Announce Type: replace-cross
Abstract: Deformable object manipulation (DOM) is challenging due to high-dimensional, partially observable states that evolve through long-horizon, topology-changing interactions with multiple valid manipulation modes. We introduce Instant-Fold, an in-context imitation learning framework for DOM. Given a single human demonstration, our policy infers and executes diverse manipulation modes directly from the demonstration, including variations in spatial execution and ordering, without requiring gradient updates. Our approach first learns deformation-aware visual representations via temporal contrastive pretraining, after which a flow-matching transformer policy conditioned on the demonstration predicts actions to execute the intended manipulation mode. Trained entirely in simulation, Instant-Fold generalizes across diverse folding modes and transfers zero-shot to real-world settings without additional data collection or finetuning. Videos are available at https://instant-fold.github.io.
