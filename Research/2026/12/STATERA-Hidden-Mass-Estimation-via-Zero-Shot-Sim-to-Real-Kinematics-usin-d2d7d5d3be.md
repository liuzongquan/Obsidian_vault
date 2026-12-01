---
title: "STATERA: Hidden Mass Estimation via Zero-Shot Sim-to-Real Kinematics using Frozen Temporal Tubelets"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.00003"
tags: ["STATERA", "V-JEPA", "质心估计"]
---

# STATERA: Hidden Mass Estimation via Zero-Shot Sim-to-Real Kinematics using Frozen Temporal Tubelets

提出STATERA用冻结视频骨干加轻量时序混合器从单目视频估计隐藏质心，零样本sim-to-real空间误差13.44%。

[阅读原文](https://arxiv.org/abs/2610.00003)

## 内容

arXiv:2610.00003v2 Announce Type: replace-cross
Abstract: Vision models pretrained for static images often struggle to infer hidden physical properties from motion. We study center-of-mass (CoM) localization for opaque, asymmetric rigid bodies from short monocular videos. Because the true mass is hidden and the object's surface undergoes self-occlusion as it tumbles, standard surface tracking faces significant challenges. We propose STATERA, an architecture that adapts a pretrained video backbone (V-JEPA) with a lightweight temporal mixer to predict the hidden CoM. To support this, we introduce the HiddenMass Benchmark, comprising 50K simulated trajectories and a physically calibrated real-world test set. In zero-shot sim-to-real transfer, we observe a revealing divergence in how models handle physical uncertainty. While we initially hypothesized that strictly enforcing the exact rotational phase of the hidden mass (Crescent target) would yield the best physical reasoning, empirical results show this causes the network to overcommit, leading to spatial overshoots. Instead, our phase-agnostic model (STATERA-50K-Sigma) emerges as the most robust approach. By outputting a well-calibrated probability mass that handles monocular ambiguity, it achieves the lowest spatial error (13.44%) and the highest directional phase similarity (38.15%). These results suggest that largely frozen temporal representations can help separate Newtonian dynamics from visual geometry. To support reproducibility, the benchmark dataset, model weights, and code are provided via our public repository.
