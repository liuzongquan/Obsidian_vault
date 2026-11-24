---
title: "Counting Under Disagreement: Dollar-Weighted Measurement, Selective Machine Labelling and Budgeted Human Review from Disagreeing AI Readers of Administrative Text"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13215"
tags: ["美元加权估计", "机器标注", "人工复核"]
---

# Counting Under Disagreement: Dollar-Weighted Measurement, Selective Machine Labelling and Budgeted Human Review from Disagreeing AI Readers of Administrative Text

研究多模型读取行政文本时金额总量的估计与人工复核预算分配，两阶段复核策略在100次查询下使总量RMSE降低42%。

[阅读原文](https://arxiv.org/abs/2611.13215)

## 内容

arXiv:2611.13215v2 Announce Type: replace
Abstract: We study AI-assisted measurement when one text label applies to many administrative records, the target is a monetary total, and the human readings that anchor the machines disagree. The testbed is 121,070 grant-purpose texts from US tax filings (799,675 records, $126.4B), labelled by a rule-based classifier and three language models, with a designed sample of 651 texts read independently by three people under one codebook, who then adjudicated the 152 texts they split on. We state exact conditions for a fixed-predictor difference estimator and for a cross-fitted predictor whose folds are assigned to the whole frame independently of the sample, under Poisson sampling, and assess the implemented fixed-size procedures by simulation: 8 predictors whose own totals span $12.5-15.0B agree to within $0.4B once rectified. Two rules that accept machine labels at a stated dollar-weighted error, weighted conformal p-values under a dollar measure and Learn-then-Test on the design estimate of the error, are evaluated on nested held-out folds and on design re-draws with synthetic truths; their error control in deployment is not established, and the count-based rule accepts no text under a dollar-drawn sample. In a replay that counts every reference label a policy queries, pilot included (not the readings behind it), a two-phase review policy whose calibrator is fitted on its own first phase reduces the RMSE of the total by 42% at 100 queries relative to dollar-proportional sampling, while pure Neyman allocation fails with an uncalibrated predictor. Independent readers shift the estimated total by $3.93B, 2.7 times the sampling interval; the adjudicated reading puts it at $13.49B; institution-level intervals under-cover at every size. Reference-dependent results are re-run under each reader. The results identify benefits and limits of using learned predictions to decide what a person should verify.
