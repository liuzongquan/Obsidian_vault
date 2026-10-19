---
title: "VStress: Correlation-Aware Auditing and Adaptive Budget Allocation for Repeated Verifiers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.36958"
tags: ["VStress", "验证器路由", "相关性审计"]
---

# VStress: Correlation-Aware Auditing and Adaptive Budget Allocation for Repeated Verifiers

提出可审计重放与相关性感知分配策略VStress-CA，按条件边际信息与调用成本决定是否继续调用重复验证器。

[阅读原文](https://arxiv.org/abs/2609.36958)

## 内容

arXiv:2609.36958v2 Announce Type: replace-cross
Abstract: Repeated verifier calls are useful only when they contribute conditional information. We introduce VStress, an auditable replay contract, and VStress-CA, a correlation-aware allocation policy that estimates the conditional marginal information of an unqueried verifier on a sealed calibration split, discounts uncertainty, normalizes by call cost, and stops or abstains when the next call is not informative. The controller freezes its decision and cost ledger before joining the clean oracle; a dependence-shift alarm disables channel preference and falls back to exact-stop. The controlled audit gives the mechanism boundary: at 35% symmetric corruption, majority-5 improves balanced accuracy from 0.6578 to 0.7739, whereas at 65% it loses 0.1226 points. In the matched fixed-budget comparison, breadth, redundancy, and adaptive allocation obtain balanced accuracies 0.6048, 0.6375, and 0.6538, with 3.4216 calls per item and an RLVR score of 0.6417 for VStress-CA. Dependence diagnostics also increase from same-model repeats to cross-family channels, with conditional marginal gains of 0.0126, 0.0462, and 0.0913. These measurements turn correlation from a post-hoc warning into an auditable allocation decision.
