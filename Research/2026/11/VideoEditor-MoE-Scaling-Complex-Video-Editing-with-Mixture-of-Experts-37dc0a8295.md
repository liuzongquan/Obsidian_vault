---
title: "VideoEditor-MoE: Scaling Complex Video Editing with Mixture of Experts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.03043"
tags: ["VideoEditor-MoE", "MoE-Attention", "视频编辑"]
---

# VideoEditor-MoE: Scaling Complex Video Editing with Mixture of Experts

首个开源视频编辑MoE框架，含路由KV专家的MoE-Attention，扩至14B/56B、每token激活约8B。

[阅读原文](https://arxiv.org/abs/2611.03043)

## 内容

arXiv:2611.03043v4 Announce Type: replace-cross
Abstract: Complex video editing requires understanding complex instructions while jointly fulfilling multiple editing requests. Meeting these demands through dense model scaling substantially increases computational cost. We introduce VideoEditor-MoE, the first open-source mixture-of-experts framework for video editing. Beyond sparse MLP-MoE layers, MoE-Attention expands attention capacity through routed key--value experts while preserving global interactions among video tokens. Initialized from a 5B video editing model, VideoEditor-MoE scales to 14B and 56B parameters, with approximately 8B parameters activated per token in both variants. Comparisons with existing methods and two complementary baselines, Explicit-MoE and MLP-MoE, assess its benefits over explicit expert guidance and MLP-only expert architectures. Further analyses demonstrate that all experts remain active and reveal that learned routing responds more strongly to sample content and diffusion noise levels than to human-defined editing categories. Spatial analysis further indicates sensitivity to object-level semantic features. We also identify decoupled weight decay as a strategy for stabilizing expert scaling.
