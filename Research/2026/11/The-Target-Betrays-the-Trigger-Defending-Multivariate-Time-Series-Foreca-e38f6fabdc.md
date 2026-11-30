---
title: "The Target Betrays the Trigger: Defending Multivariate Time-Series Forecasters Against Backdoor Attacks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36079"
tags: ["SafeTime", "后门防御", "时间序列"]
---

# The Target Betrays the Trigger: Defending Multivariate Time-Series Forecasters Against Backdoor Attacks

提出SafeTime，利用目标侧证据检测并重标注多变量时间序列预测后门。

[阅读原文](https://arxiv.org/abs/2611.36079)

## 内容

arXiv:2611.36079v1 Announce Type: cross
Abstract: Training-data backdoors make multivariate time-series forecasters produce attacker-chosen futures whenever the input contains a trigger, while preserving ordinary forecasting accuracy. Existing defences assume clean reference data, class labels, attack knowledge, or a trained model, none of which a forecasting-data trainer may have. We observe that the attacker must supply training supervision from which the victim can learn the trigger-dependent forecast. In the published attacks we study, this supervision leaves target-side evidence that exceeds phase-matched natural dynamics, and it continues to do so when an adaptive attacker diversifies individual target shapes. \textsc{SafeTime} tests candidate target intervals against same-phase natural references and relabels the targets of suspicious channels before victim training. It requires no clean data, reference model, trigger or target specification, poisoning labels, or attacked-channel list. Experiments across five datasets, six forecasting architectures, and four published attacks show that \textsc{SafeTime} reduces implanted effects (attack success with the trigger minus without it) of up to 0.998 to at most 0.096, while lowering clean forecasting error in most configurations. Under a budgeted adaptive white-box search, full multichannel fixed-goal and outcome-goal poisons retain implanted effects of 0.73 to 0.95 before defence, but only 0.003 to 0.015 after relabelling and retraining.
