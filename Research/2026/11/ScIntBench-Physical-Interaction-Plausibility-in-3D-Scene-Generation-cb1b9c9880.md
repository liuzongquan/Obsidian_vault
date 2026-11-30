---
title: "ScIntBench: Physical Interaction Plausibility in 3D Scene Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.37326"
tags: ["ScIntBench", "3D场景生成", "交互评测"]
---

# ScIntBench: Physical Interaction Plausibility in 3D Scene Generation

提出评估3D室内场景交互就绪度的基准ScIntBench，发现14个方法中7个无法支持任何规定交互。

[阅读原文](https://arxiv.org/abs/2610.37326)

## 内容

arXiv:2610.37326v2 Announce Type: replace
Abstract: Text-conditioned 3D indoor scene generation is increasingly shifting toward simulation-ready, interactive environments. However, existing evaluations mainly focus on semantic fidelity and physical validity at rest, and do not sufficiently assess interaction-time physical plausibility. We introduce ScIntBench, a unified benchmark to evaluate interaction readiness through standardized physical interactions. ScIntBench consists of 50 prompts (10 room types with 5 prompts each) and metrics that measure 7 interaction categories (e.g., open, close, push, pick, place, stack). We propose new metrics to evaluate interaction success, capability and progress, post-interaction violations, and dynamic plausibility, which complement multi-view semantic and static physical evaluation. Using ScIntBench we evaluate 14 scene generation methods, analyzing a total of 8,176 generated scene-interaction instances. These extensive experiments reveal that strong semantic and static physical performance do not necessarily translate into interaction readiness: 7 of the 14 evaluated methods cannot support any prescribed interaction. These findings identify two fundamental challenges in generating interaction-ready scenes: providing the necessary physical interaction capabilities and ensuring reliable physical behavior under active manipulation. To address these challenges, we further propose an interaction-aware coding-agent method that leverages physical interaction feedback to iteratively improve generated scenes, achieving greater interaction success and physical reliability.
