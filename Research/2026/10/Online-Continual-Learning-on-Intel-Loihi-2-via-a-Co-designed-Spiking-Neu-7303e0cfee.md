---
title: "Online Continual Learning on Intel Loihi 2 via a Co-designed Spiking Neural Network"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2511.01553"
tags: ["CLP-SNN", "Loihi 2", "在线持续学习"]
---

# Online Continual Learning on Intel Loihi 2 via a Co-designed Spiking Neural Network

在Intel Loihi 2上实现首个在线持续学习脉冲网络CLP-SNN，0.33ms与0.05mJ完成预测更新。

[阅读原文](https://arxiv.org/abs/2511.01553)

## 内容

arXiv:2511.01553v3 Announce Type: replace-cross
Abstract: Edge AI must adapt to new classes and shifting data within a tight power budget, but online continual learning (learning from each sample before the next arrives) is where conventional processors are least efficient: each small update pays a full dispatch at full power. We present CLP-SNN, a spiking architecture that recasts the Continually Learning Prototypes (CLP) algorithm as event-driven neural dynamics: a self-normalizing local rule replaces CLP's global renormalization, prototype allocation becomes novelty-triggered neurogenesis, and correctness-modulated plasticity becomes reward-gated per-neuron metaplasticity. Deployed on Intel Loihi 2 as the first online continual learner on that chip, rehearsal-free CLP-SNN matches Replay and SLDA on OpenLORIS at 1-shot; at 25-shot, it stays within 0.8 percentage points of Replay and 6.2 points below covariance-based SLDA. Each prediction-and-update step on extracted features completes on-chip in 0.33 ms at 0.05 mJ, 7.3x lower latency and 341x lower energy than Replay on a Jetson Orin Nano.
