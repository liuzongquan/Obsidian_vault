---
title: "Beyond Prompt Imitation: Capability-Aware Video Generation with Smaller Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27252"
tags: ["oracle控制阶梯", "视频生成", "预算化选择"]
---

# Beyond Prompt Imitation: Capability-Aware Video Generation with Smaller Models

提出oracle控制阶梯量化小视频模型与目标视频的差距闭合程度，并据此做预算化控制选择。

[阅读原文](https://arxiv.org/abs/2611.27252)

## 内容

arXiv:2611.27252v1 Announce Type: new
Abstract: Inference-time methods that lift a small open video generator toward a proprietary one are compared through preference scores, which never say how much of the gap to a target video they close. We introduce the oracle control ladder, which hands a fixed student progressively richer information from a target clip and reads the closure of each fidelity metric at each rung as an empirical headroom reference for the methods that must synthesize that information. On 954 clips of the principal student, a dense caption reproduces little of the appearance and almost none of the motion of a target, a first frame closes half of the appearance gap and a tenth of the motion gap, a depth video closes three quarters of the motion gap and leaves color untouched, and the two together close 64 to 94% of every fidelity gap across four teachers, while a second student agrees on the rungs that it accepts. An item response model forecasts which rung closes which clip with held-out AUC of 0.76 to 0.95 on the fidelity criteria and serves as the prior of a budgeted selection policy. When controls are free, a fixed dense-control rung is hard to improve upon, and once controls are priced the policy lies above the fixed-rung frontier at matched cost and survives critics that ruin critic-driven search.
