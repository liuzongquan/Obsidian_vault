---
title: "Deconfounded Bellman Planning for Budgeted Active Feature Acquisition"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35636"
tags: ["LIBRA", "主动特征获取", "贝尔曼规划"]
---

# Deconfounded Bellman Planning for Budgeted Active Feature Acquisition

提出LIBRA，用去混淆贝尔曼规划做预算主动特征获取，ICU血检量降低57.4-88.9%。

[阅读原文](https://arxiv.org/abs/2611.35636)

## 内容

arXiv:2611.35636v1 Announce Type: cross
Abstract: Active feature acquisition (AFA) selects feature groups sequentially or selectively per instance under resource budgets. Existing selectors often face a trade-off between myopic greedy rules that stall on multi-step interactions and rollout-based lookahead methods that are too slow for real-time triage. In addition, retrospective missing-not-at-random (MNAR) logs can reward the act of ordering rather than the measurement itself, while end-to-end neural selectors rarely transfer directly to frozen gradient-boosted trees (GBDTs) or shifted hospitals without target labels. We present LIBRA (Lagrangian Influence Bellman Resource Acquisition), an amortized Bellman planning framework for budgeted AFA. LIBRA avoids propensity-ratio division under MNAR by projecting updates orthogonally via a generalized Bregman Pythagoras identity onto a within-available counterfactual centroid p\_g(x\_O). It computes step utilities in closed form using a quadrature-free Hajek-Bregman potential and trains an EMA Double-Q policy with parameter-free trapezoidal weights targeting finite-horizon acquisition AUC, paired with Lagrangian cohort allocation. Across 70 blind runs on seven public datasets, LIBRA ranks first in sequential AUC (0.7670; Holm P <= 0.0023) and 50%-quota allocation (0.6597; Holm P <= 2.91 x 10^-18) at 32.5 ms per 1,000 samples (6.0x-364.3x faster than lookahead baselines). Under controlled MNAR interventions, it keeps decoy capture at 0.00% (vs. 9.1-58.7% for baselines) and avoids observational-to-interventional sign reversal. Across 75,482 ICU stays from 77 hospitals, LIBRA cuts diagnostic blood volume by 57.4-88.9% at matched or higher discrimination, routes directly into frozen LightGBM and XGBoost models, keeps 90%-sensitivity safety in 34.3-43.2% zero-draw windows, and transfers zero-shot across hospitals via unlabeled recalibration.
