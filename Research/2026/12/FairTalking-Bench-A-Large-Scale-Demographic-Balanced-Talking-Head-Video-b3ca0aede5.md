---
title: "FairTalking-Bench: A Large-Scale Demographic-Balanced Talking-Head Video Benchmark for Deepfake Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38010"
tags: ["FairTalking", "Deepfake检测", "人口均衡"]
---

# FairTalking-Bench: A Large-Scale Demographic-Balanced Talking-Head Video Benchmark for Deepfake Detection

发布FairTalking-Bench，26676个口播头视频覆盖8种生成算法与48个人口子群，用于公平Deepfake检测。

[阅读原文](https://arxiv.org/abs/2611.38010)

## 内容

arXiv:2611.38010v1 Announce Type: new
Abstract: Recent advances in talking-head generation have increased the realism and diversity of Deepfakes. However, existing Deepfake video benchmarks predominantly focus on GAN-based face swapping and do not consider demographic balance and modern generation paradigms. To address this gap, we introduce FairTalking-Bench, a large-scale and demographically balanced talking-head video benchmark for fair Deepfake detection, which comprises 26,676 videos encompassing eight advanced generation algorithms (e.g., Diffusion, Flow-matching, AE/GAN, and 3DMM), with demographic balance across three attributes in 48 subgroups: gender (2 categories), age (6 groups), and race (4 groups). Based on FairTalking-Bench, we design four protocols to evaluate the performance of deepfake detectors under zero-shot robustness, demographic fairness, cross-generator generalization, and identity-consistent detection settings. Extensive experimental results suggest that generalization-oriented orthogonal representation decomposition may improve zero-shot transfer. Demographic balance improves detection performance and reduces most group disparities. Flow-based generators challenge existing detectors but offer promising training distributions for improved cross-generator generalization. Pretrained representations promote cross-generator generalization, whereas generator-specific artifacts hinder it. Finally, identity-paired evaluation reveals identity-related shortcuts, motivating the disentanglement of identity information from forgery-related features. The dataset and code will be made publicly available upon acceptance.
