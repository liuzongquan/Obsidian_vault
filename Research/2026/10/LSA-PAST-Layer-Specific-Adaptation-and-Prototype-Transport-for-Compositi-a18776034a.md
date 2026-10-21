---
title: "LSA-PAST: Layer-Specific Adaptation and Prototype Transport for Compositional Incremental Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 69
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27203"
tags: ["组合增量学习", "LoRA适配", "原型迁移"]
---

# LSA-PAST: Layer-Specific Adaptation and Prototype Transport for Compositional Incremental Learning

LSA-PAST用分层LoRA与原型锚定适配器空间迁移，改善组合增量学习的精度-遗忘权衡。

[阅读原文](https://arxiv.org/abs/2610.27203)

## 内容

arXiv:2610.27203v1 Announce Type: new
Abstract: Class-Incremental Learning (CIL) enables models to recognize new classes over time while retaining prior knowledge, but many real-world problems are compositional, where visual concepts arise from combinations of primitives such as states (i.e., red, shiny) and objects (i.e., shoe, car). Standard CIL methods treat each composition as an independent class, ignoring shared primitives and providing no mechanism to stabilize their representations as new compositions arrive. This causes parameter updates to entangle primitives and induce drift that degrades performance on earlier compositions. Compositional Incremental Learning (composition-IL) formalizes this setting by introducing new state-object compositions across tasks. In this paper, we propose Layer-Specific Adaptation with Prototype-Anchored Adapter-Space Transport (LSA-PAST), a parameter-efficient method tailored to composition-IL. LSA integrates Low-Rank Adaptation (LoRA) into a frozen ViT with depth-specialized adapters for states, objects, and compositions. PAST then maps past, anchored prototypes into the current adapter space through a rehearsal-free affine transform fit on current-task data, enabling old prototypes to remain compatible with new adapters. Extensive experiments demonstrate that LSA-PAST achieves state-of-the-art (SOA) accuracy-forgetting trade-off performance for composition-IL.
