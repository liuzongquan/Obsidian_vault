---
title: "Sequential Recovery Updates for Learned Controllers under Successful-Trajectory Preservation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02555"
tags: ["顺序恢复更新", "成功轨迹保护", "控制器"]
---

# Sequential Recovery Updates for Learned Controllers under Successful-Trajectory Preservation

通过约束技能入口规则而非参数，新增62次恢复且不损失基线控制器原有成功轨迹。

[阅读原文](https://arxiv.org/abs/2611.02555)

## 内容

arXiv:2611.02555v1 Announce Type: cross
Abstract: A competent learned controller already recovers from many disturbances. Improving it means learning a correction, and learning when not to apply it. Freezing a skill's parameters does not settle the second half. In a controller that routes among frozen skills, a new entry rule can redirect the states an old skill succeeded on. We therefore constrain entry instead of parameters. Each update searches for a feedback skill at a measured failure. It fits an entry rule that reads observations and rejects every state on an accumulated successful trajectory. The skill is admitted only if the composed controller reproduces the new recovery on its own and replays every protected trajectory exactly. A finite-trajectory condition states when this preserves the previous controller. One mechanism runs on four streams: two motions on each of two humanoid systems. Two updates per stream add 62 recoveries over 192 withheld perturbations, and lose none of the base controller's successes. We then price that guarantee. Removing the constraint recovers 33 more conditions but stops eight protected ones from completing at all, and excluding only what admission proves necessary recovers none of that cost.
