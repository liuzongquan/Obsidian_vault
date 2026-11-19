---
title: "PRISM: Profiling and Representation of Individual Stereotypical Motion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23646"
tags: ["PRISM", "重复运动", "光流"]
---

# PRISM: Profiling and Representation of Individual Stereotypical Motion

提出基于跟踪掩码与稠密光流的重复运动表征PRISM，用于刻画个体化运动特征。

[阅读原文](https://arxiv.org/abs/2611.23646)

## 内容

arXiv:2611.23646v1 Announce Type: new
Abstract: An anatomical pose provides interpretable joint structure, but no fixed set of physical landmarks can fully specify a person's movement. We introduce PRISM, a complementary representation that characterizes repetitive movement using tracked masks and dense optical flow. Torso-relative flow measures intensity, frame-wise mask variation measures spatial extent, signed-flow recurrence estimates frequency, and persistent sliding-window geometry describes the rhythmicity of the movement. Across 1,890 synthetic conditions, the measurements recover controlled speed, amplitude, and frequency while exposing observation limits. An idealized hand-motion experiment demonstrates variation omitted by identical exact COCO-17 trajectories; controlled corruption experiments separately examine measurement sensitivity. Audits of two pose methods on the same data cohort and 36,930 external skeleton clips document incomplete observation and dependence on processing choices. In 1,404 annotated complex stereotypical motor movement bouts from six autistic participants, total flow converges with pose motion, while matched-coordinate examples and repeated-session profiles show differences in intensity, extent, frequency, and rhythmicity within behavior labels. A separate VLM comparison evaluates quantitative frequency estimation, and a profile-conditioned decoder links the measurements to illustrative skeletal movements. PRISM connects numerical profiles to visible examples, providing an interpretable way to compare how the same behavior is expressed beyond its label or event count.
