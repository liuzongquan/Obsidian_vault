---
title: "Empowering Masked Diffusion Models to Self-Correct with Leave-One-Out Transformers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19127"
tags: ["LOOT", "掩码扩散", "自纠正"]
---

# Empowering Masked Diffusion Models to Self-Correct with Leave-One-Out Transformers

提出Leave-One-Out Transformer提升掩码扩散语言模型的上下文融合与自纠正能力，推理FLOPs显著降低。

[阅读原文](https://arxiv.org/abs/2611.19127)

## 内容

arXiv:2611.19127v1 Announce Type: cross
Abstract: Masked diffusion models (MDMs) have emerged as a promising paradigm for language modeling, enabling parallel token generation with competitive performance. Yet standard MDMs suffer from two fundamental limitations: (1) inability to revise tokens, and (2) sparse training signal. We revisit hollow transformers, which address both limitations by predicting each token from its surrounding context, independently of the input at that position. We introduce the Leave-One-Out Transformer (LOOT), a more efficient and expressive architecture that advances hollow transformers through two complementary advances. First, we redesign the merging mechanism to enable frequent interaction between left and right contexts, substantially improving predictive performance over prior hollow transformers. Second, we derive a lower-variance estimator of the MDM NELBO that supervises all tokens and improves validation perplexity. Together, these advances yield a competitive standalone diffusion language model capable of effective self-correction during inference. On LM1B, LOOT matches the strongest dense-supervision MDM baseline in validation perplexity. On OpenWebText, LOOT achieves higher MAUVE and better generation quality-diversity tradeoffs than prior remasking methods, using $8\times$ fewer forward evaluations and $3.5\times$ fewer inference FLOPs.
