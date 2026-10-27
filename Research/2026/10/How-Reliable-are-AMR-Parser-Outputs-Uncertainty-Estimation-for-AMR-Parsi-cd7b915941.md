---
title: "How Reliable are AMR Parser Outputs? Uncertainty Estimation for AMR Parsing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 71
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13236"
tags: ["AMR解析", "不确定性估计", "黑盒评估"]
---

# How Reliable are AMR Parser Outputs? Uncertainty Estimation for AMR Parsing

首次在黑盒设置下用beam候选相似度估计AMR解析不确定性，并用预测拒绝比评估解析器可靠性。

[阅读原文](https://arxiv.org/abs/2610.13236)

## 内容

arXiv:2610.13236v2 Announce Type: replace
Abstract: Recent advances have significantly improved the performance of Abstract Meaning Representation (AMR) parsers, yet determining when their outputs can be trusted remains largely unexplored. This work presents the first study of uncertainty estimation for AMR parsers in a black-box setting using top-k beam-search candidates. Uncertainty is estimated from pairwise candidate similarities and evaluated using the Prediction Rejection Ratio. This work characterises the relationship between parsing performance and uncertainty, evaluates the reliability of beam candidate distributions, analyses the effect of evaluation metrics on uncertainty assessment, and identifies parsers that provide the strongest balance between performance and reliability. Experimental results show the value of uncertainty estimation as a complementary dimension for evaluating AMR parsers.
