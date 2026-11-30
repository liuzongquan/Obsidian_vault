---
title: "Multiple Hypothesis Flow Estimation for Video Frame Interpolation under Matching Ambiguity"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.07120"
tags: ["视频插帧", "多假设光流", "匹配歧义"]
---

# Multiple Hypothesis Flow Estimation for Video Frame Interpolation under Matching Ambiguity

提出保留Top-K候选的多假设光流估计框架，缓解歧义区域插帧的重影与结构失真。

[阅读原文](https://arxiv.org/abs/2608.07120)

## 内容

arXiv:2608.07120v2 Announce Type: replace
Abstract: Many flow-based video frame interpolation (VFI) methods synthesize an intermediate frame by estimating optical flow fields, warping the two input frames, and blending the warped observations. These latent flow fields are typically learned through image-level reconstruction supervision without direct flow annotations. In ambiguous regions containing repetitive or stochastic textures, rotating symmetric structures, or fast motion with blur, the matching evidence for a single query may contain multiple comparable and spatially separated peaks. Although the ground-truth intermediate frame provides indirect supervision, it may not uniquely identify the latent correspondence in ambiguous regions.When several locations provide multiple plausible matches, a single-flow estimator can retain only one displacement and discard the remaining candidates. If the selected match is incorrect or inconsistent with those of neighboring pixels, warping samples content from mismatched locations, producing ghosting, structural distortion, or blur.To address this limitation, we propose a multiple hypothesis flow estimation framework that preserves top-K candidate correspondences and selects one per location through a reliability-guided router. Each hypothesis is initialized from a coarse matching anchor and refined separately through anchor-centered local attention. Frame synthesis is thus conditioned on one selected flow-appearance hypothesis rather than a soft combination of candidate motions.Experiments on the proposed MA-HD benchmark and public VFI benchmarks show that our method achieves the best LPIPS and DISTS among the compared methods.
