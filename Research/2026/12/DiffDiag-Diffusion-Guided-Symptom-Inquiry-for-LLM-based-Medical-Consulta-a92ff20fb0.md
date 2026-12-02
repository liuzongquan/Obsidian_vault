---
title: "DiffDiag: Diffusion-Guided Symptom Inquiry for LLM-based Medical Consultation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00744"
tags: ["DiffDiag", "扩散模型", "医疗问诊"]
---

# DiffDiag: Diffusion-Guided Symptom Inquiry for LLM-based Medical Consultation

提出DiffDiag，用扩散生成器选择症状提问并以线性探针诊断，改善症状获取与疾病诊断。

[阅读原文](https://arxiv.org/abs/2612.00744)

## 内容

arXiv:2612.00744v1 Announce Type: new
Abstract: Medical Consultation (MC) aims to automate symptom inquiry and disease diagnosis through multi-turn doctor-patient interactions. Existing MC methods mainly rely on reinforcement learning-based (RL) policy optimization or autoregressive symptom generation, but they still face challenges in large and sparse symptom spaces. RL-based methods are sensitive to reward design and exploration quality, while autoregressive generation imposes a linear order on symptoms that may not naturally follow a fixed sequence. Meanwhile, recent LLM-based methods often diagnose diseases through free-form generation, which may introduce verbalization bias and unstable predictions. To address these limitations, we propose DiffDiag, a diffusion-guided framework for LLM-based medical consultation. DiffDiag models symptom inquiry as state-conditioned relevance estimation, where a latent diffusion generator denoises symptom representations and selects informative symptoms for inquiry. For disease diagnosis, DiffDiag probes internal LLM representations with a linear classifier instead of relying on output-level disease verbalization. Experiments on three real-world MC datasets show that DiffDiag improves both symptom acquisition and disease diagnosis over representative baselines, while maintaining a very small number of trainable parameters. Our code and datasets can be found at https://github.com/xiaoyaoiii/DiffDiag .
