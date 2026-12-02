---
title: "DreamPulse: Multi-Rate RGB-Event Sensing for World Action Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01440"
tags: ["DreamPulse", "世界动作模型", "RGB事件"]
---

# DreamPulse: Multi-Rate RGB-Event Sensing for World Action Models

提出DreamPulse慢快事件残差世界动作模型，仅推理用RGB；训练更新耗时降81%，LIBERO-Plus整体成功率79.6%。

[阅读原文](https://arxiv.org/abs/2612.01440)

## 内容

arXiv:2612.01440v1 Announce Type: new
Abstract: Event sensing encodes local brightness changes with fine temporal structure, complementing the appearance and semantic context of RGB images. Yet exploiting this complementary signal for robot manipulation without requiring an event camera at deployment remains challenging. We introduce DreamPulse, a slow--fast event-residual world action model that learns multi-rate dynamics from RGB keyframes and event supervision while retaining RGB-only visual input at inference. A 1.77M-parameter event encoder--decoder compresses polarity-separated temporal windows into intermediate dynamics targets, replacing dense intermediate RGB prediction while preserving the action sampling rate. In the Event Residual Dynamics module, a shared causal diffusion transformer jointly models event residuals, actions, and a terminal RGB state. During training, EventBridge aligns a summary of each chunk's predicted residuals with the difference between its final and initial RGB features. At deployment, PulseRollout jointly denoises event and action latents without rendering future images. Compared with DreamZero on H20 GPUs, DreamPulse reduces the time per early training update by 81% and latency per 24-action chunk by 64%. On LIBERO-Plus, DreamPulse achieves 84.6% success under lighting changes and 79.6% overall. Under normal lighting, DreamPulse completes the physical pick-and-place task in all 20 trials.
