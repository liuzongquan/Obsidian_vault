---
title: "The Necessity of Setting Temperature in LLM-as-a-Judge"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.28304"
tags: ["LLM-as-judge", "温度设置", "推理人格"]
---

# The Necessity of Setting Temperature in LLM-as-a-Judge

通过超百万次评估研究温度对LLM裁判可靠性的影响，建议稳定输出用低温、困难判断加大探索。

[阅读原文](https://arxiv.org/abs/2603.28304)

## 内容

arXiv:2603.28304v3 Announce Type: replace
Abstract: Large Language Models (LLMs) are increasingly used as automated judges, yet decoding temperature is often set by intuition rather than evidence. We run over one million large scale evaluations, multiple open-source models, prompting strategies, and judging paradigms to examine how temperature affects judge reliability. Low temperatures yield consistent outputs with few errors, especially in smaller models, while higher temperatures reduce consistency and increase errors. Yet consistency alone does not guarantee sound judgments: low temperatures can narrow the range of reasoning explored. We characterize judge behavior through four reasoning personas and find that temperature shifts their distributions in model-dependent ways, most visibly in ambiguous cases where competing answers are hard to distinguish. Repeated high-temperature sampling reveals this hidden uncertainty, and combining it with majority voting or using high temperature for reasoning and low temperature for the final decision, improves agreement on ambiguous cases without hurting clear ones, at the cost of extra inference. Our findings suggest a simple rule: keep temperature low for stable outputs, but explore more when the judgment is hard.
