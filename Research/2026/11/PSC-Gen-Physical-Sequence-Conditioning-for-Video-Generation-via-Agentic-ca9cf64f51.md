---
title: "PSC-Gen: Physical Sequence Conditioning for Video Generation via Agentic Visual Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28756"
tags: ["PSC-Gen", "物理一致性", "视频生成"]
---

# PSC-Gen: Physical Sequence Conditioning for Video Generation via Agentic Visual Planning

提出免训练框架PSC-Gen，用Physics Agent规划物理状态并验证关键帧，再注入低频物理序列引导视频扩散生成。

[阅读原文](https://arxiv.org/abs/2611.28756)

## 内容

arXiv:2611.28756v1 Announce Type: new
Abstract: Recent advances in video diffusion models have enabled the synthesis of high-fidelity, visually compelling videos. However, despite being trained on internet-scale video data, understanding underlying physical laws and generating physically plausible dynamics remain challenging. To mitigate this, conditioning video generators on explicit physical reasoning has emerged as a promising direction. Nevertheless, existing conditioning approaches often fail to incorporate detailed physical guidance into generation, resulting in physically implausible motion or visual artifacts. We propose PSC-Gen, a training-free framework that employs an agentic approach to synthesize visual conditions and inject their core dynamics via low-frequency filtering. By iteratively planning physical states and verifying generated keyframes, our Physics Agent constructs visually and physically consistent keyframe sequences. We then interpolate these keyframes into a continuous physical sequence and inject only its low-frequency components, steering the video model to preserve physical dynamics while synthesizing fine visual details. Qualitative and quantitative evaluations across physics-informed and robotic manipulation benchmarks demonstrate that PSC-Gen faithfully follows instructions and generates physically plausible videos.
