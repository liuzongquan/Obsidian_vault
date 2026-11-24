---
title: "LaMo: Self-Supervised Latent Motion Priors for Physical Realism in Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.23878"
tags: ["LaMo", "潜在运动先验", "视频生成物理性"]
---

# LaMo: Self-Supervised Latent Motion Priors for Physical Realism in Video Generation

从无标注视频自监督提取潜在运动先验，以运动漂移损失与运动先验引导提升视频生成物理一致性。

[阅读原文](https://arxiv.org/abs/2605.23878)

## 内容

arXiv:2605.23878v2 Announce Type: replace
Abstract: Modern video generators produce visually compelling clips but still struggle with physical and motion consistency, limiting their use as reliable world simulators. Existing remedies often rely on external simulators, teacher models, or curated physics-focused data. We explore a complementary self-supervised direction: extracting motion cues from the unlabeled videos already used to train video diffusion models. We propose LaMo, which formulates a latent motion prior over frame-to-frame latent changes conditioned on the current latent and prompt. This prior is exposed through two lightweight readouts: a macro motion drift used during training as a Motion Drift Loss, and a learned micro motion field used during sampling as Motion Prior Guidance. Both components are plug-and-play with existing video diffusion backbones, requiring no architectural or I/O changes. On VideoPhy, VideoPhy2, and PisaBench, LaMo improves CogVideoX backbones and outperforms recent physics-aware baselines that use external supervision. On VBench, it preserves overall generation quality while improving motion-related dimensions. These results suggest that unlabeled video contains useful motion supervision for improving physical fidelity in modern video diffusion models.
