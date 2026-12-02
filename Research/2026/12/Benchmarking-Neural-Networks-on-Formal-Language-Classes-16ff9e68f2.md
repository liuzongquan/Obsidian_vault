---
title: "Benchmarking Neural Networks on Formal Language Classes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00199"
tags: ["SoL", "形式语言", "Transformer"]
---

# Benchmarking Neural Networks on Formal Language Classes

在随机采样的形式语言类上评测Transformer、RNN和LSTM，发布SoL基准。

[阅读原文](https://arxiv.org/abs/2612.00199)

## 内容

arXiv:2612.00199v1 Announce Type: cross
Abstract: Understanding the computational abilities of neural networks is key to predicting their performance on real-world tasks, and formal language theory offers a mature, rigorous framework for characterizing what kinds of problems they can solve. A large body of theoretical work has sought to pin down which formal language classes they can express, but this work relies on various simplifications (e.g., hard attention) that differ from practice. Empirical studies that use unsimplified architectures therefore provide an important supplement to this work, but they typically evaluate models on small sets of hand-picked languages, leaving the rest of a class drastically underexplored. To remedy this, we evaluate transformers, simple RNNs, and LSTMs on formal languages sampled randomly from a hierarchy of pertinent classes: $\mathscr{R}$-trivial, star-free, regular, and context-free languages. We sample from distributions with full support over each class, so expanding the coverage of a class is simply a matter of scale. Our experiments on a benchmark of 30 languages per class, which we call SoL (Sets of Languages), reveal that transformers recognize some $\mathscr{R}$-trivial and star-free languages but no non-star-free regular languages. All models learn to approximate context-free languages well but struggle to recognize them perfectly. We have publicly released our code.
