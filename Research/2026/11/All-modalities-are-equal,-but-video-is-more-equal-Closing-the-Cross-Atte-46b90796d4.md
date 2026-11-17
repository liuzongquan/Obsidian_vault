---
title: "All modalities are equal, but video is more equal: Closing the Cross-Attention Gap in Joint Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.27901"
tags: ["RecCAR", "视频生成", "跨模态对齐"]
---

# All modalities are equal, but video is more equal: Closing the Cross-Attention Gap in Joint Video Generation

发现联合视频生成的互惠对应差距，提出RecCAR正则化提升人体质量与音视频同步。

[阅读原文](https://arxiv.org/abs/2609.27901)

## 内容

arXiv:2609.27901v2 Announce Type: replace
Abstract: Video is a rich representation of a physical event, capturing appearance, geometry, motion, and temporal evolution. Other modalities, such as 3D body motion or audio, encode narrower aspects of the same event. We find that joint multimodal diffusion transformers exhibit a corresponding asymmetry in cross-modal correspondence: companion modalities develop strong correspondences to video, but the reciprocal correspondences through which they constrain video remain substantially weaker. We express both directions as comparable correspondence distributions over video tokens and define their disagreement as the reciprocal correspondence gap. We introduce RecCAR, standing for Reciprocal Cross-modal Attention Regularization, a KL regularizer that uses the well-established video-to-modality correspondence as a fixed reference and aligns the weaker modality-to-video correspondence toward it. Across joint video-motion and video-audio generation, RecCAR improves the Human Anatomy score from 0.69 to 0.75 and reduces audio-video desynchronization from 0.804 to 0.752, while improving overall generation
