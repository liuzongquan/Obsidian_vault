---
title: "PheromoneLM: Causal Ridge Memory and Higher-Order Binding for Fixed-State Language Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00773"
tags: ["PheromoneLM", "关联记忆", "长上下文检索"]
---

# PheromoneLM: Causal Ridge Memory and Higher-Order Binding for Fixed-State Language Modeling

提出PheromoneLM，结合因果卷积与矩阵关联记忆，在1024 token窗口内通过全部passkey检索测试。

[阅读原文](https://arxiv.org/abs/2612.00773)

## 内容

arXiv:2612.00773v1 Announce Type: new
Abstract: Can a language model recover a rare passkey after the tokens that carried it have left its local convolution window? PheromoneLM pairs a 16-layer causal convolutional backbone with matrix-valued associative memories. Online ridge regression discounts frequently written key directions, and a higher-order vector symbolic architecture binds ordered token pairs and triples into retrieval cues. The model has 89.56 million parameters and uses 3,265,540 bytes (3.11 MiB) of streaming state at batch size one, independent of sequence length. After a five-stage curriculum, it retrieves the passkey in all 30 Chinese and English test cases within the 1,024-token training window, up from 3 of 30 at the preceding checkpoint. At 2,048 tokens it succeeds at all three tested insertion depths in Chinese and at one of three in English. These small, depth-resolved probes reveal a language-dependent limit to extrapolation that the in-window aggregate conceals.
