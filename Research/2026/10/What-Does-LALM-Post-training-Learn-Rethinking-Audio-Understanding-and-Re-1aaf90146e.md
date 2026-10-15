---
title: "What Does LALM Post-training Learn? Rethinking Audio Understanding and Reasoning Capabilities"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19476"
tags: ["音频语言模型", "后训练", "评测"]
---

# What Does LALM Post-training Learn? Rethinking Audio Understanding and Reasoning Capabilities

控制实验发现LALM后训练带来的提升多来自对特定问题格式的适应，去除有效音频或改变格式后增益大多消失。

[阅读原文](https://arxiv.org/abs/2610.19476)

## 内容

arXiv:2610.19476v1 Announce Type: cross
Abstract: Post-training often improves the performance of large audio-language models on audio understanding and reasoning benchmarks. However, these improvements may reflect adaptation to specific question formats, such as multiple-choice questions, rather than genuine advances in audio understanding and reasoning capabilities. To investigate what LALMs actually learn from post-training, we conduct controlled experiments that disentangle improvements in audio understanding from adaptation to specific question formats. Across different models and post-training methods, we find that much of the reported improvement persists even without informative audio, but largely disappears when the question format changes. These findings suggest that post-training often teaches models to exploit task-specific textual cues and answer patterns rather than developing generalizable audio understanding and reasoning capabilities.
