---
title: "Beyond Static and Linear: What Attention Constraints Best Fit Human Reading Times?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-26T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.23818"
tags: ["阅读时间", "注意力约束", "认知建模"]
---

# Beyond Static and Linear: What Attention Constraints Best Fit Human Reading Times?

比较多种注意力记忆约束对Transformer拟合人类阅读时间的影响，内容敏感约束表现最佳。

[阅读原文](https://arxiv.org/abs/2608.23818)

## 内容

arXiv:2608.23818v2 Announce Type: replace
Abstract: Transformer-based language models are widely used as models of human language processing, yet their attention mechanisms allow lossless access to the full preceding context, unlike the limited memory systems of humans. We hypothesize that installing memory constraints into transformers' attention mechanisms can improve their fit to human behavioral data. While previous work has explored individual constraints in isolation, we conduct a systematic comparison of multiple attention-based memory mechanisms across different model sizes and training corpora, evaluating both psychometric predictive power for human reading times and grammatical competence. We additionally compare static constraints, in which the constraint strength is fixed throughout training, to dynamic memory curricula. We find that constraints that are sensitive to the content of intervening tokens consistently achieve the highest alignment with human reading times, outperforming distance-based constraints. We observe a dissociation between psychometric fit and grammatical competence under dynamic memory curricula, suggesting that Transformers cannot serve as a one-size-fits-all cognitive model.
