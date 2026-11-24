---
title: "EASE: Entropy-Adaptive Distribution Shaping for Evading AI-generated Text Detectors"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.09976"
tags: ["EASE", "AI文本检测", "规避"]
---

# EASE: Entropy-Adaptive Distribution Shaping for Evading AI-generated Text Detectors

提出免训练、与检测器无关的EASE框架，按预测熵自适应调整logit扰动与采样温度以规避AI生成文本检测，文本质量损失可忽略。

[阅读原文](https://arxiv.org/abs/2610.09976)

## 内容

arXiv:2610.09976v2 Announce Type: replace
Abstract: AI-generated text (AIGT) detection can be sensitive to the decoding choices of the source large language model (LLM). We observe that perturbing next-token logits or adjusting sampling temperature can reduce detection performance, providing a clear signal of detector vulnerability to decoding-time distribution changes. Building on this observation, we propose EASE (Entropy-Adaptive Distribution Shaping for Evasion), a training-free and detector-agnostic framework for evading AIGT detectors. EASE computes predictive entropy directly from the source LLM's next-token distribution and uses it to adapt both logit perturbation and sampling temperature, without detector feedback or model fine-tuning. Experiments across three source LLMs and multiple detectors demonstrate consistent reductions in detection performance, with negligible degradation in text quality and negligible inference overhead.
