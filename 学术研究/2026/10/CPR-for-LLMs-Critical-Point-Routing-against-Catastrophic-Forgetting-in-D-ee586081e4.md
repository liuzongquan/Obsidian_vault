---
title: "CPR for LLMs: Critical-Point Routing against Catastrophic Forgetting in Domain Adaptation"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 79
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.30158"
tags: ["CPR", "灾难性遗忘", "令牌路由"]
---

# CPR for LLMs: Critical-Point Routing against Catastrophic Forgetting in Domain Adaptation

提出CPR令牌级路由，在基础模型与SFT专家间按关键令牌切换，域内性能超专家1.4-5.5%并将通用能力损失压至0.5%内。

[阅读原文](https://arxiv.org/abs/2608.30158)

## 内容

arXiv:2608.30158v3 Announce Type: replace-cross
Abstract: Supervised fine-tuning (SFT) is the de facto standard for adapting large language models (LLMs) to target domains, but it often degrades the model's general capabilities, a phenomenon known as catastrophic forgetting. Existing approaches typically modify the SFT loss to mitigate forgetting, but they inevitably operate along a domain-generality trade-off. In this work, we step outside this trade-off by decoupling the two capabilities at the model level: we keep the original base model for general capability, and selectively invoke the SFT expert only when domain-specific knowledge is required. Specifically, we propose CPR (Critical-Point Routing), a token-level routing framework between a base model and its expert derivative, based on critical tokens where the base model fails but the expert succeeds. We train a lightweight hierarchical router that estimates the expert-call probability per token, and pair it with a tailored inference procedure that combines momentum smoothing and threshold gating. Across diverse model-domain configurations, CPR achieves state-of-the-art across all settings, surpassing SFT expert by 1.4-5.5% in domain performance while recovering its general-capability drop from 3.4-14.5% to at most 0.5%, with minimal overhead from invoking the expert on only one-third of tokens.
