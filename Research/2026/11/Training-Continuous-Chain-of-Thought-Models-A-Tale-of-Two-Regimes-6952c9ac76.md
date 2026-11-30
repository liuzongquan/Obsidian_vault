---
title: "Training Continuous Chain of Thought Models: A Tale of Two Regimes"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.16972"
tags: ["C-MTP", "连续CoT", "潜在推理"]
---

# Training Continuous Chain of Thought Models: A Tale of Two Regimes

提出直接监督的连续思维链训练方法C-MTP，将每个潜在向量建模为CoT嵌入均值，并指出长推理链下现有连续CoT方法性能下降约60%。

[阅读原文](https://arxiv.org/abs/2607.16972)

## 内容

arXiv:2607.16972v2 Announce Type: replace
Abstract: Continuous Chain-of-Thought methods replace verbose reasoning traces with a short sequence of dense latent representations. Earlier continuous CoT methods indirectly supervise the latent representations such that their final states match that of verbose reasoning traces, requiring autoregressive, slow generation during training. We introduce C-MTP, a simpler, faster direct supervision approach that models each latent as an average of the embeddings in the CoT traces to be compressed. Our approach outperforms a prior direct supervision method that approximates the distribution of compressed tokens, and performs competitively with slower indirect supervision approaches in the existing evaluation setup with simplified CoT traces (less than 100 tokens). Lastly, we extend the evaluation of Continuous CoT methods to complex tasks with longer reasoning traces ($\ge$ a few hundred reasoning tokens). We find both direct and indirect supervision training methods perform poorly (roughly 60\% performance drop) in this setting, revealing the limitations of current continuous CoT methods. The code and checkpoints are released at https://github.com/Varun221/cmtp\_research.
