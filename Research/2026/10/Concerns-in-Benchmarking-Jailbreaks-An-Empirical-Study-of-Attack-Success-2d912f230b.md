---
title: "Concerns in Benchmarking Jailbreaks: An Empirical Study of Attack Success Rates"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26595"
tags: ["越狱评测", "ASR指标", "StrongREJECT"]
---

# Concerns in Benchmarking Jailbreaks: An Empirical Study of Attack Success Rates

实证研究表明越狱攻击成功率高度依赖评测方式，同一攻击在关键词匹配为96.0%、在Qwen3评判仅2.7%。

[阅读原文](https://arxiv.org/abs/2610.26595)

## 内容

arXiv:2610.26595v1 Announce Type: cross
Abstract: Jailbreak methods are commonly compared using Attack Success Rate (ASR), but these comparisons depend on how responses are generated and judged. In this paper, we examine eight attacks against three open-weight language models using three evaluation procedures. Low-resource language attacks achieve a mean ASR of 96.0% under keyword matching but 2.7% under a Qwen3 evaluator following StrongREJECT scoring instructions. Changing the number and arrangement of attempts reverses the ranking of DeepInception and rewriting. In a separate experiment, sampling 100 responses for each unchanged request at Ollama's default temperature of 0.8 yields 100% ASR under keyword matching but 50% under the Qwen3 evaluator. Beyond evaluator sensitivity, these findings raise a safety concern: repeated sampling can expose residual unsafe behavior despite an initial refusal, suggesting probabilistic suppression rather than robust exclusion. We recommend explicit success definitions, matched response budgets, validated evaluators, and reporting cumulative failure under repeated interaction rather than relying on single-generation tests.
