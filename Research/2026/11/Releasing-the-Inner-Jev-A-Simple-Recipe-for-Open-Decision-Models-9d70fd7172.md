---
title: "Releasing the Inner Jev: A Simple Recipe for Open Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.17205"
tags: ["System One", "OpenDecisions", "LoRA微调"]
---

# Releasing the Inner Jev: A Simple Recipe for Open Decision Models

用logits读出与LoRA微调让开源LLM实现单次前向决策，Gemma 4 31B微调后超Jev 8.9分。

[阅读原文](https://arxiv.org/abs/2610.17205)

## 内容

arXiv:2610.17205v2 Announce Type: replace
Abstract: LLM-based decision-making systems, also called System One models, have recently gained popularity, most notably through Jev (Almeida, 2026). Given a typed input state, a question, and a set of options, they return a calibrated probability for each option in a single forward pass, without text generation. We show that open instruction-tuned LLMs can achieve performance comparable to Jev without any additional training, by reading out answers from letters (A, B, C, etc.) in the model's output logits at the last token position. Next, we propose a simple supervised LoRA fine-tuning recipe that can improve their performance further. We evaluate four instruction-tuned LLMs: Gemma 4 31B, Gemma 4 12B, Qwen3.6-27B, and Qwen3.5-4B. Furthermore, we introduce OpenDecisions, a novel 2,352-question validation dataset designed to reflect the task composition of JevBench (JevBench maintainers, 2026) and which computes a Capability score based on accuracy and calibration. Without fine-tuning, Gemma 4 31B scores 79.6 on OpenDecisions, compared to Jev's 80.1. After fine-tuning, it scores 89.0, outperforming Jev by 8.9 Capability points and on par with the strongest open decision model we evaluated. The same recipe improves the three other models by 7.8 to 15.7 points. On a suite of public decision datasets, our models achieve accuracy and calibration comparable to Jev. Our results show that open LLMs already possess System One capabilities, and with simple fine-tuning they outperform Jev on a wide range of decision tasks. We release our models, training and serving code, OpenDecisions, and DecisionBank, our training dataset consisting of 261,561 decisions.
