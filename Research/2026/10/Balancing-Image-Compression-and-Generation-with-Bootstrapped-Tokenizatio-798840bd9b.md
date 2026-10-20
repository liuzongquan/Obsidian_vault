---
title: "Balancing Image Compression and Generation with Bootstrapped Tokenization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.05552"
tags: ["SelfBootTok", "图像分词", "gFID"]
---

# Balancing Image Compression and Generation with Bootstrapped Tokenization

提出SelfBootTok将图像信息分解为全局与局部token，生成仅用全局token，64 token取得gFID 1.56。

[阅读原文](https://arxiv.org/abs/2606.05552)

## 内容

arXiv:2606.05552v2 Announce Type: replace-cross
Abstract: Despite progress in image tokenization, standard methods encode redundant information by mixing all granularities within each token, thus redundancy persists between tokens. The mix of information of different granularity also complicates the training of generators. This paper introduces SelfBootTok, a method that resolves this by cleanly decomposing information into global and local token groups. Through self-bootstrapped learning, the model predicts local details exclusively from global tokens, shifting the burden of visual details from the generator to the tokenizer. Consequently, our generator is far more efficient, requiring only global tokens and reducing computation by approximately 40%, while delivering superior reconstruction and generation. Moreover, this paradigm scales elegantly: by leveraging more data or parameters to self-supervise local representation learning, SelfBootTok achieves a new state-of-the-art gFID score of 1.56 using only 64 tokens.
