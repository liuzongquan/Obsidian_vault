---
title: "Rethinking Compact (<1M) Vision Models: Balancing Accuracy and Speed through Multi-Path Atrous Convolutions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 70
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00333"
tags: ["亚百万参数", "空洞卷积", "轻量模型"]
---

# Rethinking Compact (<1M) Vision Models: Balancing Accuracy and Speed through Multi-Path Atrous Convolutions

系统考察百万参数以下的视觉模型，提出多路空洞卷积架构，10万参数规模仍优于现有紧凑模型且推理快3.3倍。

[阅读原文](https://arxiv.org/abs/2612.00333)

## 内容

arXiv:2612.00333v1 Announce Type: new
Abstract: Deep learning has transformed computer vision, yet state-of-the-art models increasingly rely on large-scale architectures and datasets, reinforcing a "scale is all you need" paradigm. This trend creates challenges for real-time, resource-constrained systems, where even lightweight models often contain millions of parameters. This work, systematically investigates the landscape of deep learning models in the sub-1M parameter regime, for small- to medium-sized datasets representative of vision tasks (classification and detection), and provides empirical comparison of representative architectures, highlighting cross-dataset generalization under strict parameter budgets. Notably, it is observed that naive downscaling of existing architectures often leads to inconsistent performance, and that Vision Transformers underperform relative to CNNs in data-constrained, low-parameter settings. To address these gaps, this work proposes a novel architecture specifically tailored for the sub-1M regime that utilizes multi-path atrous convolutions to capture contextual features efficiently. The proposed model outperforms existing compact architectures even at 100K parameter regime, while delivering on average 3.3x faster inference on real devices. These results demonstrate that small-scale models, when architecturally rethought rather than merely reduced, can achieve both efficiency and competitive performance in constrained environments.
