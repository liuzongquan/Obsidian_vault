---
title: "Learning via Self-Consistency for Diffusion-based Video Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.36826"
tags: ["自一致性微调", "视频扩散", "指代分割"]
---

# Learning via Self-Consistency for Diffusion-based Video Reasoning

提出SC-FT与SC-RL，将自一致性作为内在学习信号，视觉搜索准确率从48.4%提升至99.1%。

[阅读原文](https://arxiv.org/abs/2609.36826)

## 内容

arXiv:2609.36826v2 Announce Type: replace
Abstract: While video diffusion models have demonstrated emerging zero-shot capability for visual reasoning and perception tasks, their stochastic generations often produce inconsistent predictions for tasks requiring reliable, structured outputs. Prior work has shown that self-consistency across stochastic video generations can improve diffusion-based reasoning at test time. We systematically extend the test-time method to structured prediction problems such as referring segmentation. However, test time scaling via self-consistency requires multiple rollouts and incurs much more latency. We propose self-consistency as an intrinsic learning signal for post-training video diffusion models without ground truth annotations or external verifiers. Specifically, our proposed Self-Consistency Fine-Tuning (SC-FT) distills consensus predictions into the video generation model, while subsequent Self-Consistency Reinforcement Learning (SC-RL) rewards generations according to their agreement with the consensus. The resulting model effectively internalizes the benefit of multi-sample consensus and requires only a single generation at inference time, while substantially outperforming the original model. To further reduce inference overhead, we read out predictions early in the denoising trajectory, preserving consensus quality while cutting inference time per rollout by 52%. For visual search, our method raises task accuracy from 48.4% for a single generation to 99.1%. For maze solving across three layout sizes, SC-FT and SC-RL improve single generation strict validity from 59.1% to 66.1% and 95.6% with the same inference latency. Also, for referring segmentation, SC-RL raises single-generation gIoU from 0.402 to 0.582, beyond SC-FT 0.473.
