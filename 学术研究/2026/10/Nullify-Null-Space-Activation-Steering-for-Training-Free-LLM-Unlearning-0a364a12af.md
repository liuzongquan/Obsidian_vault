---
title: "Nullify: Null-Space Activation Steering for Training-Free LLM Unlearning"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 78
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.10655"
tags: ["Nullify", "免训练遗忘", "激活引导"]
---

# Nullify: Null-Space Activation Steering for Training-Free LLM Unlearning

Nullify以零空间约束的激活引导实现免训练LLM遗忘，在TOFU与MUSE上平衡遗忘质量与模型效用。

[阅读原文](https://arxiv.org/abs/2610.10655)

## 内容

arXiv:2610.10655v1 Announce Type: cross
Abstract: Large Language Models (LLMs) inevitably internalize substantial amounts of sensitive or private information during pre-training, while LLM unlearning aims to selectively erase specific knowledge to prevent privacy leakage with minimal loss of model utility. However, existing methods struggle to balance forget quality with utility, and typically incur substantial computational costs due to parameter fine-tuning. To address this, we propose Nullify, a training-free, non-destructive activation steering method for LLM unlearning. Nullify employs steering vectors during inference to redirect privacy-related activations away from their memorized answers, while satisfying a null-space constraint that leaves retained-query activations essentially unaffected to maintain utility. Evaluations on TOFU and MUSE show that Nullify matches or surpasses established baselines in forget quality while achieving near-lossless preservation of model utility. By avoiding weight updates entirely, Nullify serves as an efficient, plug-and-play inference-time intervention framework.
