---
title: "SceneRig: An Agentic System for Simulation-Ready 3D Scene Reconstruction from Single Images"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28585"
tags: ["SceneRig", "3D场景重建", "仿真就绪"]
---

# SceneRig: An Agentic System for Simulation-Ready 3D Scene Reconstruction from Single Images

提出智能体系统SceneRig，从单张图像重建可编辑且物理稳定的仿真就绪3D场景，通过物理仿真器中的编辑-验证循环改善实例分割、外观与位姿，并更好预测真机策略结果。

[阅读原文](https://arxiv.org/abs/2610.28585)

## 内容

arXiv:2610.28585v1 Announce Type: cross
Abstract: Simulation is a powerful tool for robotics, but building diverse, simulation-ready scenes at scale remains difficult. Reconstructing scenes from single images is a promising alternative, but visual similarity alone is insufficient: objects must also be recovered, accurately placed, and physically grounded. Existing methods that rely on post-hoc physics settling often misplace objects, producing scenes that look correct but behave poorly under manipulation. We present SceneRig, an agentic system that turns a single image into an editable, simulation-ready scene. SceneRig combines geometric, visual, and physical tools to reconstruct a faithful 3D scene. An agent then performs edit-and-validate loops inside a physics simulator to achieve physical stability. Across diverse inputs, SceneRig improves instance segmentation, object-centric appearance, and 3D placement while keeping the reconstructed scenes physically stable. Furthermore, SceneRig is effective for downstream robotics: its scenes predict real-robot policy outcomes more accurately than the baseline method and more reliably support replay of recorded manipulations without trajectory adaptation.
