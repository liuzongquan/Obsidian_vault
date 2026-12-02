---
title: "MARS: Segment Anything via Correspondence Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02457"
tags: ["MARS", "提示分割", "对应匹配"]
---

# MARS: Segment Anything via Correspondence Matching

将可提示分割重构为对应匹配任务，正点提示同时携带位置与该处图像特征，在MARSET上训练，多数设置超越SAM与HQ-SAM。

[阅读原文](https://arxiv.org/abs/2612.02457)

## 内容

arXiv:2612.02457v1 Announce Type: new
Abstract: Promptable segmentation tells a model where the target is but not what it looks like, so even correct point prompts can leak into the background or leave holes. We recast the task as correspondence matching and introduce MARS: each positive point becomes a visual prompt pairing its position with the image feature sampled there, and a ViT matches these prompts against the whole image before a DPT head decodes the mask. Trained on MARSET, a new dataset of high-resolution renders with pixel-accurate masks, MARS outperforms SAM and HQ-SAM in most settings, keeps improving as prompts are added, and transfers to specialized domains and one-shot segmentation.
