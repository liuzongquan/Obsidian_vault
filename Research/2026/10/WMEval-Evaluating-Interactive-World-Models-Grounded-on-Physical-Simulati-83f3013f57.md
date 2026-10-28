---
title: "WMEval: Evaluating Interactive World Models Grounded on Physical Simulations"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33894"
tags: ["WMEval", "世界模型评测", "物理仿真"]
---

# WMEval: Evaluating Interactive World Models Grounded on Physical Simulations

提出基于Unity物理仿真的交互式世界模型基准WMEval，覆盖9个场景，从物理因果层面评测动作可控性等维度。

[阅读原文](https://arxiv.org/abs/2610.33894)

## 内容

arXiv:2610.33894v2 Announce Type: replace
Abstract: Interactive world models hold immense potential for high-stakes applications in robotics, game engines, and immersive digital twins, yet existing benchmarks primarily focus on perceptual similarity rather than the physical-causal coherence essential for real-world utility. We introduce WMEval, a comprehensive benchmark that evaluates interactive world models against Unity-based physical simulations. By leveraging Unity as a high-fidelity ground-truth oracle, we shift evaluation beyond perceptual visual assessment toward the objective state-based verification required for downstream applications. Spanning 9 diverse scenes, WMEval assesses action controllability, scene and character consistency, prompt adherence, kinematics, fluid mechanics, physical causality, and lighting. By executing matched action sequences in both the simulator and the world model, WMEval enables evaluation at both the perceptual level and the physical-causal level, using simulator-derived states as reference. Experiments on state-of-the-art models reveal significant room for improvement in dimensions that remain hidden by standard perceptual metrics but are vital for real-world deployments. Our code is available at: https://github.com/hao-ai-lab/WMEval.
