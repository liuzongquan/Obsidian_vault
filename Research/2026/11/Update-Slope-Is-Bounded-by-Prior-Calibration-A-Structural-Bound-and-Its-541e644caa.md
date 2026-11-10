---
title: "Update Slope Is Bounded by Prior Calibration: A Structural Bound and Its Contingent Empirical Signature"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10325"
tags: ["更新斜率", "先验校准", "LLM预测评测"]
---

# Update Slope Is Bounded by Prior Calibration: A Structural Bound and Its Contingent Empirical Signature

揭示LLM预测器更新斜率指标的两大混淆：结果可知的证据构造使斜率虚高约四倍，且受先验校准结构性上限约束。

[阅读原文](https://arxiv.org/abs/2611.10325)

## 内容

arXiv:2611.10325v1 Announce Type: cross
Abstract: Evaluations of LLM forecasters increasingly measure how forecasts improve as richer evidence is supplied. We identify two confounds in this update-slope metric. First, outcome-aware evidence construction substantially inflates measured responsiveness: on the same models and questions, slopes are roughly four times larger than with resolution-blinded evidence ladders. Second, update slope is a change score with a prior-dependent structural ceiling, so raw comparisons can reflect differences in starting calibration rather than updating behavior. The ceiling defines only a feasible region; whether slope and prior calibration are empirically coupled depends on headroom utilization and varies across our Manifold, ForecastBench, and ACLED pools. Despite this variability, conditioning on prior calibration roughly triples the association between intermediate updating and final Brier score under both blinded and outcome-aware construction. Question identity also explains substantially more variance than model identity across the evaluated pools. We recommend building evidence ladders blind to outcomes, conditioning on prior calibration, and reporting headroom-normalized measures alongside raw slopes.
