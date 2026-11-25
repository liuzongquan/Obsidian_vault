---
title: "PSC-Gen: Physical Sequence Conditioning for Video Generation via Agentic Visual Planning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28756"
tags: ["PSC-Gen", "物理条件", "视频生成"]
---

# PSC-Gen: Physical Sequence Conditioning for Video Generation via Agentic Visual Planning

论文提出免训练框架 PSC-Gen，用智能体规划物理关键帧并注入低频分量提升视频物理合理性。

[阅读原文](https://arxiv.org/abs/2611.28756)

## 内容

arXiv:2611.28756v2 Announce Type: replace
Abstract: Recent advances in video diffusion models have enabled the synthesis of high-fidelity, visually compelling videos. However, despite being trained on internet-scale video data, understanding underlying physical laws and generating physically plausible dynamics remain challenging. To mitigate this, conditioning video generators on explicit physical reasoning has emerged as a promising direction. Nevertheless, existing conditioning approaches often fail to incorporate detailed physical guidance into generation, resulting in physically implausible motion or visual artifacts. We propose PSC-Gen, a training-free framework that employs an agentic approach to synthesize visual conditions and inject their core dynamics via low-frequency filtering. By iteratively planning physical states and verifying generated keyframes, our Physics Agent constructs visually and physically consistent keyframe sequences. We then interpolate these keyframes into a continuous physical sequence and inject only its low-frequency components, steering the video model to preserve physical dynamics while synthesizing fine visual details. Qualitative and quantitative evaluations across physics-informed and robotic manipulation benchmarks demonstrate that PSC-Gen faithfully follows instructions and generates physically plausible videos.
