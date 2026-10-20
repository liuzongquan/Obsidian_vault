---
title: "HORIA: 4D Human and Object Reconstruction from a Monocular Video with Interaction-Aware Re-Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25960"
tags: ["HORIA", "4D重建", "人-物交互"]
---

# HORIA: 4D Human and Object Reconstruction from a Monocular Video with Interaction-Aware Re-Rendering

论文提出HORIA，通过交互阶段文本描述与交互感知重渲染补足单目视角，实现时序一致的人-物4D重建。

[阅读原文](https://arxiv.org/abs/2610.25960)

## 内容

arXiv:2610.25960v1 Announce Type: new
Abstract: Joint 4D reconstruction of a human and object from a monocular video is essential for understanding how people interact with their environment. While recent methods have made noticeable progress, capturing such human-object interactions remains difficult due to two main challenges. First, a video typically contains composite semantic context spanning multiple interaction phases, making it difficult to track the temporal changes of the interaction in the reconstruction. Second, under human-object occlusion, a single-view observation contains incomplete visual information about the interaction, resulting in geometrically inconsistent reconstructions. To address these challenges, we introduce HORIA, built upon two core designs. First, we decompose the entire input video into temporally grounded and semantically distinct interaction phases with motion-aware captioning, obtaining a specific text description for each phase. Second, conditioned on these text descriptions of the interaction, we propose an interaction-aware re-rendering that compensates for the limited single-view observation. Specifically, we render the initially reconstructed 4D human and object from novel viewpoints and refine the renderings with a text-to-video diffusion prior, which provides auxiliary novel-view supervision beyond single-view cues. As a result, our framework produces temporally coherent and accurate 4D reconstructions under diverse interaction scenarios, achieving state-of-the-art performance.
