---
title: "Regularizing Hard Examples Improves Adversarial Robustness"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30065"
tags: ["DPLS", "对抗鲁棒性", "标签平滑"]
---

# Regularizing Hard Examples Improves Adversarial Robustness

理论分析对抗训练中困难样本被记忆的现象，提出难度比例标签平滑DPLS，保留困难样本同时提升鲁棒性。

[阅读原文](https://arxiv.org/abs/2611.30065)

## 内容

arXiv:2611.30065v1 Announce Type: cross
Abstract: Recent studies have validated that pruning hard-to-learn examples from training improves the generalization performance of neural networks (NNs). In this study, we investigate this intriguing phenomenon -- the negative effect of hard examples on generalization -- in adversarial training. Particularly, we theoretically demonstrate that the increase in the difficulty of hard examples in adversarial training is significantly greater than the increase in the difficulty of easy examples. Furthermore, we verify that hard examples are only fitted through memorization of the label in adversarial training. We conduct both theoretical and empirical analyses of this memorization phenomenon, showing that pruning hard examples in adversarial training can enhance the model's robustness. However, the challenge remains in finding the optimal threshold for removing hard examples that degrade robustness performance. Based upon these observations, we propose a new approach, difficulty proportional label smoothing (DPLS), to adaptively mitigate the negative effect of hard examples, thereby improving the adversarial robustness of NNs. Notably, our experimental result indicates that our method can successfully leverage hard examples while circumventing the negative effect.
