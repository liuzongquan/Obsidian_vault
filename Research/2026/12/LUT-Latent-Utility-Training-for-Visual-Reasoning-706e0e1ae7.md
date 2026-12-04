---
title: "LUT: Latent Utility Training for Visual Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.00743"
tags: ["LUT", "隐式视觉推理", "VQA监督"]
---

# LUT: Latent Utility Training for Visual Reasoning

提出LUT隐式效用训练框架，用标准VQA数据在轨迹与步骤两级引导隐式蒸馏与策略优化。

[阅读原文](https://arxiv.org/abs/2608.00743)

## 内容

arXiv:2608.00743v2 Announce Type: replace
Abstract: Latent visual reasoning methods have shown promise in improving performance on perception-intensive tasks. Existing latent visual reasoning methods often rely on additional intermediate supervision, while a few recent studies have begun to explore learning latent representations using only final-answer supervision. However, such coarse-grained supervision does not directly specify which latent trajectories should be prioritized for distillation or how optimization signals should be allocated across latent steps. To address these challenges, we propose LUT, a latent utility training framework that uses only standard VQA-format data to guide latent distillation and policy optimization at two levels. At the trajectory level, Utility-Aware Latent Distillation SFT induces teacher latent trajectories, ranks and filters them using relative answer-likelihood gain, and distills the selected trajectories through curriculum learning. At the step level, Latent Attribution Policy Optimization leverages answer-to-latent attention to estimate step relevance and assign differentiated weights to latent policy updates. Experiments on perception-intensive visual reasoning benchmarks demonstrate strong performance among latent-only reasoning methods and competitive results against latent-text interleaved methods, without requiring additional intermediate annotations.
