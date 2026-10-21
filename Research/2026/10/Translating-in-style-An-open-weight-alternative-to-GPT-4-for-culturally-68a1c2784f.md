---
title: "Translating in style: An open-weight alternative to GPT-4 for culturally aligned machine translation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23868"
tags: ["风格翻译", "Hunyuan-MT-7B", "RASTA"]
---

# Translating in style: An open-weight alternative to GPT-4 for culturally aligned machine translation

论文评估开源 Hunyuan-MT-7B 能否替代 GPT-4 做文化对齐的风格化翻译，发现微调未稳定提升，但在亲密与中文方向可匹敌。

[阅读原文](https://arxiv.org/abs/2610.23868)

## 内容

arXiv:2610.23868v1 Announce Type: new
Abstract: Machine translation systems often preserve meaning but systematically flatten linguistic style, a failure that is most acute when translating into non-Western languages. The RASTA framework of Havaldar et al. (2025a) addresses this through retrieval-augmented stylistic alignment, but relies on GPT-4, a closed, proprietary model. We investigate whether an open-weight translation specialist, Hunyuan-MT-7B, can serve as an open-weight alternative. We evaluate three variants of the model, the base model, a LoRA supervised fine-tune, and a GRPO-steered policy. We do this across three style dimensions (formality, politeness, and intimacy) and twelve directed language pairs, measuring style alignment with the correlation-based metric $\mathcal{A}$. We find that fine-tuning does not reliably improve alignment: the three variants are statistically indistinguishable in aggregate. The open backbone does not match RASTA-GPT-4 overall, but the shortfall is concentrated in formality and largely closes for intimacy and Chinese directions, where the open model matches or surpasses GPT-4 on individual pairs. An accessible RASTA pipeline built on an open model is thus already viable for parts of the problem.
