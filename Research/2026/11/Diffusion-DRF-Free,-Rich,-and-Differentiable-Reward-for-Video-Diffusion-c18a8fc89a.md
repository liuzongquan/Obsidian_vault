---
title: "Diffusion-DRF: Free, Rich, and Differentiable Reward for Video Diffusion Fine-Tuning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.04153"
tags: ["Diffusion-DRF", "视频扩散", "VLM奖励"]
---

# Diffusion-DRF: Free, Rich, and Differentiable Reward for Video Diffusion Fine-Tuning

用冻结VLM作可微多维奖励微调视频扩散，VBench-2.0超Flow-GRPO 4.74%。

[阅读原文](https://arxiv.org/abs/2601.04153)

## 内容

arXiv:2601.04153v3 Announce Type: replace
Abstract: Video diffusion alignment has been heavily relied on scalar rewards. These rewards are typically derived from learned reward models in human preference datasets, requiring additional training and extensive collection. Moreover, scalar rewards provide coarse, global supervision, offering limited prompt-generation mismatch credit assignment and making models prone to reward exploitation and unstable optimization. We propose Diffusion-DRF, a free, rich, and differentiable reward framework for video diffusion fine-tuning. Diffusion-DRF employs a frozen, off-the-shelf Vision-Language Model (VLM) as the critic, eliminating the need for reward model training. Instead of relying on a single scalar reward, it decomposes each user prompt into multi-dimensional questions with freeform dense VQA explanation queries, yielding information-rich feedback. By direct differentiable optimization over this rich feedback, Diffusion-DRF achieves stable reward-based tuning without preference datasets collection. Diffusion-DRF achieves significant gains both quantitatively and qualitatively, outperforming state-of-the-art Flow-GRPO by 4.74% in overall performance on unseen VBench-2.0.
