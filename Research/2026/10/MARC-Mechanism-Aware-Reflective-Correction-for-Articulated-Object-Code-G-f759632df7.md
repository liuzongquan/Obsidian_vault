---
title: "MARC: Mechanism-Aware Reflective Correction for Articulated Object Code Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33060"
tags: ["MARC", "铰接物体", "运动覆盖率67.8%"]
---

# MARC: Mechanism-Aware Reflective Correction for Articulated Object Code Generation

MARC在程序构建、运动求解与纠错间共享可执行运动学图，用求解器诊断定位错误连接，20物体测试上有效运动覆盖67.8%、整体成功60.0%。

[阅读原文](https://arxiv.org/abs/2610.33060)

## 内容

arXiv:2610.33060v1 Announce Type: new
Abstract: Generating an articulated object from images and text requires more than plausible parts and movable joints: the assembled mechanism must execute the intended motion. This is particularly challenging for closed-chain and coupled mechanisms, where an error in one connection can block motion or separate connected parts. We introduce MARC, Mechanism-Aware Reflective Correction, which shares an executable kinematic graph across program construction, motion solving, and correction. The graph binds physical connections to local attachment frames and represents loop closures and joint-coordinate couplings. Given prescribed driver inputs, a numerical solver computes follower motion and associates errors with specific connections and configurations. The agent uses these diagnostics to probe possible causes, revise connections or geometry, and retest the mechanism along the original motion paths. On a 20-object test set, MARC with Kimi-K3 achieves 67.8% valid motion coverage and 60.0% overall success, outperforming six baselines. Starting from the same initial candidates, correction improves these scores by 13.7 and 20.0 percentage points, respectively. Ablations further show the benefits of graph-based mechanism support and graph-guided repair. Project homepage: https://demianmusk.github.io/MARC-Home/.
