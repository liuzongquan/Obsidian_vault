---
title: "A Self-Evolving Agent for Longitudinal Personal Health Management"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.13940"
tags: ["HealthJev", "长期记忆", "JevGate"]
---

# A Self-Evolving Agent for Longitudinal Personal Health Management

开源智能体HealthJev分离安全规则与私人纵向记忆，90天长程基准上平均提升13.3个百分点。

[阅读原文](https://arxiv.org/abs/2607.13940)

## 内容

arXiv:2607.13940v2 Announce Type: replace
Abstract: Medical large language models and agents show strong single-encounter question answering and evidence interpretation but struggle to accumulate and govern experience across encounters. We present HealthJev, an open-source agent separating shared safety rules and medical knowledge from a private longitudinal memory and distilling lessons from completed cases. To filter out erroneous lessons before they affect future behaviour, we self-train JevGate, a lightweight System-One model that decides which lessons enter memory; each decision takes a median of 86 milliseconds and about 1,000 input tokens, sustaining experience accumulation at negligible run-time overhead. On a longitudinal benchmark of 90-day simulated daily interactions for 20 users built from real MIMIC-IV trajectories, HealthJev outperformed a memory-free ReAct agent and three memory-augmented frameworks, with all paired comparisons significant. Across six tasks spanning clinical records, medical imaging, genomics and clinical text, HealthJev improved every task with a mean gain of 13.3 percentage points over the base condition, surpassing all baselines. The frozen library transferred to six further backbones with macro-average gains of 6.8 to 15.1 percentage points, and one task's library brought gains on other tasks. These results indicate that governed, self-evolving memory supports longitudinal personal health management beyond single encounters. HealthJev is publicly available at https://github.com/HC-Guo/Self-Evolving\_HealthJev.
