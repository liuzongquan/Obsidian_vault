---
title: "Beyond Persona Prompting: Latent-Conditioned Language Models as Psychometrically Valid Synthetic Respondents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35882"
tags: ["合成受访者", "潜变量条件", "人格测评"]
---

# Beyond Persona Prompting: Latent-Conditioned Language Models as Psychometrically Valid Synthetic Respondents

用冻结LLM加软前缀和低秩适配注入五维人格潜变量，生成心理测量学有效的合成受访者。

[阅读原文](https://arxiv.org/abs/2611.35882)

## 内容

arXiv:2611.35882v1 Announce Type: cross
Abstract: Large language models have been proposed as "silicon samples" -- synthetic respondents that stand in for human participants in survey and psychometric research. Existing approaches mostly prompt a model with a persona description and read back answers, which we show reproduces human factor structure only weakly. Instead, we keep an instruction-tuned model frozen and train a soft prefix and low-rank adapters that inject a continuous five-dimensional Big Five latent score estimated from human data. We read each Likert response directly from the model's next-token digit logits, and we build a synthetic population by sampling latents from the empirical covariance of human factor scores. The resulting silicon population attains fair factor congruence with the human five-factor structure on held-out items (Tucker congruence $\approx$ 0.85), transfers to a different inventory with different items and item format (IPIP $\rightarrow$ BFI-2 $\approx$ 0.80 Tucker congruence, just below the conventional .85 threshold), and preserves the sign pattern of the inter-factor correlations (r $\approx$ 0.95). Most importantly, the population reproduces emergent, non-injected nomological links: administered four never-seen, non-personality instruments (grit, self-esteem, leadership emergence, procrastination), it recovers the literature-documented dominant Big Five correlate with the correct sign in every domain and, under multivariate regression, isolates the theoretically dominant trait in every checkpoint for grit and leadership while reproducing the weaker multi-trait patterns reported for self-esteem and procrastination -- even though those domain-trait relationships appear nowhere in the injected covariance. All results are obtained with two open-source models, Qwen2.5-1.5B-Instruct and Llama-3-8B-Instruct, running locally on a single consumer-grade GPU with relatively few trainable parameters.
