---
title: "NeoWorld-3: From Pixels to Code-Defined Physical Worlds"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.27690"
tags: ["NeoWorld-3", "物理世界生成", "真实机器人"]
---

# NeoWorld-3: From Pixels to Code-Defined Physical Worlds

提出融合可编辑重建与物理在环优化的框架，将视觉观测转为可执行物理世界，真机零样本成功率由12.5%升至52.5%。

[阅读原文](https://arxiv.org/abs/2610.27690)

## 内容

arXiv:2610.27690v2 Announce Type: replace
Abstract: Existing 3D reconstruction prioritizes visual fidelity over physical interactivity, whereas cutting-edge MLLMs can synthesize geometry programs via tools like Blender yet lack effective physical validation. Unlike prior coding agents, \*\*NeoWorld-3\*\* integrates editable scene reconstruction, physics-in-the-loop optimization, and embodied validation within a unified framework, transforming visual observations into executable physical worlds. We make two technical contributions. First, we introduce a structured, editable scene representation based on a hierarchical scene program tree, enabling planner-guided decomposition and parallel reconstruction of composed scenes and articulated objects. Second, we develop \*\*NeoSDK\*\*, a physics-in-the-loop optimization workflow that couples parallel GPU fitting of program parameters and object poses with automated geometric and physical repair. NeoWorld-3 surpasses coding-agent baselines on object geometry benchmarks, raises scene-level DINOv3 similarity on RoboCasa365 from $0.785$ to $0.863$, and boosts \*\*zero-shot real-robot success\*\* on multiple manipulation tasks from $12.5\%$ to $52.5\%$. We also release \*\*NeoWorld-10K\*\*, comprising $10$K articulated assets across $912$ categories and $19$ domains.
