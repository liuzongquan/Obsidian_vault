---
title: "TWS-V: Traceable Visual Evidence for Decision-Time Validation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38948"
tags: ["TWS-V", "视觉证据", "决策时验证"]
---

# TWS-V: Traceable Visual Evidence for Decision-Time Validation

提出TWS-V调度时契约，将视觉提议绑定来源与时间，在720个测试回合中提升选择性修复完成率并减少无效动作。

[阅读原文](https://arxiv.org/abs/2611.38948)

## 内容

arXiv:2611.38948v1 Announce Type: new
Abstract: Visual grounding is usually judged on the frame where it was computed, but that frame may no longer support the intended action at dispatch. In an executed GUI counterexample, byte-identical screenshots lead to opposite task outcomes. TWS-V is a dispatch-time contract that binds each proposal to the source, context, target, and time interval of its evidence. It keeps unknowns explicit and validates cached and replacement proposals separately within a bounded repair budget. We jointly evaluate completion, invalid actions, and cost.
Across 720 controlled test episodes, selective repair completes 119/180 versus 95/180 for budget-matched random repair, using 104 versus 110 resolver calls. On 300 native-application episodes, a contract-plus-correlation rule matches always re-grounding on completion with one tenth as many re-groundings. In a controlled repair study, validating replacements eliminates 18 imposed invalid actions and raises clean completion from 78/96 to 96/96.
In 24 paired offline replays using Black Forest Labs' frozen FLUX 3 Action, TWS-V admits all six fresh, correctly bound proposals and withholds 18 with stale evidence, substituted action chunks, or missing dispatch time. The replays use six observations from two recordings. In one RoboLab development scene, an exterior-view check rejects a viable replacement and times out after a banana shift. At a separate pre-release fork in the same scene, all three refresh policies finish 48 steps sooner than scheduled reuse after a bowl shift. On new natural videos, a learned adoption head fails the prespecified joint comparison against a simple rule. These results show how to audit when a visual agent should reuse evidence, refresh it, or abstain.
