---
title: "Tabular Foundation Models vs Tuned Gradient Boosting for Telecom Churn: A Profit- and Calibration-Aware Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12942"
tags: ["TabPFN-3.5", "梯度提升", "客户流失"]
---

# Tabular Foundation Models vs Tuned Gradient Boosting for Telecom Churn: A Profit- and Calibration-Aware Evaluation

在五个电信流失数据集上比较表格基础模型与调优GBDT，利润与概率校准结果参差。

[阅读原文](https://arxiv.org/abs/2611.12942)

## 内容

arXiv:2611.12942v2 Announce Type: replace
Abstract: A churn model is useful through the customers it selects for a retention offer: the better model is the one whose selection makes the campaign more profitable. Tabular foundation models (TFMs), pretrained networks that predict from a table of labelled examples without being trained on it, were recently reported to decisively outperform tree ensembles for churn. That comparison, however, used untuned gradient-boosted trees (GBDTs) and ranking metrics only. We ask whether the advantage holds against tuned GBDTs when models are judged by expected campaign profit and by the reliability of their probabilities. Four TFMs (TabPFN-2.5, TabPFN-3.5, TabPFN-3.5-Fast, TabICL v2) face LightGBM, XGBoost and CatBoost tuned with Optuna on validation AUC, on five public telecom datasets, three from real operators, with 10 repeated splits each and 20 pre-declared comparisons tested with a corrected t-test and Holm correction. TabPFN-3.5 earns significantly more expected maximum profit (EMP) than each tuned GBDT on two datasets, Cell2Cell (1.9%) and Iranian (7.6%). On Orange it is ahead in every split (14.3%), but not significantly after correction, and no TFM differs significantly from the GBDTs on the two fictional datasets. Across 27 assumed combinations of customer value, incentive cost and acceptance rate, TabPFN-3.5 stays ahead on all three real-operator datasets, though the size of its gain varies widely. Retuning the GBDTs on EMP moved no gap by more than 0.014 per customer. Ranking and probability reliability diverge: raw TabICL v2 underpredicts churn on Orange, and a threshold policy built on its probabilities loses 15.7% of attainable profit until it is recalibrated. Because the splits resample the same customers, the results describe these datasets, not telecom operators in general. The non-commercial licence of the TabPFN weights, rather than scoring cost, restricts production use.
