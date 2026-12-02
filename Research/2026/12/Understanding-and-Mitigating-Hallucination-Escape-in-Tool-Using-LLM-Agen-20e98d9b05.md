---
title: "Understanding and Mitigating Hallucination Escape in Tool-Using LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.04409"
tags: ["EscapeGuard", "工具幻觉", "配置泛化"]
---

# Understanding and Mitigating Hallucination Escape in Tool-Using LLM Agents

揭示工具调用代理的幻觉逃逸现象并提出推理时方法EscapeGuard，工具选择幻觉降9.0点、配对查询总错误降86.3%。

[阅读原文](https://arxiv.org/abs/2610.04409)

## 内容

arXiv:2610.04409v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) act as tool-invoking agents, which introduces tool hallucination: selecting incorrect tools or generating invalid calls. We show that existing mitigation methods exhibit Hallucination Escape, a failure mode hidden by single-configuration evaluation: under controlled configuration changes, they reduce hallucination on the tuned configuration but increase it on others, canceling out the gain. We find that hallucination spikes when a model's intrinsic tool-use tendencies conflict with the tool configuration, and that existing methods reinforce these tendencies. Building on these findings, we propose EscapeGuard, an inference-time method that combines conflict-aware gating with configuration-derived attention enhancement to mitigate tool hallucination while preventing escape. Across six benchmarks and multiple models, EscapeGuard reduces tool-selection hallucination by 9.0 pp, lowers the cross-configuration mean by 23.6 pp, and reduces total errors by 86.3% in paired-query evaluation. We hope this work encourages evaluation beyond a single tool configuration toward more reliable agents.
