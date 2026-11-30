---
title: "RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37700"
tags: ["RoboHome", "全家居仿真", "长程操作"]
---

# RoboHome: Whole-Home Simulation Scene and Data Generation for Embodied Long-Horizon Loco-Manipulation

提出全家居仿真场景与数据生成框架RoboHome，20个真实户型中91.7%成功建场，G1数据生成通过率87.3%。

[阅读原文](https://arxiv.org/abs/2611.37700)

## 内容

arXiv:2611.37700v1 Announce Type: cross
Abstract: Embodied AI is moving toward long-horizon loco-manipulation and large-scale pretraining, yet such data are costly to collect on real robots, which calls for generating whole-home scenes and trajectories automatically in simulation. We present RoboHome, a whole-home simulation scene and data generation framework for embodied long-horizon loco-manipulation. Scene generation is constrained by robot loco-manipulation affordance: on real floorplans, it performs floorplan selection, room pre-layout, and joint asset-pose search, keeping assets at their original dimensions and checking robot traversal from the entrance. For data generation, a coding agent specifies the task goals and writes each task as a program, with generated videos providing human-like motion references; simulation ground truth, state rollback, and deterministic replay yield dynamically feasible long-horizon trajectories without human demonstrations. Over 60 generation attempts on 20 real floorplans, RoboHome saves a scene in 91.7% of the attempts, 28.3 and 43.3 percentage points more than Holodeck and EmbodiedGen V2; its functional completeness and layout plausibility exceed the strongest baseline by 23.9 and 22.8 points, with a collision object rate of only 0.2%. We generate data for six long-horizon tasks on the Unitree G1, the RoboParty RP1, and the wheeled dual-arm Luna. On G1, the average generation pass rate is 87.3%, authoring the expert programs costs about $70 of API fees per hour of generated data, and the generated trajectories are validated effective across multiple policy models.
