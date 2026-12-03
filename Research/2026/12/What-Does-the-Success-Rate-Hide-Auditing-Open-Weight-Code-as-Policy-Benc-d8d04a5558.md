---
title: "What Does the Success Rate Hide? Auditing Open-Weight Code-as-Policy Benchmarks for Deployment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02930"
tags: ["code-as-policy", "基准审计", "开放权重模型"]
---

# What Does the Success Rate Hide? Auditing Open-Weight Code-as-Policy Benchmarks for Deployment

用21个开放权重模型重跑代码即策略基准，发现成功率掩盖静默失败与协议缺陷。

[阅读原文](https://arxiv.org/abs/2612.02930)

## 内容

arXiv:2612.02930v1 Announce Type: cross
Abstract: Code-as-policy agents write programs that control robots, and benchmarks rank them by success rate. Their leaderboards focus on large frontier models, often behind closed APIs, and leave out what a deployment team needs: results for small open-weight models, what is lost by choosing a smaller one, and an evaluation the team can inspect. We re-run a published benchmark with 21 open-weight models (0.6B-32B parameters) on a machine we control, at API levels ranging from a privileged API that reads object poses from the simulator to a sensor API that offers only what a real robot provides. We find three gaps in what the success rate reports. First, it does not separate programs that raise an error, and so hand a retry loop an error message, from programs that fail silently, running to completion while moving the arm wrongly; with the privileged API, larger models fail less often, but nearly always silently. Second, the score is only as sound as the protocol behind it: seventeen bugs in our own pipeline produced plausible scores instead of errors, several of them in the serving stack that a closed API hides. Third, pass/fail is too coarse: a score of zero covers both one-line fixes and rewrites, and privileged-API scores do not transfer to the sensor API, where success falls from 26.5% to 2.8%. We turn these gaps into recommendations for deployment evaluation and will release the failing programs with verified minimal repairs, a defect taxonomy and a claims register that recomputes every number.
