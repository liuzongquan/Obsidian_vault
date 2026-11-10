---
title: "SPARK: Simple Post-training for Adapting pRetrained Knowledge to Robot Control"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12102"
tags: ["SPARK", "机器人控制", "后训练"]
---

# SPARK: Simple Post-training for Adapting pRetrained Knowledge to Robot Control

提出SPARK后训练方法，以时间抽象与知识保留适配基础模型到机器人控制，提升成功率与泛化。

[阅读原文](https://arxiv.org/abs/2611.12102)

## 内容

arXiv:2611.12102v1 Announce Type: cross
Abstract: Large-scale representation learning has produced public foundation models that provide strong general-purpose visual features. However, their pretraining objectives are not designed for robot representation learning, so the resulting embeddings tend to emphasize global semantics rather than the temporally sensitive representations required for robot control. Training robot models from scratch is also undesirable due to the limited scale and high collection cost of robotics data, as well as the substantial computational burden of pre-training. In this paper, we propose SPARK (Simple Post-training for Adapting pRetrained Knowledge), a post-training method that adapts foundation models to robot control. SPARK is built on two principles: temporal abstraction, which encourages the encoder to derive compact features that preserve information essential for understanding temporal changes and action-relevant scene structure, and knowledge preservation, which aligns patch-level representations with those of the original foundation model to retain useful pretrained semantics. These objectives yield compact visual state representations that remain semantically meaningful while preserving useful prior knowledge. Experiments across multiple robotics benchmarks show that SPARK consistently improves success rates and generalization over vanilla foundation models, and further demonstrate that these gains transfer to real-world robot manipulation.
