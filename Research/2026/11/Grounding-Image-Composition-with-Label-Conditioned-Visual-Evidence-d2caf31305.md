---
title: "Grounding Image Composition with Label-Conditioned Visual Evidence"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41080"
tags: ["KU-PCPE", "构图理解", "区域证据"]
---

# Grounding Image Composition with Label-Conditioned Visual Evidence

构建标签条件化的摄影构图区域证据基准，发现最强可用模型Dice仅0.664，远低于专家的0.867。

[阅读原文](https://arxiv.org/abs/2610.41080)

## 内容

arXiv:2610.41080v1 Announce Type: new
Abstract: Image composition labels such as center, diagonal, or rule of thirds describe visual structure rather than object categories. KU-PCP provides image-level labels and class-specific geometric elements, but does not show which visible regions people associate with each of its nine classes. We introduce KU-PCP Elements (KU-PCPE), a label-conditioned region-evidence benchmark for photographic composition. Given an image and a label already judged applicable, the task is to segment the visible regions that explain why the label applies. KU-PCPE contains 4,093 single-annotator training masks and a 1,327-task expert test split with three masks per image-label task. The annotations also include exploratory segment-versus-line ratings that describe whether region or semantic-guideline evidence better explains the label. A held-out expert reaches .867 Dice against the other experts, while the strongest deployable model reaches .664, a proposal oracle .672, and the best vision-language model (VLM) proposal selector .395. KU-PCPE exposes the gap between recognizing a composition label and grounding the human-aligned visual evidence that makes it plausible in a particular image.
