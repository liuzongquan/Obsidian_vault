---
title: "Are Diversity Metrics Measuring Diversity? A Capability-Controlled Audit of Majority-Vote Gain in LLM Ensembles"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.20768"
tags: ["多样性指标", "LLM集成", "多数投票"]
---

# Are Diversity Metrics Measuring Diversity? A Capability-Controlled Audit of Majority-Vote Gain in LLM Ensembles

审计五种多样性指标，发现其多数与成员能力共线，对LLM多数投票增益解释有限。

[阅读原文](https://arxiv.org/abs/2607.20768)

## 内容

arXiv:2607.20768v2 Announce Type: replace-cross
Abstract: Majority voting over LLMs is often expected to benefit from diversity, and diversity measures are often used to choose models to combine. We ask whether five such measures provide information about majority-vote gain beyond constituent capability. We study their associations with gain over the strongest member under explicit capability controls. We use three settings: MMLU-Pro (30 models, 453 complete items), TruthfulQA (22 models, 400 items; randomized option order), and MuSiQue (20 models, 578 items; correctness-count diagnostic). We find three main results. First, oracle complementarity is common, but size-3 voting beats the strongest member in only 9.95%, 4.68%, and 0.61% of ensembles. Second, strict diversity is nearly collinear with one minus mean accuracy (rho=+0.991/+0.988/+0.967). An exact identity explains much of this relationship, while the observed strength depends on the model pool. Third, best+mean controlled associations depend on the metric and benchmark. Double-fault is negative on MMLU-Pro (-0.398) and TruthfulQA (-0.515), with model-subpool intervals excluding zero; the MuSiQue estimate is weaker, uncertain, and roster-sensitive (-0.175). Its size-3 link to gain is partly algebraic and becomes weaker under stronger capability adjustment. We contribute a capability-controlled measurement audit of diversity statistics for heterogeneous LLM voting
