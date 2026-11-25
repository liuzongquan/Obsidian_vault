---
title: "Conformalized Tree-Based Gradient Ensembles for Out-of-Distribution Detection and Plausible Recourse"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31319"
tags: ["反事实建议", "OOD门控", "共形校准"]
---

# Conformalized Tree-Based Gradient Ensembles for Out-of-Distribution Detection and Plausible Recourse

研究共形OOD门控与可行动约束的反事实搜索，gate_ALL在Adult与GMSC上显著降低留出检测器标记率但抬高建议成本。

[阅读原文](https://arxiv.org/abs/2611.31319)

## 内容

arXiv:2611.31319v1 Announce Type: cross
Abstract: Counterfactual recourse provides actionable feature adjustments that reverse unfavourable predictions made by automated decision models. However, when recourse search optimizes purely against classifier confidence or narrow proxy scores over gradient-boosted decision trees (GBDT), search procedures can exploit boundary artifacts and low-density regions---an instance of Goodhart's law---yielding out-of-distribution (OOD) recommendations that appear favourable nominally while lacking manifold plausibility. In this paper, we study conformalized OOD gating coupled with actionability-constrained counterfactual search across two tabular benchmarks: Adult and Give Me Some Credit (GMSC). Calibrating finite-sample anomaly gates (gate\_IF, gate\_LOF, and the conjunctive gate\_ALL) at significance level delta = 0.05 over isolation forest, local outlier factor, and k-nearest-neighbor signals, we audit generated counterfactuals against held-out GMM and OCSVM detectors alongside ablation studies (gen10, gen100, and relax). Across matched recourse pairs where both constrained and unconstrained searches succeed, gate\_ALL significantly reduces held-out OCSVM flags on Adult (N=541, Delta flag\_OCSVM = -0.0296, p\_Holm = 4.0e-4) and lowers both held-out flags on GMSC (N=540, Delta flag\_OCSVM = -0.0346, p = 1.0751e-4; Delta flag\_GMM = -0.1663, p = 3.5679e-16) while increasing matched recourse cost (Delta cost = +0.3035, p = 1.3365e-5) and narrowing overall feasibility. Our findings formalize the cost--feasibility--plausibility trade-off and demonstrate how conformal OOD gating audits recourse reliability on tabular ensembles.
