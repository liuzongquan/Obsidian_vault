---
title: "AdaptiveDeltaXAI: Adaptive Online Explanation for Continuous Datacenter Telemetry Monitoring"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40027"
tags: ["Delta-XAI", "数据中心", "解释刷新"]
---

# AdaptiveDeltaXAI: Adaptive Online Explanation for Continuous Datacenter Telemetry Monitoring

在Delta-XAI上加自适应刷新控制器，重复批量探针使解释阶段延迟从62.6ms降至9.75ms。

[阅读原文](https://arxiv.org/abs/2611.40027)

## 内容

arXiv:2611.40027v2 Announce Type: replace-cross
Abstract: Continuous monitoring repeatedly raises a prediction-change question: why did the anomaly score change since the previous observation? Delta-XAI [1] answers it with Full-SWING, a fresh prediction-change attribution, but recomputing it at every step is costly for continuous datacenter telemetry. We build on Delta-XAI and do not propose a new attribution method. AdaptiveDeltaXAI places an adaptive refresh controller around fresh Full-SWING attribution and labels reused maps as cached event context. The controller combines an EMA score-residual trigger, input-drift and maximum-age safeguards, and display-only temporal discounting; predefined feature groups are produced separately. On a controlled 48-hour synthetic stream, three-seed full-stream refresh rates are 8.09% +/- 0.02% for temperature and 4.63% +/- 0.25% for power. A repeated T4 batched probe reduces measured explanation-stage latency from 62.59 +/- 6.49 to 9.75 +/- 0.24 ms per decision, a 6.42-fold ratio of means; routine detector scoring and grouping are excluded. At retrospectively matched public refresh counts, adaptive event-refresh coverage is 100% across three named SMD units and 75.0% on PSM, compared with 82.8%/52.8% for periodic and 86.1%/40.3% for random controls. A direct prediction-difference perturbation test on 50 common temperature targets does not support Full-SWING superiority. These results support workload-specific scheduling savings while separating fresh-map completeness, event coverage, and attribution faithfulness. Code, tests and results tables: github.com/AdaptiveDeltaXAI (release v1.9).
