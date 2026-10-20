---
title: "Modern GLOM: Canonical locks that encode part-whole hierarchies"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.26046"
tags: ["GLOM", "canonical locks", "部分-整体"]
---

# Modern GLOM: Canonical locks that encode part-whole hierarchies

提出Modern GLOM的规范锁几何原语，用高维向量的相对相位编码部分-整体层级，并分析网络中对称性破缺的迭代过程。

[阅读原文](https://arxiv.org/abs/2609.26046)

## 内容

arXiv:2609.26046v3 Announce Type: replace
Abstract: One of the challenges in representational learning is how to encode part-whole hierarchies in a neural net. Prior works rely on flattening tree-like structures into string-like sequences and training a sequence-to-sequence model via autoregression. While such a representation works for parse-trees in NLP, it is not entirely clear how to make it work for images. Thus, we propose a geometric primitive called canonical locks. The key idea is that parts/wholes can be modelled as higher-dimensional vectors ($d \geq 4$), and information can be encoded in their relative phase differences.
Inductively, the net consists of positionally-bound bottom-up and top-down neural fields, which drive each other to achieve a state of thermal equilibrium. Additionally, we show the existence of a few symmetrical configurations in the net. The computational iterations taken to break these symmetries depend on the angle between parts/wholes arranged on a disk (or more precisely a ring) in higher dimensions. It also appears to have connections to the psychological phenomenon of mental rotation.
