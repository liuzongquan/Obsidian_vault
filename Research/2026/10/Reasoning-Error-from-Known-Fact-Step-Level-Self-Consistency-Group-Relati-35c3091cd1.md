---
title: "Reasoning Error from Known Fact: Step-Level Self-Consistency Group Relative Policy Optimization for LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 85
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.18915"
tags: ["SSC-GRPO", "步骤自洽", "事实幻觉"]
---

# Reasoning Error from Known Fact: Step-Level Self-Consistency Group Relative Policy Optimization for LLMs

提出SSC-GRPO，通过步骤级自洽奖励缓解上下文敏感事实幻觉，在数学推理与幻觉榜单达SOTA。

[阅读原文](https://arxiv.org/abs/2607.18915)

## 内容

arXiv:2607.18915v2 Announce Type: replace
Abstract: With the rapid advancement of large language models (LLMs), modern systems not only possess strong foundational capabilities and extensive knowledge, but can also solve complex problems via long, multi-step reasoning. However, as reasoning traces become longer, LLMs may produce a substantial amount of hallucinated content during the reasoning process, which is often difficult to detect. In this work, we conduct a fine-grained analysis of hallucinations arising in LLM reasoning and find that the reasoning traces are particularly prone to Context-Sensitive Factual Hallucinations: cases where the model actually has the relevant knowledge, yet makes factual errors due to contextual interference during reasoning. To address this issue, we propose Step-level Self-Consistency Group Relative Policy Optimization (SSC-GRPO), which assigns step-level rewards to reasoning traces by computing self-consistency scores of individual steps across multiple rollouts. Compared with prior methods, SSC-GRPO achieves state-of-the-art performance on both mathematical reasoning benchmarks and hallucination leaderboards. Our results offer a new perspective for detecting and mitigating hallucinations in the reasoning process of large language models.
