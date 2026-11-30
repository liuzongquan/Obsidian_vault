---
title: "FoLA: Latent Forethought Guides Unified Image Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36426"
tags: ["FoLA", "图像生成", "潜在前思"]
---

# FoLA: Latent Forethought Guides Unified Image Generation

FoLA将提示检查表效果内化为潜在引导，联合优化策略与生成LoRA，在四个文生图基准超过BAGEL。

[阅读原文](https://arxiv.org/abs/2611.36426)

## 内容

arXiv:2611.36426v1 Announce Type: new
Abstract: Unified multimodal models can identify visual requirements in a prompt that their generators still miss. A prompt-derived checklist can help by making those requirements explicit before denoising. However, this guidance must be decoded as additional text for every prompt, and matching the checklist's text representation with latent tokens does not transfer its effect. We introduce FoLA (Forethought with Latent Actions) to internalize the checklist's effect on the generator as latent guidance. At each sampled state on the student's denoising trajectory, a fixed teacher predicts velocities from the prompt alone and from the same prompt with the checklist appended. We use the difference between these predictions to amplify the checklist's effect in a training target for jointly optimizing the latent policy and the student's generation LoRA. At inference, the policy writes latent tokens once from the prompt before denoising, and the generator uses the same latent context throughout a single generation pass. Under matched evaluation, joint FoLA improves over both the released BAGEL weights and the FoLA-SFT initialization on all four benchmarks. Relative to BAGEL, FoLA gains 8.96 points on GenEval, 9.15 on GenEval 2, 2.51 on DPG-Bench, and 4.01 on T2I-CompBench++. Among failures that BAGEL's own understanding branch can detect, FoLA fixes 39%, versus 26% for explicit checklists.
