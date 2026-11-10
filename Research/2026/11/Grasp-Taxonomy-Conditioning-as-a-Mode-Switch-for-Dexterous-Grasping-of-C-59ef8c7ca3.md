---
title: "Grasp-Taxonomy Conditioning as a Mode Switch for Dexterous Grasping of Climbing Holds"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12017"
tags: ["BetaGrasp", "抓取分类", "扩散策略"]
---

# Grasp-Taxonomy Conditioning as a Mode Switch for Dexterous Grasping of Climbing Holds

以抓握类型标签作为模式开关，使机械手抓取攀岩点滑脱率从44%降至10%。

[阅读原文](https://arxiv.org/abs/2611.12017)

## 内容

arXiv:2611.12017v1 Announce Type: cross
Abstract: Dexterous grasping in robotics relies on distinct hand configurations depending on object geometry. We introduce BetaGrasp, a 3D diffusion policy that conditions a DP3-style point-cloud policy on a four-class grasp label (crimp, sloper, pinch, and jug), running on a Franka arm with a 16-DoF LEAP hand. We also introduce a climbing-hold benchmark: a spring testbed whose ratchet gives a slip-force reading in newtons. In our analysis the policy's point-cloud encoder did not separate the four holds, so the scan alone gave it little to choose a grasp from. Without the label (a DP3-style baseline), simulated rollouts from the robot's reset pose all end in a jug grasp, whatever the hold (25% correct grasp type, versus 94% for BetaGrasp). The label works as a switch for which grasp the policy performs. On 80 paired hardware trials, BetaGrasp raises average slip force from 9.6 N to 14.3 N, and grasps slipping fully off the hold drop from 44% of trials to 10%.
