---
title: "FrameForge: Harnessing Priors of Video Foundation Models for Unified Image Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36545"
tags: ["FrameForge", "视频基础模型", "图像生成"]
---

# FrameForge: Harnessing Priors of Video Foundation Models for Unified Image Generation

提出FrameForge利用视频基础模型的时间关系先验，通过MoTE与CoTR实现统一条件图像生成，在DreamBench等基准优于对比方法。

[阅读原文](https://arxiv.org/abs/2610.36545)

## 内容

arXiv:2610.36545v1 Announce Type: cross
Abstract: Unified conditional image generation requires a single model to preserve different aspects of a visual input while producing a target image that follows textual guidance. Pretrained video models provide a promising foundation by encoding visual transformations across time, yet existing approaches typically assign the condition and target to fixed temporal positions. We observe that condition-target relationships vary substantially across generation tasks, while video models naturally encode visual transformations at different temporal scales. This motivates us to model conditional generation through input-adaptive virtual temporal relations. We propose FrameForge, which captures two complementary aspects of such relations. Mixture of Temporal Experts (MoTE) models how far the target lies from the condition by dynamically selecting temporal RoPE experts with different virtual intervals. Chain of Temporal Reasoning (CoTR) models how the condition is transformed into the target through a latent intermediate state, with a reasoning-bottleneck attention mask encouraging information propagation through this pathway. Experiments on DreamBench, COCO2017, and GEdit-Bench show that FrameForge achieves superior performance in subject-driven generation, canny-to-image generation, and image editing among the compared methods.
