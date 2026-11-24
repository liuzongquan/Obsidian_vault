---
title: "Vectors Are Not Neutral: Sensitive-Information Inference from Exported LLM Representations in Summarization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.26433"
tags: ["表征泄露", "隐私审计", "SurfaceLoRA"]
---

# Vectors Are Not Neutral: Sensitive-Information Inference from Exported LLM Representations in Summarization

研究发现LLM摘要系统导出的向量表征可被推断敏感信息，提出面向导出向量的SurfaceLoRA缓解方法，但未针对的池化表征仍可推断。

[阅读原文](https://arxiv.org/abs/2605.26433)

## 内容

arXiv:2605.26433v2 Announce Type: replace
Abstract: Large language model (LLM) summarization systems may pass compact vector representations of private inputs to downstream retrieval, monitoring, audit, or analytic workflows. Even when source documents remain access-restricted, derived vectors may be handled under different access controls and still support sensitive-information inference, creating a residual information-disclosure risk. We study this issue in clinical discharge-summary generation as a high-stakes case study, using electronic health record (EHR)-recorded race as a controlled sensitive-label audit. We audit two artifacts that a system might retain or expose to downstream components: the final prompt-token hidden state and the mean-pooled prompt representation. Our results show that reducing recoverability of the case-study sensitive label from one exported artifact does not necessarily reduce recoverability from another. As a mitigation case study, we introduce SurfaceLoRA, an exported-vector-targeted parameter-efficient fine-tuning method that uses a gradient-reversal discriminator attached to a designated exported vector. Under a balanced five-way probing protocol, SurfaceLoRA reduces EHR-recorded race recoverability from the targeted final-token artifact toward chance while preserving summarization utility, yet recoverability remains substantially higher from untargeted pooled artifacts. These findings show that privacy auditing and mitigation should be performed on the exact vector artifact retained or exposed to downstream components.
