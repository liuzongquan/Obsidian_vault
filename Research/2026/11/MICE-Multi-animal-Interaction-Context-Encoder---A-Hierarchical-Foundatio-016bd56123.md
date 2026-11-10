---
title: "MICE: Multi-animal Interaction Context Encoder - A Hierarchical Foundation Model for Mouse Behavior"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11644"
tags: ["MICE", "小鼠行为", "基础模型"]
---

# MICE: Multi-animal Interaction Context Encoder - A Hierarchical Foundation Model for Mouse Behavior

提出分层多动物交互上下文编码器，在六个小鼠姿态语料预训练并支持任意群体规模。

[阅读原文](https://arxiv.org/abs/2611.11644)

## 内容

arXiv:2611.11644v1 Announce Type: new
Abstract: Quantifying mouse behavior from pose is a foundational tool in neuroscience, ethology, drug discovery, and animal welfare. Self-supervised foundation models are a natural fit, but a foundation model for mouse behavior must handle social behavior - many behaviors that matter (aggression, courtship, mounting, allogrooming) are inherently multi-animal. Existing self-supervised pose models fall short: they encode each animal independently and discard interaction signal, hard-code the animal count, and pretrain one dataset at a time. We introduce MICE (Multi-animal Interaction Context Encoder), a hierarchical foundation model for mouse behavior that pretrains jointly on six mouse-pose corpora spanning one to four mice and 7 to 27 keypoints. MICE combines a hierarchical individual encoder capturing per-mouse kinematics at multiple temporal scales with a Perceiver-style social encoder whose learned latent codebook decouples parameter count from animal count, so a single checkpoint serves any group size without retraining. Across four evaluation protocols spanning six datasets, MICE matches or exceeds prior keypoint-based baselines, and layer-wise probing shows the social stage incrementally improves discriminability beyond the individual encoder. Code, weights, and data are available at https://github.com/eric0708/MICE.
