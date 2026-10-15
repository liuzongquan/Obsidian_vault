---
title: "DCGC: Draft-Conditioned Global Correction for Complex Reasoning with Masked Diffusion Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.25428"
tags: ["DCGC", "掩码扩散模型", "推理纠错"]
---

# DCGC: Draft-Conditioned Global Correction for Complex Reasoning with Masked Diffusion Models

提出DCGC，以不完美解答草稿为上下文并用Dynamic Dual-CFG在掩码扩散模型上做全局纠错，在数学、代码与知识推理基准上优于标准采样。

[阅读原文](https://arxiv.org/abs/2608.25428)

## 内容

arXiv:2608.25428v2 Announce Type: replace
Abstract: Correcting flawed reasoning traces remains a significant challenge for Large Language Models (LLMs), whose autoregressive generation can propagate early mistakes into subsequent reasoning. We introduce DCGC, a Masked Diffusion Model (MDM) framework for global correction that uses an imperfect solution draft from an upstream solver as auxiliary context. DCGC combines task-specific Supervised Fine-Tuning (SFT) with a novel inference-time mechanism called Dynamic Dual-CFG. This mechanism separates problem-only and joint problem-draft branches and scales the draft-conditioned residual using a relative confidence gap. Across math, code, and knowledge reasoning benchmarks, DCGC outperforms standard sampling and simpler CFG variants, with additional results suggesting transfer to different diffusion backbones. In test-time setting where ground-truth failure labels are unavailable, DCGC improves full test set accuracy by correcting low-consensus upstream outputs, highlighting its utility as a verifier-free global correction module for difficult reasoning instances.
