---
title: "A Jury, Not an Electorate: Label-Free Reliability Estimation for Ensembles of Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21085"
tags: ["模型集成", "可靠性估计", "EM"]
---

# A Jury, Not an Electorate: Label-Free Reliability Estimation for Ensembles of Language Models

将多语言模型集成视为陪审团，用EM从无标注一致性模式估计各专家可靠性，1560题基准上与标签拟合相当。

[阅读原文](https://arxiv.org/abs/2610.21085)

## 内容

arXiv:2610.21085v2 Announce Type: replace-cross
Abstract: An ensemble of language models is a jury, not an electorate. The answers are testimony from witnesses of unknown reliability, and the question is not what the majority said but who is credible. Most ensemble methods assign each expert a fixed reputation, often learned from labels. We ask whether it can instead be inferred from the pattern of agreement and disagreement among the experts. We model the experts as a jury: each question has a latent true answer, each expert reports it with unknown reliability, and those reliabilities are estimated by Expectation Maximisation (EM) from unlabelled answer configurations alone. We show that its decision rule reduces to a log-odds weighted linear score over the experts' answer distributions. What changes is not how the jury votes, but how it learns whom to trust. On a 1560-question benchmark, the jury, with nine experts of up to 3B parameters, performs comparably to the same fusion rule with label-fitted weights, showing no statistically significant advantage from supervision. Instead, it outperforms the best single model with matched self-consistency and the strongest label-free alternative on the full benchmark.
