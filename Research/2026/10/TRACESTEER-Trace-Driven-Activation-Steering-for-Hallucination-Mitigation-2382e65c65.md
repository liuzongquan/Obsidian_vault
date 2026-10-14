---
title: "TRACESTEER: Trace Driven Activation Steering for Hallucination Mitigation in Diffusion Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18173"
tags: ["TRACESTEER", "扩散LM", "幻觉缓解"]
---

# TRACESTEER: Trace Driven Activation Steering for Hallucination Mitigation in Diffusion Language Models

提出TRACESTEER轨迹驱动激活引导，利用去噪反馈自适应调整方向强度，提升扩散LM事实可靠性。

[阅读原文](https://arxiv.org/abs/2610.18173)

## 内容

arXiv:2610.18173v1 Announce Type: new
Abstract: Diffusion large language models (dLLMs) have emerged as a promising alternative to autoregressive LLMs, yet remain susceptible to hallucination. Activation steering offers a promising mitigation approach by guiding parallel token predictions through internal representations. However, existing steering methods largely overlook two characteristics of dLLMs: dynamic denoising states and temporal hallucination risks, which challenge predefined steering vectors and uniform intervention strengths. We propose TRACESTEER, a trace-driven activation steering framework that uses preceding denoising predictions as feedback to jointly adapt steering direction and strength. Specifically, Denoising Feedback Steering (DF-Steering) constructs step-specific steering vectors from preceding predictions and current hidden states. Trajectory-Guided Steering Gate (TS-Gate) regulates their strength using prediction uncertainty and the denoising timestep. With the backbone frozen, factual supervision and magnitude regularization jointly guide the learning of adaptive steering interventions, promoting factual reliability and stability throughout denoising. Experiments on two dLLMs show improved factual reliability on TruthfulQA and generalization across five downstream benchmarks.
