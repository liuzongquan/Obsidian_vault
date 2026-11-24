---
title: "Tri-DNO: Trilateral Diffusion Noise Optimization for 3D Human Object Interaction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30607"
tags: ["Tri-DNO", "人-物交互", "扩散噪声优化"]
---

# Tri-DNO: Trilateral Diffusion Noise Optimization for 3D Human Object Interaction

提出Tri-DNO扩散噪声优化，在不重训HOI生成模型下改善手物接触并减少穿插。

[阅读原文](https://arxiv.org/abs/2611.30607)

## 内容

arXiv:2611.30607v1 Announce Type: new
Abstract: Generating realistic 3D human object interactions (HOI) is essential for applications, such as augmented or virtual reality (AR/VR) or character animation of interactive entertainment. A particular challenge lies in the faithful generation of hand grasps in human object interaction scenes, where even minor geometric inconsistencies, such as insufficient contact or interpenetration, can significantly compromise realism. While diffusion-based generative models have shown promising results in HOI synthesis, ensuring physically plausible hand-object interactions remains challenging.
We present Tri-DNO, a diffusion noise optimization strategy to sample from a pretrained multimodal HOI diffusion model, improving hand-object contact. Rather than modifying or retraining the generative model, our approach iteratively optimizes the initial noise of the diffusion generator, thereby generating firm hand object contact, while mitigating penetration and keeping the hand position realistic. Experiments on the GRAB dataset demonstrate improvements over the baseline in grasp quality without additional model training or increased computational cost compared to existing methods. We further demonstrate the applicability of our approach to practical media production scenarios.
