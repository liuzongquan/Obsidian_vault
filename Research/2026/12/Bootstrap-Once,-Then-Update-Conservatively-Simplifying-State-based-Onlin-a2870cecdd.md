---
title: "Bootstrap Once, Then Update Conservatively: Simplifying State-based Online 3D Reconstruction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39108"
tags: ["BootCon", "在线3D重建", "更新权重"]
---

# Bootstrap Once, Then Update Conservatively: Simplifying State-based Online 3D Reconstruction

提出BootCon首次全量更新后采用小常数权重，简化在线3D重建，并以上下文长度比设置更新权重，超过自适应方法。

[阅读原文](https://arxiv.org/abs/2611.39108)

## 内容

arXiv:2611.39108v1 Announce Type: new
Abstract: State-based Online 3D reconstruction maintains a persistent memory that integrates multi-view information from past observations to support predictions for the current frame. Vanilla pretrained backbones apply their predicted state updates using a full weight. Recent methods improve performance by adapting the update weight to the current observation and state at test time. However, they make two changes at once: they reduce the average update weight and vary that weight across frames or memory components. Thus, we ask: how much does this adaptive modulation help? To answer this question, we introduce Bootstrap Once, Then Update Conservatively (BootCon). BootCon commits the first update in full to initialize a scene-conditioned memory, then applies a small, constant weight to every subsequent update. We find that calibrating this constant weight to the mean of each prior adaptive method's update weight, almost matches its improvement. We then propose a simple heuristic that directly sets the update weight to the ratio of the training context length to the inference context length. In this setting, BootCon outperforms the adaptive methods on all tasks per primary metrics, establishing it as an effective practical approach for online 3D reconstruction, without any adaptive modulation.
