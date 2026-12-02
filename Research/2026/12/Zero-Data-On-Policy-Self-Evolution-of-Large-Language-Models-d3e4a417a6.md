---
title: "Zero-Data On-Policy Self-Evolution of Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00577"
tags: ["OPSE", "零数据自进化", "数学推理"]
---

# Zero-Data On-Policy Self-Evolution of Large Language Models

提出零数据自进化方法OPSE，模型自出题并蒸馏，Qwen3-4B数学准确率由55.7%升至62.6%。

[阅读原文](https://arxiv.org/abs/2612.00577)

## 内容

arXiv:2612.00577v1 Announce Type: new
Abstract: On-policy self-distillation (OPSD) pairs training problems with privileged information to supervise a model's own rollouts. The learning value of each pair depends on the current model, making effective pairs difficult to curate. We introduce On-Policy Self-Evolution (OPSE), a zero-data method in which the model acts as a synthesizer, writing problems around strategies it might overlook as a solver. It expresses each strategy in a hint that only the teacher sees. The synthesizer's GRPO reward scales with hint-induced teacher-student divergence only when the hint preserves the model's majority answer (the most frequent sampled answer) and increases its share of completed responses. Each training round distills the student on generated problem-hint pairs with the lowest divergence early in student responses. The updated student initializes the next round. Across three model families and four competition math benchmarks, one round improves average accuracy by 1.5-3.3 points, versus at most 0.7 for zero-data baselines and 0.3 for OPSD and GRPO on curated data. Qwen3-4B rises from 55.7% before training to 59.0% after one round and 62.6% after three. Code is available at https://github.com/GasolSun36/OPSE.
