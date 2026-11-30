---
title: "PRFT: Prefix Rejection Fine-Tuning for Multimodal Reasoning Distillation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37223"
tags: ["PRFT", "多模态蒸馏", "Qwen3.5-4B"]
---

# PRFT: Prefix Rejection Fine-Tuning for Multimodal Reasoning Distillation

提出前缀拒绝微调PRFT，用前缀奖励挽救未完成的教师轨迹并只监督有效推理前缀，Qwen3.5-4B准确率从68.0%升至74.7%且思考token约减半。

[阅读原文](https://arxiv.org/abs/2611.37223)

## 内容

arXiv:2611.37223v1 Announce Type: new
Abstract: In multimodal reasoning distillation, post-training methods such as supervised fine-tuning (SFT) enable a student vision-language model (VLM) to learn stronger reasoning capabilities from a teacher model. However, on complex figures, teacher trajectories decouple visual deduction from text termination: the teacher resolves key visual cues early in the reasoning prefix, whereas fine-grained visual ambiguities trigger repetitive self-checking in the tail until hitting the token limit. Because standard SFT selects and supervises trajectories at the endpoint, filtering by final answers (as in rejection fine-tuning, RFT) discards valid teacher prefixes whenever rollouts fail to finish, while full-trace supervision forces the student to imitate repetitive tail loops. To address both limitations, we propose Prefix Rejection Fine-Tuning (PRFT), a simple and general prefix-supervised SFT framework built on two core designs. First, Prefix Reward probes cached teacher prefix states in a single step to rescue unfinished trajectories whose early deduction already points to the correct answer. Second, Prefix Credit Assignment supervises only the informative reasoning prefix, removes the repetitive tail, and appends a clean stop-and-answer transition. Across student scales, in-domain and out-of-domain scientific VQA splits, and zero-shot external chart and math benchmarks, PRFT improves student natural accuracy over standard RFT by +6.7% on Qwen3.5-4B (68.0% -> 74.7%) and +4.7% on Qwen3.5-9B (70.8% -> 75.5%) while cutting thinking tokens by roughly half (1.97x-2.25x), outperforming existing SFT variants and online reinforcement learning baselines.
