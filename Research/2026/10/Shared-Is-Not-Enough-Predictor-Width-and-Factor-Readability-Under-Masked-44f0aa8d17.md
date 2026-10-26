---
title: "Shared Is Not Enough: Predictor Width and Factor Readability Under Masked Latent Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32562"
tags: ["I-JEPA", "预测器宽度", "自监督"]
---

# Shared Is Not Enough: Predictor Width and Factor Readability Under Masked Latent Prediction

在因子已知的模拟器中对比I-JEPA、SimCLR与BYOL，发现加宽预测器可反转其因子可读性排序。

[阅读原文](https://arxiv.org/abs/2610.32562)

## 内容

arXiv:2610.32562v1 Announce Type: cross
Abstract: Masked latent prediction methods such as I-JEPA aim to learn predictable features, but what determines which information they retain is less clear. We built a simulator in which every factor behind an image is known, so a probe can measure how readable each factor remains after training. We trained small encoders (0.7M parameters) with I-JEPA, SimCLR and BYOL on the same pairs of views and probed a factor that both views share. I-JEPA had a predictor with half the encoder's width and depth, the proportions it uses for ViT-B. Its median score was about 40% of SimCLR's. Widening the predictor to the encoder's width reversed this ordering at every training seed, against both other methods. We release the simulator and the trained models.
