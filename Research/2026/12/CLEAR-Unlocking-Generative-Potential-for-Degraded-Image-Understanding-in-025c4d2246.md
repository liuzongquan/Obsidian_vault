---
title: "CLEAR: Unlocking Generative Potential for Degraded Image Understanding in Unified Multimodal Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.04780"
tags: ["CLEAR", "退化图像", "统一多模态"]
---

# CLEAR: Unlocking Generative Potential for Degraded Image Understanding in Unified Multimodal Models

提出CLEAR框架通过生成-再回答、潜在表示桥和交错GRPO连接统一多模态模型的生成与理解，提升退化图像鲁棒性并保持干净图像性能。

[阅读原文](https://arxiv.org/abs/2604.04780)

## 内容

arXiv:2604.04780v2 Announce Type: replace
Abstract: Image degradation from blur, noise, compression, and poor illumination severely undermines multimodal understanding in real-world settings. Unified multimodal models that combine understanding and generation within a single architecture are a natural fit for this challenge, as their generative pathway can model the fine-grained visual structure that degradation destroys. Yet these models fail to leverage their own generative capacity on degraded inputs. We trace this disconnect to two compounding factors: existing training regimes never ask the model to invoke generation during reasoning, and the standard decode-reencode pathway does not support effective joint optimization. We present CLEAR, a framework that connects the two capabilities through three progressive steps: (1) supervised fine-tuning on a degradation-aware dataset to establish the generate-then-answer reasoning pattern; (2) a Latent Representation Bridge that replaces the decode-reencode detour with a direct, optimizable connection between generation and reasoning; (3) Interleaved GRPO, a reinforcement learning method that jointly optimizes text reasoning and visual generation under answer-correctness rewards. We construct MMD-Bench, covering three degradation severity levels across six standard multimodal benchmarks. Experiments show that CLEAR substantially improves robustness on degraded inputs while preserving clean-image performance. Our analysis further reveals that removing pixel-level reconstruction supervision leads to intermediate visual states with higher perceptual quality, suggesting that task-driven optimization and visual quality are naturally aligned.
