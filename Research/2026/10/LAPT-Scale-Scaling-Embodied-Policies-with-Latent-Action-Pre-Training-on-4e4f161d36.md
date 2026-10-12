---
title: "LAPT-Scale: Scaling Embodied Policies with Latent Action Pre-Training on Human Videos"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13732"
tags: ["LAPT-Scale", "潜在动作", "VLA"]
---

# LAPT-Scale: Scaling Embodied Policies with Latent Action Pre-Training on Human Videos

提出LAPT-Scale用23.3K小时第一视角视频学连续潜在动作做策略预训练，真机成功率63.3%升至85.0%。

[阅读原文](https://arxiv.org/abs/2610.13732)

## 内容

arXiv:2610.13732v1 Announce Type: cross
Abstract: Scaling generalist robotic policies is limited by the high cost of collecting embodied interaction data. Large-scale egocentric human videos offer a rich alternative, but they lack robot action labels, and existing action annotation methods are often noisy under real-world visual complexity and diverse manipulation dynamics. We introduce LAPT-Scale, a scalable latent action pre-training paradigm with two components: LAPT-Scale-LAM learns continuous latent actions by explaining frame-to-frame visual transitions in human videos and uses them as human-derived supervision, while LAPT-Scale-Policy trains a VLA policy through human-video latent-action pre-training, target-robot embodiment alignment, and task-specific post-training. Unlike prior vector-quantized LAMs, LAPT-Scale-LAM uses a continuous latent space to preserve fine-grained motion and interaction dynamics. We further combine perceptual, semantic, and optical-flow alignment signals to improve transition-level supervision beyond pixel reconstruction. Trained on 23.3K hours of egocentric video, LAPT-Scale-LAM provides implicit action supervision for policy pre-training, yielding consistent scaling gains and improving real-robot success from 63.3% to 85.0% as annotated human video scales from 1K to 5K hours. The learned policy also generalizes to unseen visual conditions.
