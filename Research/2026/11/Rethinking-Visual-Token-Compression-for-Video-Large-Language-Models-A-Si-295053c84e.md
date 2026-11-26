---
title: "Rethinking Visual Token Compression for Video Large Language Models: A Simple Yet Strong Baseline"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.35394"
tags: ["SimpleComp", "视觉token压缩", "Video LLM"]
---

# Rethinking Visual Token Compression for Video Large Language Models: A Simple Yet Strong Baseline

提出免训练SimpleComp，在视觉特征空间做位置感知跨帧聚类，多数token保留率下优于现有视频token压缩方法。

[阅读原文](https://arxiv.org/abs/2609.35394)

## 内容

arXiv:2609.35394v2 Announce Type: replace
Abstract: Video large language models (Video LLMs) have achieved remarkable progress in video understanding, but their inference efficiency is constrained by the large number of visual tokens produced by long videos. Recent video token compression methods increasingly rely on complex, hand-crafted heuristics for token pruning or merging. This raises a fundamental question: how much of compression performance can be obtained by simply preserving the structure encoded in the visual representations? We investigate this question with SimpleComp, a simple and training-free baseline that performs position-aware cross-frame clustering in the visual feature space and represents each cluster using the mean of its original visual features. Extensive experiments across five video understanding benchmarks and three representative Video LLMs show that SimpleComp outperforms recent compression methods at most visual token retention ratios, with particularly strong robustness under extremely low retention rates. To understand this behavior, we analyze the feature space preserved by different compression methods in terms of local approximation fidelity and global coverage. The results show that stronger downstream performance is consistently associated with better preservation of the original visual feature distribution, especially its global coverage. These findings highlight feature-space preservation as an important consideration for video token compression under highly constrained token budgets. Our code is available at https://github.com/xiaozhang79/SimpleComp.
