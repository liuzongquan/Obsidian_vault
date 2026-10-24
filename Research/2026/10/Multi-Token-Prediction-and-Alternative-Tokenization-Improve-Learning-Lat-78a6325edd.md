---
title: "Multi-Token Prediction and Alternative Tokenization Improve Learning Latent Multi-Hop Graph Search at Scale"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31439"
tags: ["多token预测", "图最短路", "分词改进"]
---

# Multi-Token Prediction and Alternative Tokenization Improve Learning Latent Multi-Hop Graph Search at Scale

从监督信号与分词两方面改进，用多token预测与替代分词让语言模型在更大规模图上学习最短路生成。

[阅读原文](https://arxiv.org/abs/2610.31439)

## 内容

arXiv:2610.31439v1 Announce Type: cross
Abstract: Given an unseen graph, a start node, $s$, and an end node, $t$, can a language model generate the shortest path from $s$ to $t$? Prior work has found that models fail to learn this task as the graphs scale. We show that this failure has two causes: the supervision signal and the tokenization. First, we theoretically establish and empirically demonstrate the effectiveness of multi-token prediction (MTP), and show that the benefits of MTP are topologically agnostic. Second, we introduce alternative tokenizations and show that the two causes are orthogonal. Using these methods, we break through the scaling wall observed by prior work, consistently and stably learning to solve the task at scales far beyond previous limits.
