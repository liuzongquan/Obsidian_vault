---
title: "A Foundation Model for Policy In-Context Longitudinal Causal Effect Estimation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32863"
tags: ["PICLE-PFN", "因果效应估计", "基础模型"]
---

# A Foundation Model for Policy In-Context Longitudinal Causal Effect Estimation

首个支持动态处理策略的纵向因果效应基础模型，单次前向预测潜在结果并改善不确定性校准。

[阅读原文](https://arxiv.org/abs/2610.32863)

## 内容

arXiv:2610.32863v1 Announce Type: new
Abstract: Longitudinal causal effect estimation is complicated by time-varying confounding and treatment-confounder feedback loops. Existing methods generally require data-specific nuisance-model fitting, and many are tailored to prespecified treatment sequences or prediction horizons, leading to time-consuming computation at deployment. We introduce \*Policy In-Context Longitudinal causal Effect estimation with Prior-data Fitted Networks\* (\*\*PICLE-PFN\*\*), the first foundation model for longitudinal causal effect estimation that supports \*dynamic\* treatment policies. PICLE-PFN represents target policies through in-context history-decision demonstrations, providing a unified interface for a broad class of treatment policies. Pretrained over synthetic data sampled from longitudinal structural causal models, PICLE-PFN amortizes causal effect estimation across datasets, policies, and horizons. Given a new observational dataset and target policy, it directly predicts conditional average potential outcomes (CAPOs) in one forward pass without task-specific training or hyperparameter tuning. Across synthetic and semi-synthetic longitudinal benchmarks, PICLE-PFN achieves competitive RMSE and substantially improved uncertainty calibration with a fraction of deployment runtime, compared to state-of-the-art conventional estimators trained and tuned separately for each dataset.
