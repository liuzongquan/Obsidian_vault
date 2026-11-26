---
title: "How Much Dependency Can a Marginal Rule See? Total Correlation in Diffusion LM Parallel Decoding"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31990"
tags: ["扩散语言模型", "并行解码", "总相关"]
---

# How Much Dependency Can a Marginal Rule See? Total Correlation in Diffusion LM Parallel Decoding

论文估计掩码扩散语言模型并行提交token集合的条件总相关，比较六种边际规则并指出读数索引校验必要性。

[阅读原文](https://arxiv.org/abs/2611.31990)

## 内容

arXiv:2611.31990v1 Announce Type: cross
Abstract: A masked diffusion language model is fast because it commits several tokens per step. Each token is sampled from its own marginal, so the dependency between the tokens is lost, and the size of that loss is the conditional total correlation C of the committed set. Most decoders choose the set from per-position marginals, which can bound C but cannot determine it. We ask how well they predict it. We estimate C for fixed candidate sets on four masked diffusion LMs from two families. On three of the four, the best marginal-only predictor is off by about one bit (0.74 to 1.17), 1.8 to 3.7 times less than a baseline that knows only the bound, and most of this accuracy comes from the bound itself. On a subset, our estimate ranks sets like the exact KL cost of a parallel commit, but sits a median 0.4 to 1.1 bits below it on prose and when the rest of the text is still masked. Dream-instruct is the exception, mainly on prose, where its conditionals are least self-consistent. Among six common marginal rules, pooling over the set beats gating on its weakest position in all 24 paired comparisons. The measurement needs a validated readout: Dream and LLaDA place a position's prediction at different logit indices, and the wrong index inflates an inconsistency diagnostic 14 to 41 times. We give three checks that measure the convention. Our results concern predicting C for a fixed set, not what a dependency-aware decoder gains.
