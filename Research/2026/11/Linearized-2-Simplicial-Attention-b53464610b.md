---
title: "Linearized 2-Simplicial Attention"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.09307"
tags: ["线性化2-单纯形注意力", "KDA", "Triton内核"]
---

# Linearized 2-Simplicial Attention

将2-单纯形注意力线性化为随机特征形式，复杂度由三次降为二次，与KDA结合后验证损失2.35降至2.32。

[阅读原文](https://arxiv.org/abs/2608.09307)

## 内容

arXiv:2608.09307v2 Announce Type: replace
Abstract: We present a linearized form of 2-simplicial attention by rewriting the trilinear score as an inner product between a composite query and a key, so that the sum over keys takes the same form as ordinary softmax attention. We then approximate this sum with positive random features and store all previous keys in a fixed-size state, while the sum over second keys stays exact over all previous tokens. This reduces the cost from cubic to quadratic in sequence length, and both keys range over all previous tokens, which windowed 2-simplicial attention does not allow. We implement it with custom Triton kernels and combine it with Kimi Delta Attention to build a model with no softmax attention at all. With 15B equal training tokens on FineWeb-Edu, this model lowers validation loss from 2.35 to 2.32 over a KDA hybrid and lowers LAMBADA perplexity from 40 to 38.
