---
title: "Soft Teacher Forcing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17189"
tags: ["Soft-TF", "软令牌", "SFT"]
---

# Soft Teacher Forcing

提出Soft Teacher Forcing，用软令牌与教师强制嵌入随机凸组合改进SFT，GSM8K提升2.1-4.1分。

[阅读原文](https://arxiv.org/abs/2610.17189)

## 内容

arXiv:2610.17189v1 Announce Type: new
Abstract: Soft tokens have so far been used to replace discrete chain-of-thought in latent reasoning methods. These approaches typically require multi-stage training and, in some cases, auxiliary modules, yet they still underperform supervised fine-tuning (SFT) on  triples. In this paper, we ask whether soft tokens can be used to improve SFT itself, instead of as an avenue for latent reasoning. We introduce Soft Teacher Forcing (Soft-TF), a simple training algorithm that combines teacher-forced embeddings with soft tokens through random convex combinations. The soft tokens are computed in a single parallel forward pass over the ground-truth sequence. Soft-TF adds no parameters, no external model and no curriculum, and leaves inference unchanged. Experiments show that Soft-TF improves over SFT on GSM8K, MATH, MathQA and AQuA, by +2.1 to +4.1 points on GSM8K across seven Gemma, Llama and Mistral models.
