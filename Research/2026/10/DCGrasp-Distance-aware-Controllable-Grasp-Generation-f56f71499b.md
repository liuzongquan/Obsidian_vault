---
title: "DCGrasp: Distance-aware Controllable Grasp Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.29924"
tags: ["DCGrasp", "抓取生成", "距离剖面"]
---

# DCGrasp: Distance-aware Controllable Grasp Generation

提出距离感知可控抓取生成框架DCGrasp，用扩散Transformer生成并优化手物接触姿态。

[阅读原文](https://arxiv.org/abs/2606.29924)

## 内容

arXiv:2606.29924v2 Announce Type: replace
Abstract: Generating 3D hand-object interactions is essential for applications in robotics, AR/VR, and synthetic data generation, where flexible controllability and strong generalization to diverse object geometries are required. However, existing methods rarely satisfy these requirements, limiting their practical applicability. We present DCGrasp, a multi-modal diffusion framework for distance-aware controllable grasp generation. DCGrasp is built on a novel grasp energy term that computes Distance Profile, a signed distance from each hand vertex to the nearest object point, coupled with distance-aware weighting, effectively capturing the semantically similar hand-object interaction in near-contact regions while remaining invariant to object and hand identity. Given various controllable signals, DCGrasp first generates a Distance Profile based on a Diffusion Transformer, together with a corresponding candidate hand pose. We then refine the candidate pose through optimization, enforcing consistency between the optimized hand pose and the generated Distance Profile in near-contact regions. Our experiments show that DCGrasp produces high-quality, geometrically plausible grasps with flexible user control, generalizing to diverse object and hand shapes and scales. Our work establishes a robust and versatile pipeline for the synthesis of controllable 3D hand-object interactions. The supplementary video with dynamic visualization is available on our project page.
