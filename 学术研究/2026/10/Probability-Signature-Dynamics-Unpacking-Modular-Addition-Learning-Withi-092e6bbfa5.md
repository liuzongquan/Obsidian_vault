---
title: "Probability-Signature Dynamics: Unpacking Modular Addition Learning Within Two-Layer Networks"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11833"
tags: ["概率签名", "模加法", "傅里叶电路"]
---

# Probability-Signature Dynamics: Unpacking Modular Addition Learning Within Two-Layer Networks

用概率签名分析两层网络模加法学习，解释傅里叶稀疏、频率匹配与相位对齐，并解释标签噪声下的反常现象。

[阅读原文](https://arxiv.org/abs/2610.11833)

## 内容

arXiv:2610.11833v1 Announce Type: new
Abstract: Neural networks trained on modular addition tasks often develop Fourier-structured representations that support exact generalization. While prior work has identified these Fourier circuits, the mechanism by which gradient-based training selects them from the data distribution remains unclear. We address this question using probability signatures, which express leading gradient interactions through conditional statistics of the training distribution. For modular addition, these signatures are cyclic shift operators and are diagonalized by the discrete Fourier transform, yielding approximately decoupled Fourier-mode dynamics. This explains the emergence of Fourier sparsity, frequency matching, and phase alignment. The same framework resolves a puzzle under label noise: corrupted examples can show faster early loss decrease than clean examples, despite lacking a coherent generalization rule. We show that noise increases conditional label collisions, strengthening early shared-coordinate reinforcement. Finally, this method can be applied to other operators. Taking XOR as an example, we observed the predicted frequency in experiments.
