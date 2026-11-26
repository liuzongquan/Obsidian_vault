---
title: "Rethinking Knowledge Distillation for Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33670"
tags: ["扩散语言模型", "知识蒸馏", "MDLM"]
---

# Rethinking Knowledge Distillation for Diffusion Language Models

首个扩散语言模型知识蒸馏系统研究，揭示前向KL两处失效，提出数据无关蒸馏框架，学生困惑度24.75反超教师27.04。

[阅读原文](https://arxiv.org/abs/2611.33670)

## 内容

arXiv:2611.33670v1 Announce Type: new
Abstract: Knowledge distillation has recently proven highly effective for improving autoregressive models, but its applicability to DLMs remains poorly understood. We present the first systematic study of KD for DLMs and uncover two non-intuitive failures of classical forward-KL (FKL) distillation: (i) student perplexity does not improve monotonically with more teacher-generated data, and (ii) on the same teacher-generated corpus, FKL distillation underperforms simply training the student with the original DLM denoising objective. To address them, we propose a unified, data-free distillation framework for masked DLMs. First, the framework runs an off-policy distillation phase that absorbs general knowledge from a static set of teacher-generated data. Then, the framework employs on-policy distillation which consists of three techniques: a trajectory loss along the student's own reverse process, confidence reweighting that down-weights tokens where the teacher is unsure, and a trust-region anchor that stabilizes the moving target. On MDLM, the resulting student attains a GPT-2 perplexity of $24.75$, surpassing the teacher's $27.04$; on Dream-7B distillation to a 93M student model, the framework reduces Qwen-2.5 perplexity from the FKL-distilled baseline of $25.23$ to $19.83$ while preserving performance on zero-shot general capability benchmarks.
