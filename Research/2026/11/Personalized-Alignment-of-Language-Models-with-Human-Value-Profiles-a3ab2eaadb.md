---
title: "Personalized Alignment of Language Models with Human Value Profiles"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09919"
tags: ["个性化对齐", "Schwartz价值观", "激活引导"]
---

# Personalized Alignment of Language Models with Human Value Profiles

提出基于用户稳定价值画像的个性化对齐框架，构建1501个价值冲突场景，定向提示与激活引导组合效果最佳。

[阅读原文](https://arxiv.org/abs/2611.09919)

## 内容

arXiv:2611.09919v1 Announce Type: cross
Abstract: Large language models are increasingly used for subjective tasks such as seeking advice, where there is often no single correct answer. Yet dominant alignment methods learn a single behavior policy that applies uniformly across users, limiting their ability to reflect individual value priorities. We propose personalized value alignment, a framework for adapting model responses to users' stable value profiles rather than to personas, demographics, or task-specific preferences used in prior personalization work. Our approach represents users through Schwartz value profiles and selects which of their values are relevant to each query before applying targeted prompting, activation steering, or LoRA-DPO. We create a dataset of 1,501 value-tension scenarios and evaluate over 152 diverse value profiles sampled from a nationally representative survey. Value-targeted methods outperform no-personalization, demographic, and full-profile prompting baselines, indicating that gains come from focused conditioning on query-specific value priorities rather than mere exposure. We further find that steering effects are not uniform across users: alignment gains vary by where a user's priorities fall in the value space. Combining targeted prompting with activation steering or LoRA-DPO yields the strongest personalization while keeping logical quality within adequate range.
