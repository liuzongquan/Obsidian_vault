---
title: "SuperDyn: Preserving Thin Structures in Superquadric Decompositions of Deforming Objects"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39972"
tags: ["SuperDyn", "超二次分解", "薄结构召回"]
---

# SuperDyn: Preserving Thin Structures in Superquadric Decompositions of Deforming Objects

SuperDyn用内部加权占用监督保留形变物体薄结构，规划成功率约95%，TSR约翻倍。

[阅读原文](https://arxiv.org/abs/2611.39972)

## 内容

arXiv:2611.39972v1 Announce Type: new
Abstract: Simulation and robot navigation around deforming objects, such as animals and humans, require collision proxies that are compact, fast to build, and faithful to thin parts like limbs and tails, which often move fastest and sweep the most free space. Learned superquadric decompositions are a fast, compact alternative to approximate convex decomposition, but they tend to miss thin parts, a failure that volumetric IoU barely registers. We show that this failure matters: most collisions of invalid planned paths occur in thin regions, which cover only a fifth of the object surface. We present SuperDyn, a general approach that adapts feed-forward superquadric decomposition networks to deforming objects without adding network components. Interior-weighted occupancy supervision makes the network cover thin parts, and region-balanced input sampling keeps them covered under test-time refinement. Decomposing a single keyframe and moving each primitive rigidly through the sequence makes the decomposition temporally consistent. To measure thin-part coverage, we also introduce Thin-Structure Recall (TSR), which predicts planning success much better than IoU. On DeformingThings4D and Objaverse, SuperDyn roughly doubles TSR relative to SuperFlex. In motion planning around deforming obstacles, it reaches about 95% success, compared with 83.7% for the best primitive-based baseline and 87.1% for rig-driven capsules, and is comparable to convex decomposition at 8--56X less storage. Applied to SuperDec, the same approach raises its planning success from 70.6% to 93.8%. We will release our code and a planning-based mini-benchmark for evaluating collision proxies of deforming obstacles.
