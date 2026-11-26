---
title: "STEREOFLOW: Progressive Stereo Matching with StereoDiT and Transition Flow Matching"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.19986"
tags: ["StereoFlow", "立体匹配", "流匹配"]
---

# STEREOFLOW: Progressive Stereo Matching with StereoDiT and Transition Flow Matching

将立体匹配重构为确定性回归加生成式分布建模，提出StereoDiT与Transition Flow Matching，在多个基准取得SOTA。

[阅读原文](https://arxiv.org/abs/2607.19986)

## 内容

arXiv:2607.19986v2 Announce Type: replace
Abstract: Stereo matching is a fundamental task in 3D reconstruction. Despite remarkable advances, the prevailing paradigms formulate stereo matching as a deterministic regression problem, collapsing the multimodal distribution modeling into a single-point estimation. This formulation suffers from a regression-to-mean bias, frequently struggling with ambiguous regions. In contrast, we introduce a prior-guided generative framework that integrates deterministic matching regression and generative distribution modeling within a complementary formulation. Built upon this formulation, we introduce StereoFlow through three key components: (i) a two-stage progressive cascade matching network that progressively produces multi-resolution stereo conditions with complementary matching cues; (ii) a pixel diffusion transformer (termed StereoDiT) with a frequency-decoupled architecture for modeling correspondence ambiguity; (iii) a few-step flow matching objective (termed Transition Flow Matching) for efficient optimization. In summary, \textsc{\textbf{StereoFlow}} achieves strong geometric consistency and rich fine-grained details in ill-posed, discontinuous regions and under zero-shot generalization. Extensive experiments demonstrate that the proposed StereoFlow establishes multiple state-of-the-art results across benchmarks, including Scene Flow, KITTI, ETH3D, and Middlebury.
