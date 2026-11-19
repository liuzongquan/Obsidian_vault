---
title: "Fast Bayesian Methods for Uncertainty Quantification in Sparse AI Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24159"
tags: ["贝叶斯", "不确定性量化", "Brier"]
---

# Fast Bayesian Methods for Uncertainty Quantification in Sparse AI Evaluation

论文用弱Beta先验与最多31个揭示结果做稀疏AI评测不确定性量化，AIMS Brier ALC 0.188477。

[阅读原文](https://arxiv.org/abs/2611.24159)

## 内容

arXiv:2611.24159v1 Announce Type: new
Abstract: Estimating how an AI system will perform on a new benchmark need not require another large model. We use public evaluation counts to choose a weak Beta prior, then update it exactly from at most 31 revealed outcomes. The predictor uses no item semantics, pretrained weights, or inference API. Its single online evaluation in the AIMS competition returned a team-reported Brier ALC of 0.188477, a 24.6% reduction from the constant-0.5 reference. The complete submission is 7,754 bytes; a server microbenchmark measures 12.71 microseconds per prediction with 31 matching labels. We describe how source evaluations are compressed into 301 prior means and show why a concentration of two lets new evidence rapidly determine the prediction. The resulting posterior gives exact uncertainty about the modelled success rate without numerical integration or neural inference. A public evaluation covers 79 system-benchmark pairs and eight seeds, reaching Brier ALC 0.200250 for the submitted method. Accompanying code and sufficient statistics reconstruct the fitted prior byte for byte and replay all 632 evaluation trajectories. The result demonstrates how much predictive value a compact Bayesian model can extract from sparse target feedback at very low online cost.
