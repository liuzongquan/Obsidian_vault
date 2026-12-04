---
title: "EchoMem: Evaluating Implicit Associations in Long-Term Conversational Assistants"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05380"
tags: ["EchoMem", "长期记忆", "隐式关联"]
---

# EchoMem: Evaluating Implicit Associations in Long-Term Conversational Assistants

提出EchoMem基准1309实例，评测长期对话助手隐式关联，记忆有效投递率仅52.4%。

[阅读原文](https://arxiv.org/abs/2612.05380)

## 内容

arXiv:2612.05380v1 Announce Type: new
Abstract: Memory systems help conversational assistants personalize responses using past interactions. However, the connection between a past memory and the current request is often unstated. This unstated connection is known as an implicit association. Existing benchmarks cover a limited range of implicit association types. They also provide limited evaluation across the memory pipeline. To address these gaps, we introduce EchoMem, a benchmark of 1,309 instances with conversation histories up to 193K tokens. Drawing on regulatory focus theory, EchoMem organizes implicit associations into constraint-oriented (C) and optimization-oriented (O) categories across nine subtypes. Each instance pairs a current request with a target memory and a bridging relation that explains why the memory should inform the response. For evaluation, instance-specific rubrics score end-to-end responses, while stage-wise metrics assess memory retention, delivery, and utilization. We evaluate 11 systems spanning four memory architecture families. On average, systems retain 98.1% of eligible target memories in the store but achieve an effective delivery rate of only 52.4%. Even after full delivery, memories are not always effectively utilized, with C associations achieving higher utilization than O associations. Our code and benchmark are available at https://github.com/Collab-Gen/EchoMem.
