---
title: "From Retouched Images to Paired Videos: A Synthetic Benchmark for Face Video Retouching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18791"
tags: ["DeepVFR", "人脸视频修图", "合成基准"]
---

# From Retouched Images to Paired Videos: A Synthetic Benchmark for Face Video Retouching

发布合成配对人脸视频修图基准DeepVFR，含1024对150帧片段，用于受控评测但难以替代真实数据。

[阅读原文](https://arxiv.org/abs/2611.18791)

## 内容

arXiv:2611.18791v1 Announce Type: new
Abstract: Paired unretouched/retouched face videos are costly to produce because professional editing must remain consistent over time, while releasing identifiable face footage raises privacy, consent, and governance concerns. We present DeepVFR, an initial controlled synthetic benchmark-not a new retouching architecture-for paired face video retouching. Starting from paired synthetic DeepFRR images, Wan2.2 generates mild-motion source clips, and backend-specific face transfer constructs synchronized proxy retouching targets, followed by automatic validity screening and manual visual inspection. DeepVFR contains 1,024 pairs of 150-frame clips at 30 fps, evaluated under an identity-disjoint protocol with explicit frame correspondence; release metadata will record the construction route. Within-benchmark baselines, external checkpoints applied to DeepVFR, qualitative analysis, and a 17-participant ranking study establish reference behavior in the controlled domain. The constructed targets exhibit a substantial low-preference tail in the human study. Because both streams inherit synthetic content and the targets additionally inherit commercial-API or face-transfer artifacts, the benchmark neither replaces artist-retouched captured video nor establishes synthetic-to-real generalization. DeepVFR provides a starting point for paired supervision and controlled evaluation. Data, individual study rankings, and training logs will be made publicly available upon acceptance. Broader motion coverage and real-video validation remain future work.
