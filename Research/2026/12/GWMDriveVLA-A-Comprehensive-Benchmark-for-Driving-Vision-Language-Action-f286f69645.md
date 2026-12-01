---
title: "GWMDriveVLA: A Comprehensive Benchmark for Driving Vision-Language-Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40897"
tags: ["GWMDriveVLA", "驾驶VLA", "鲁棒性"]
---

# GWMDriveVLA: A Comprehensive Benchmark for Driving Vision-Language-Action Models

提出GWMDriveVLA驾驶VLA统一基准与损坏评估，并给出鲁棒基线DriveBase+。

[阅读原文](https://arxiv.org/abs/2611.40897)

## 内容

arXiv:2611.40897v1 Announce Type: new
Abstract: Vision-language-action (VLA) models have emerged as a promising paradigm for autonomous driving, bringing the world knowledge and reasoning of large vision-language models to safety-critical trajectory planning, yet their reliability when cameras blur, darken, or compress remains poorly understood. It is unclear which design choices yield both accuracy and robustness, as methods differ in inputs, training recipes, and evaluation code, while clean benchmark scores reveal little about performance under corruption. We introduce GWMDriveVLA, a unified codebase and benchmark for driving VLAs that natively runs ten VLA families and a world-action reference on NAVSIM, nuScenes, and Bench2Drive, reproduces their reported results, and evaluates all methods with a common image-corruption layer and protocol. Our analysis reveals that ground-truth selection of the best sampled trajectory inflates PDMS by 0.90-1.34 points, exceeding many method gaps; clean accuracy does not predict robustness; and RL improves clean scores but has method-dependent effects on robustness. These findings motivate DriveBase+, a strong, robust baseline that adapts an 8B VLM with corruption augmentation before standard GRPO. On NAVSIM navtest, DriveBase+ ranks first among all compared methods on clean inputs (91.27 PDMS) and under every primary corruption (90.78 mean PDMS), while halving the degradation of its 2B predecessor. Code is available at https://github.com/GWM-Drive-Research/GWMDriveVLA.
