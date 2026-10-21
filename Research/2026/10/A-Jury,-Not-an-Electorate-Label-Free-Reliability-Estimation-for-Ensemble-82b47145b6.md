---
title: "A Jury, Not an Electorate: Label-Free Reliability Estimation for Ensembles of Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21085"
tags: ["模型集成", "陪审团", "EM估计"]
---

# A Jury, Not an Electorate: Label-Free Reliability Estimation for Ensembles of Language Models

把模型集成视为陪审团，用EM从无标注一致性估计专家可靠性，九个3B级专家媲美监督权重。

[阅读原文](https://arxiv.org/abs/2610.21085)

## 内容

arXiv:2610.21085v2 Announce Type: replace
Abstract: An ensemble of language models is a jury, not an electorate. The answers are testimony from witnesses of unknown reliability, and the question is not what the majority said but who is credible. Most ensemble methods assign each expert a fixed reputation, often learned from labels. We ask whether it can instead be inferred from the pattern of agreement and disagreement among the experts. We model the experts as a jury: each question has a latent true answer, each expert reports it with unknown reliability, and those reliabilities are estimated by Expectation Maximisation (EM) from unlabelled answer configurations alone. We show that its decision rule reduces to a log-odds weighted linear score over the experts' answer distributions. What changes is not how the jury votes, but how it learns whom to trust. On a 1560-question benchmark, the jury, with nine experts of up to 3B parameters, performs comparably to the same fusion rule with label-fitted weights, showing no statistically significant advantage from supervision. Instead, it outperforms the best single model with matched self-consistency and the strongest label-free alternative on the full benchmark.
