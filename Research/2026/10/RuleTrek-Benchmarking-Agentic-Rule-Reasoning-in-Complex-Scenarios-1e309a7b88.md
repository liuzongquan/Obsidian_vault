---
title: "RuleTrek: Benchmarking Agentic Rule Reasoning in Complex Scenarios"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19698"
tags: ["RuleTrek", "规则推理", "基准"]
---

# RuleTrek: Benchmarking Agentic Rule Reasoning in Complex Scenarios

发布多领域复杂场景规则推理基准 RuleTrek，11 个前沿模型端到端得分仅 26.97%-55.29%。

[阅读原文](https://arxiv.org/abs/2610.19698)

## 内容

arXiv:2610.19698v1 Announce Type: new
Abstract: Large language models (LLMs) increasingly tackle complex real-world tasks in specialized domains. However, identifying and correctly applying domain-specific rules remains challenging when scenario information is distributed across multiple files. Existing rule-reasoning benchmarks typically represent scenarios using only a few factual statements, simplifying the identification and application of relevant rules. To address this gap, this paper introduces \textbf{RuleTrek}, a multi-domain benchmark for agentic rule reasoning in complex scenarios. Its rule-grounded construction pipeline extracts structured rule graphs, generates and incrementally composes rule-specific sub-scenarios while ensuring consistency and solvability. To systematically evaluate agentic rule reasoning in complex scenarios, RuleTrek assesses three capabilities in interactive workspaces: Rule Identification (RI), Rule Deduction (RD), and End-to-End Rule Reasoning (E2E). Experiments on 11 frontier LLMs show that the highest RI and RD scores are only 62.47\% and 60.43\%, respectively, while E2E scores range from 26.97\% to 55.29\%. These results demonstrate that current LLM agents face substantial challenges in rule reasoning over complex scenarios. We make our code and dataset publicly available at \href{https://github.com/yuan247/RuleTrek}{RuleTrek}.
