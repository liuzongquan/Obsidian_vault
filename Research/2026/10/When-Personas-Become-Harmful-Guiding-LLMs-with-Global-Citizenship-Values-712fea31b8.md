---
title: "When Personas Become Harmful: Guiding LLMs with Global Citizenship Values Alignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33899"
tags: ["人格化风险", "价值观对齐"]
---

# When Personas Become Harmful: Guiding LLMs with Global Citizenship Values Alignment

论文构建1.1万争议话题与价值观人格配对数据集，从已对齐商用模型收集有害回复成功率超47%，并以UNESCO全球公民原则训练可控平衡的对齐模型。

[阅读原文](https://arxiv.org/abs/2610.33899)

## 内容

arXiv:2610.33899v1 Announce Type: new
Abstract: LLMs are increasingly being used by users from diverse demographics with pluralistic values and distinct backgrounds. Maintaining safety while respecting value-laden personas is uniquely challenging because persona-conditioned requests are often not overtly malicious, unlike those in existing safety benchmarks. Alignment methods aimed at adversarial requests therefore may miss the harm that emerges from persona use, leaving models to either refuse legitimate value expression or blindly follow unsafe personas. We construct a dataset of 11k controversial topics paired with value-based personas mapping to value dimensions from the Schwartz Value Survey. Through an agentic pipeline that iteratively refines the topic and persona, we surface and collect harmful responses from well-aligned commercial LLMs with a more than 47% success rate. We use UNESCO's global citizenship principles as a minimal common ground for distinguishing valid value expressions from harmful behaviors, and introduce a controllable alignment model that lets users balance persona adherence and safety at inference time. The resulting model is safer and more persona-adherent than baselines on most samples.
