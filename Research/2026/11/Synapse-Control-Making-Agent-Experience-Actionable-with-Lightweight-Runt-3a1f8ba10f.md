---
title: "Synapse-Control: Making Agent Experience Actionable with Lightweight Runtime Control"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.13615"
tags: ["Synapse-Control", "Agent运行时", "AppWorld"]
---

# Synapse-Control: Making Agent Experience Actionable with Lightweight Runtime Control

Synapse-Control用1.7B分类器替代生成式诊断，AppWorld/WebShop成功数提升29.8%，控制时间降约50%。

[阅读原文](https://arxiv.org/abs/2611.13615)

## 内容

arXiv:2611.13615v1 Announce Type: cross
Abstract: Large language model agents reuse execution experience to improve reliability on complex tool-based tasks. Systems such as Sentry call large models to generate failure diagnoses before retrieving advice, adding inference cost to experience reuse. We present Synapse-Control, an agent runtime whose lightweight control plane selects advice and determines when to send it to the task-executing model. Rules shortlist relevant advice, and a lightweight 1.7B classifier fine-tuned on teacher-labeled state-suggestion pairs scores those candidates instead of generating a diagnosis. Micro-contracts encode reusable interface checks, such as required arguments or valid options, without prescribing complete task programs. A Prompt Value Table records earlier guidance and feedback to limit repeated suggestions through cooldown and token-budget checks. Across 1,308 attempts per method in AppWorld and WebShop, Synapse-Control achieves 270 successes (29.8% more than Base), replaces 4,987 generative diagnosis calls, and reduces auxiliary control time relative to Sentry by 50.2% and 51.0%, respectively.
