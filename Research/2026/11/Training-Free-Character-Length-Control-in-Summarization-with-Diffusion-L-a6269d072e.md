---
title: "Training-Free Character-Length Control in Summarization with Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06371"
tags: ["DELTA", "字符长度控制", "扩散语言模型"]
---

# Training-Free Character-Length Control in Summarization with Diffusion Language Models

面向掩码扩散LM的免训练推理方法，动态增删掩码使摘要字符长度误差降一个数量级。

[阅读原文](https://arxiv.org/abs/2611.06371)

## 内容

arXiv:2611.06371v1 Announce Type: new
Abstract: Summarization with a fixed character length is important for tasks such as headline and article preview generation, where text must fit an exact space. Autoregressive language models (LMs) struggle with precise character-length control: training-based methods require task-specific fine-tuning, while zero-shot prompting strategies achieve only approximate compliance. We propose DELTA (Diffusion Expected Length Targeting Algorithm), a training-free inference-time method for masked diffusion LMs that estimates expected character length at each denoising step and dynamically inserts or removes masked positions to steer toward a target length. DELTA requires no fine-tuning and is designed for off-the-shelf masked diffusion LMs. Across three summarization benchmarks, it reduces character-length errors by an order of magnitude compared to baselines while maintaining competitive summary quality in both automatic and human evaluation.
