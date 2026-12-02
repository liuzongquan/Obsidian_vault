---
title: "Hierarchical Variational Policies for Reward-Guided Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.21661"
tags: ["分层变分", "奖励引导", "扩散采样"]
---

# Hierarchical Variational Policies for Reward-Guided Diffusion

将奖励引导扩散的测试时适配建模为分层变分策略，实现少步采样且4倍超分推理快5倍以上。

[阅读原文](https://arxiv.org/abs/2605.21661)

## 内容

arXiv:2605.21661v2 Announce Type: replace-cross
Abstract: Adapting pretrained diffusion models to downstream objectives such as inverse problems often requires expensive test-time guidance or optimization. We propose a principled framework for generating high-quality reward-aligned samples at substantially reduced inference cost. Our approach formulates test-time adaptation as a hierarchical variational model, where control is amortized into a lightweight yet expressive stochastic policy. This formulation naturally supports few-step diffusion sampling: large step sizes enable fast inference, while the learned policy maintains sample quality by providing structured per-step control. The resulting fully amortized sampler achieves a strong quality-speed tradeoff, matching or exceeding recent test-time scaling baselines while requiring significantly less compute. For example, on $4\times$ super-resolution, our method achieves better perceptual quality with more than $5\times$ faster inference compared to the best-performing baseline. We further extend our approach to a semi-amortized regime that combines cheap amortized proposals with limited test-time optimization, achieving state-of-the-art perceptual quality across several challenging inverse problems. Code and model checkpoints will be made available at https://github.com/mandt-lab/hvp.
