---
title: "Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41729"
tags: ["NavCWM", "代码世界模型", "语义导航"]
---

# Navigation Code World Model: Decoupling Semantic Path Planning from Visual Rendering

论文提出 NavCWM，用可执行 3D 场景代码解耦语义路径规划与视觉渲染，Target-Bench 加权得分由 0.277 提升至 0.503。

[阅读原文](https://arxiv.org/abs/2611.41729)

## 内容

arXiv:2611.41729v3 Announce Type: replace-cross
Abstract: Embodied navigation requires grounded spatial reasoning to reach semantic goals, motivating world models that simulate future observations for planning. Yet current video world models often couple spatial state with visual appearance in pixel or latent rollouts, where mode collapse and limited cross-domain generalization remain persistent challenges. We introduce Navigation Code World Model (NavCWM), a training-free framework that decouples semantic path planning from visual rendering through executable 3D scene code. Given causal egocentric observations and a language instruction, its front end synthesizes, visually refines, and verifies a metric scene program against observed views before planning a collision-free path toward the instructed target. This front end drives two interchangeable back ends: frozen video generators steered by untextured 3D proxies and 3D Gaussian Splatting (3DGS) for direct novel-view synthesis. On Target-Bench, NavCWM lifts frozen MiniMax-H3 from 0.277 to 0.503 in weighted overall (WO) score, leading all zero-shot baselines and surpassing the fine-tuned reference (0.478 WO). The same scene code and proxies transfer zero-shot to SolarRenderer (0.496 WO) and EdenLive (0.494 WO). Proxy ablations trace these gains to complete untextured 3D geometry rather than sparse landmarks, single-plane motion, or colored meshes. In real-world indoor and outdoor 3DGS scans, executable spatial memory outperforms episodic memory in long-horizon arrival and enables instruction-driven data generation. To our knowledge, NavCWM is the first code world model for navigation, pointing toward interpretable, verifiable, and renderer-agnostic world representations for mobile robots.
