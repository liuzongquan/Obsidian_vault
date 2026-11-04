---
title: "Alignment Dynamics in LLM Fine-Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.18309"
tags: ["对齐动力学", "微调", "Rebound Force"]
---

# Alignment Dynamics in LLM Fine-Tuning

提出对齐分数闭式更新框架，将微调中的对齐变化分解为回弹力与驱动力，并预测复述启动效应。

[阅读原文](https://arxiv.org/abs/2605.18309)

## 内容

arXiv:2605.18309v2 Announce Type: replace-cross
Abstract: Although Large Language Models (LLMs) achieve strong alignment through supervised fine-tuning and reinforcement learning from human feedback, the alignment is often fragile under subsequent fine-tuning. Existing explanations either attribute alignment fragility to gradient geometry or characterize it as a distributional shift in model outputs, yet few provide a unified account that bridges parameter-space learning dynamics with function-space alignment behavior during fine-tuning. In this work, we introduce a tractable alignment score and derive its closed-form update during fine-tuning, yielding a unified framework for alignment dynamics. Our analysis decomposes alignment updates into two competing components: a \textbf{\color{red!60!black} Rebound Force}, governed jointly by the current alignment state and the narrowness of model distribution, and a \textbf{\color{green!60!black} Driving Force}, determined by how the training distribution aligns with outcome-conditioned posteriors over aligned and non-aligned completions. This decomposition explains why prior alignment can be reversed by later fine-tuning and why narrower posterior structure strengthens such reversal. Moreover, our framework predicts a \textbf{Rehearsal Priming Effect}: prior alignment leaves a latent posterior imprint that amplifies the effective Driving Force upon re-exposure, leading to faster re-alignment. We validate these predictions across safety alignment, emergent misalignment, and sentiment settings, demonstrating consistent alignment reversal and accelerated re-alignment under re-exposure. In addition, controlled experiments in safety alignment confirm the predicted dependence of rebound strength on posterior narrowness. Together, these results provide a unified dynamical perspective on how alignment is disrupted and reactivated during LLM fine-tuning.
