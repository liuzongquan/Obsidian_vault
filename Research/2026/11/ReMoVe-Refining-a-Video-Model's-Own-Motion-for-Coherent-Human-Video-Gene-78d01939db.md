---
title: "ReMoVe: Refining a Video Model's Own Motion for Coherent Human Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18666"
tags: ["ReMoVe", "人体视频生成", "运动细化"]
---

# ReMoVe: Refining a Video Model's Own Motion for Coherent Human Video Generation

提出ReMoVe把视频模型粗输出当运动假设，重建并细化为网格与深度条件，提升人体结构稳定性与相机控制。

[阅读原文](https://arxiv.org/abs/2611.18666)

## 内容

arXiv:2611.18666v1 Announce Type: new
Abstract: Video generation models have become increasingly capable of synthesizing realistic human motion, yet they often lose track of the very structure that makes the motion plausible. As generated human motion becomes more complex, videos can suffer from progressive body deformation and appearance drift across frames. Existing motion-controlled methods use explicit representations to stabilize generation, but typically rely on pre-defined motion sequences as references. This raises a fundamental question: if the base generator already produces a usable coarse motion, why replace it with an external one? ReMoVe answers this question by treating the coarse output as a motion hypothesis rather than a final result. ReMoVe recovers and refines the underlying motion, then renders the refined motion as 3D mesh and transfers facial appearance onto it, thereby improving motion accuracy and identity consistency. We further derive depth from the same 3D scene and camera trajectory to impose scene-level spatial consistency beyond the mesh. By jointly conditioning video generation models on mesh and depth, ReMoVe synthesizes high-quality motion videos with controllable camera trajectories and enhanced spatio-temporal consistency. Extensive experiments demonstrate that ReMoVe improves human structural stability, appearance consistency, temporal coherence, and motion-following fidelity, while retaining the base generator's motion prior and offering accurate camera control.
