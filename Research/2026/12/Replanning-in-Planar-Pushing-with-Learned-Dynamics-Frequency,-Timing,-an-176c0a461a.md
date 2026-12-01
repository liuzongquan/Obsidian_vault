---
title: "Replanning in Planar Pushing with Learned Dynamics: Frequency, Timing, and Search Effort"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38568"
tags: ["平面推动", "重规划频率", "PushT"]
---

# Replanning in Planar Pushing with Learned Dynamics: Frequency, Timing, and Search Effort

在PushT上比较四类信号触发重规划规则，每步重规划平均成功33.7/64，但无规则优于对照。

[阅读原文](https://arxiv.org/abs/2611.38568)

## 内容

arXiv:2611.38568v1 Announce Type: cross
Abstract: Choosing when to replan trades off access to new observations against search cost. We compare four signal-triggered rules on simulated planar pushing (PushT) using a curve of fixed periods and two controls: random replans matched to each rule's overall rate, and schedules shuffled across tasks to preserve the rule's replan frequency at each episode step. Across 10 state-input training seeds and 64 tasks, replanning every step succeeded on 33.7 tasks on average versus 16.8 for every four steps (difference +16.9, 95% interval +11.6 to +22.2). With the same nominal computation per step, eight search rounds every four steps reached 34.2 successes in a post hoc comparison with an interval for the difference that included zero; increasing candidates instead still favoured every-step replanning. At the prespecified settings, no rule showed a clear success advantage over its rate-matched control. Some rules did better at lower thresholds. Across the tested settings, no rule showed a clear success advantage over its schedule-shuffled control. The shuffled control itself outperformed the rate-matched control in 7 of 13 settings after correction. Under milder changes to simulator damping, every-step successes fell to 4.0-23.0 of 64 while the simulator-scored planner finished 44-56. The comparison separates replanning rate from the pairing of replanning times with individual tasks.
