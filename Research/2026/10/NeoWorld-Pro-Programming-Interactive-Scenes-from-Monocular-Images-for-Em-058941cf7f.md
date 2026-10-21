---
title: "NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.24212"
tags: ["NeoWorld-Pro", "单目重建", "具身仿真"]
---

# NeoWorld-Pro: Programming Interactive Scenes from Monocular Images for Embodied Simulation

提出NeoWorld-Pro，借助MLLM把单张图像转为可执行程序生成带关节与物理属性的交互3D场景，并用物理引擎闭环校验优化。

[阅读原文](https://arxiv.org/abs/2608.24212)

## 内容

arXiv:2608.24212v2 Announce Type: replace
Abstract: The advancement of Embodied AI necessitates high-quality simulation assets that faithfully mirror the real world. However, transforming raw visual observations into simulation-ready scenes remains challenging due to the lack of physical grounding and scene-level interactivity in current image-to-URDF methods. We propose NeoWorld-Pro, a framework that reformulates monocular scene reconstruction as procedural programming for interactive 3D environments. Leveraging the zero-shot reasoning and code synthesis capabilities of MLLMs, NeoWorld-Pro converts a single RGB image into executable programs specifying object geometry, articulation, and physical properties. A physics-in-the-loop mechanism then iteratively refines the generated programs by validating their execution in a physics engine, enforcing physically plausible articulations, valid object compositions and interactions, and accurate spatial relationships. Experiments show that NeoWorld-Pro outperforms open-loop and prior monocular reconstruction methods, while enabling complex downstream tasks such as stable stacking and fine-grained manipulation.
