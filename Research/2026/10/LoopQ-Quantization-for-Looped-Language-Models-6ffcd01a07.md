---
title: "LoopQ: Quantization for Looped Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.16343"
tags: ["LoopQ", "循环语言模型", "量化"]
---

# LoopQ: Quantization for Looped Language Models

提出LoopQ循环感知训练后量化框架，针对角色分布漂移、循环状态复用和递归误差累积，在W4A4下五任务平均准确率相对提升67.8%。

[阅读原文](https://arxiv.org/abs/2605.16343)

## 内容

arXiv:2605.16343v2 Announce Type: replace-cross
Abstract: Looped language models (LoopLMs) increase effective computational depth by repeatedly applying shared Transformer blocks without increasing the parameter count. However, this reuse makes them particularly sensitive to post-training quantization (PTQ). We systematically study PTQ in LoopLMs and identify three sources of degradation: distribution shift across roles, state reuse across loop transitions, and recursive error accumulation. We propose LoopQ, a loop-aware PTQ framework that preserves a shared quantized backbone while introducing lightweight adaptations. LoopQ combines loop-aware activation scaling and selective transformations to accommodate changing hidden-state distributions, cross-loop state alignment to stabilize transitions, and trajectory-aware calibration to limit accumulated error. Under W4A4 quantization, LoopQ achieves a 67.8% average relative improvement in five-task mean accuracy across four backbones and a conservative estimate of 75.2% for the average relative perplexity reduction across eight backbone-dataset pairs, compared with the strongest static PTQ baseline for each comparison.
