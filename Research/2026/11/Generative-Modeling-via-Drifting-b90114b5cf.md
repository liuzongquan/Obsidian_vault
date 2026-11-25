---
title: "Generative Modeling via Drifting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 87
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.04770"
tags: ["Drifting Models", "一步生成", "FID 1.54"]
---

# Generative Modeling via Drifting

提出漂移生成建模范式，训练中演化推前分布并支持单步推理，ImageNet 256上单步FID达1.54。

[阅读原文](https://arxiv.org/abs/2602.04770)

## 内容

arXiv:2602.04770v3 Announce Type: replace-cross
Abstract: Generative modeling can be formulated as learning a mapping f such that its pushforward distribution matches the data distribution. The pushforward behavior can be carried out iteratively at inference time, e.g., in diffusion/flow-based models. In this paper, we propose Drifting Models, a new generative modeling paradigm that evolves the pushforward distribution during training and naturally admits one-step inference. We introduce a drifting field that governs the sample movement and achieves equilibrium when the distributions match. This leads to a training objective that allows the neural network optimizer to evolve the distribution. In experiments, our one-step generator achieves state-of-the-art one-step results on ImageNet 256x256, with FID 1.54 in latent space and 1.61 in pixel space. We hope that our work opens up new opportunities for high-quality one-step generation.
