---
title: "The RNN Homunculus: Learning to Gate Long-Term Memory"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.14279"
tags: ["RNN门控", "长程记忆", "Mamba"]
---

# The RNN Homunculus: Learning to Gate Long-Term Memory

研究RNN门值学习问题，发现全部样本都需长程记忆时门控架构仍受梯度消失困扰，加入短依赖样本后门控RNN可匹配甚至超越Mamba与xLSTM的测试准确率。

[阅读原文](https://arxiv.org/abs/2610.14279)

## 内容

arXiv:2610.14279v1 Announce Type: cross
Abstract: Learning long-range dependencies with recurrent neural networks (RNNs) is difficult because of the vanishing gradient problem. Gated recurrent neural networks like GRUs and LSTMs address this problem and are commonly explained by their ability to create additive copy paths through time. This explanation is correct, but incomplete: useful RNN gate values must themselves be learned, which is typically done with another RNN. We study this gate-learning problem through carefully controlled sequence classification tasks. Our analysis shows that gated architectures struggle when all training samples require long-range memory and thus equally suffer from the vanishing gradient problem. We intervene by adding short-dependency samples which let gated models learn solutions that capture long-dependency samples, but also generalize across different class labels. When properly learned, gated RNNs match or even exceed the test accuracy of modern architectures like Mamba and xLSTM. Overall, our results highlight gate learning as a central part of learning long-range memory and show how training data can support this process by exposing the same task over shorter dependencies.
