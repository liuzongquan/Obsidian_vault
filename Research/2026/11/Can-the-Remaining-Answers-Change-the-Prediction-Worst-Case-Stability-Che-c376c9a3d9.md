---
title: "Can the Remaining Answers Change the Prediction? Worst-Case Stability Checks for Personalized Rating Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11733"
tags: ["个性化评分", "最坏情况界", "审计证书"]
---

# Can the Remaining Answers Change the Prediction? Worst-Case Stability Checks for Personalized Rating Models

对加性响应的个性化评分模型给出缺失评分的最坏情况精确界，在两个自评队列下认证5.4%和10.5%的目标。

[阅读原文](https://arxiv.org/abs/2611.11733)

## 内容

arXiv:2611.11733v1 Announce Type: new
Abstract: Missing ratings can overturn a personalized model's current prediction. For completed models with additive response scores, exact worst case bounds check all missing assignments without changing the current predictor. We evaluate this audit retrospectively in two self-triage cohorts, 108 clinicians rating three simulated psychiatric interviews, and 126 counseling demonstrations annotated by ten experts. Under shared random half histories, Fisher adaptation based on observed ratings reduces log loss relative to response frequency by 0.1071 nats in the clinician audit (95% CI [0.0867,0.1261]) and 0.0223 in counseling (95% CI[0.0121,0.0321]). The counseling test excludes target experts and source videos from training. Certification covers 5.4% and 10.5% of targets; fixed width acquisition raises coverage to 13.7% and 28.6% at the same budgets. With weights and responses held fixed, the observed-rating update also has lower loss than an affine partial update while certifying exactly the same evaluated targets. The certificate establishes agreement with the completed model, not correctness or stability at intermediate updates. These rating tasks test the method; clinical usefulness remains untested.
