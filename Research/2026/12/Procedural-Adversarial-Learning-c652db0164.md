---
title: "Procedural Adversarial Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06890"
tags: ["PAL", "程序化对抗", "Simple-PAT"]
---

# Procedural Adversarial Learning

提出程序化对抗学习框架，在程序生成器参数空间用零阶优化搜索困难样本，Simple-PAT在最坏情况误差上较标准训练降低2.11倍。

[阅读原文](https://arxiv.org/abs/2611.06890)

## 内容

arXiv:2611.06890v2 Announce Type: replace
Abstract: For many computer vision tasks, neural networks can be trained to produce a low average error, yet they still fail on seemingly simple scenes. Reducing these failures requires first finding them, but they may not be in a fixed dataset. We study procedural adversarial learning (PAL), a framework of minimax training and adversarial evaluation which searches the input space of a procedural generator for difficult instances. The procedural generator is an interpretable program mapping a low-dimensional vector of control parameters (e.g. layout, lighting, pose) to a rendered image and its label. We introduce the Simple-PAT algorithm, which uses zeroth-order optimization in the procedural generator's parameter space to propose adversarial training samples that are generated on demand. We also create PAL-Dojo, a collection of efficient procedural generators for surface normal estimation, image segmentation, and human pose estimation. Against our strongest black-box adversary with 150M aggregate queries, Simple-PAT reduces worst-case error by a geometric mean of 2.11x compared to standard training and 1.75x compared to the strongest robust training baseline. Against adversaries of varied strengths Simple-PAT is more robust than all baselines. Code is available at https://github.com/princeton-vl/procedural-adversarial-learning.
