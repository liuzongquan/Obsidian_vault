---
title: "Do Language Models Know What Compelling Scientific Evidence Looks Like?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41015"
tags: ["科学证据评估", "校准训练", "Ibis0"]
---

# Do Language Models Know What Compelling Scientific Evidence Looks Like?

发布EDB-Bio科学证据推理基准（9.6万条），发现模型系统性欠自信，严格评分规则后训练显著改善校准，Ibis0实验选择效率为最佳前沿模型2.5倍。

[阅读原文](https://arxiv.org/abs/2610.41015)

## 内容

arXiv:2610.41015v1 Announce Type: cross
Abstract: Expert scientists excel at weighing empirical findings from multiple sources that vary in both statistical reliability and epistemic relevance. To what extent are language models, which are increasingly driving autonomous discovery systems, capable of such evidence deliberation? We introduce EDB-Bio, a scientific reasoning benchmark curated from real-world data in three biological domains: drug-perturbation transcriptomics, CRISPR screens, and human genome-wide association studies (GWAS). Each of EDB-Bio's 96k episodes presents a sequence of experimental results from published studies and asks the model to predict the probability that a target hypothesis is true. Out-of-the-box, open-weight and frontier models alike demonstrate systematic underconfidence and attain Brier scores comparable to a trivial base-rate forecaster. Post-training against strictly proper scoring rules significantly improves both calibration and discrimination. This calibration pays off downstream: in a sequential experiment selection task, our Ibis0 model is 2.5 times more efficient than the best frontier model. Throughout, quantifying evidence weights as Bayes factors reveals how models update their beliefs over time, whether they agree with expert biologists on relevance, and where they exhibit inconsistencies and biases. Our work extends calibration training and uncertainty analysis to a realistic scientific forecasting setting with applications to human cancer biology. We release all code, data, and trained models.
