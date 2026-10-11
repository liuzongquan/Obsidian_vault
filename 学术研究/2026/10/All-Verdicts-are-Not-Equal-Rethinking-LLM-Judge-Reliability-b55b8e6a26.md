---
title: "All Verdicts are Not Equal: Rethinking LLM Judge Reliability"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 85
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12083"
tags: ["LLM评审", "可靠性", "位置偏差"]
---

# All Verdicts are Not Equal: Rethinking LLM Judge Reliability

审计六个前沿LLM评审器可靠性，发现温度零下判定仍变、位置交换翻转多数结果，提出可信判定率。

[阅读原文](https://arxiv.org/abs/2610.12083)

## 内容

arXiv:2610.12083v1 Announce Type: cross
Abstract: LLM-as-a-Judge is the standard paradigm for NLP evaluation, yet its systemic reliability remains poorly understood despite being widely treated as a deterministic ground truth. We present a comprehensive reliability audit, stresstesting six frontier models across four benchmarks, five prompt formats, two presentation orders, three sampling temperatures, and ten repetitions per condition. Our empirical analysis reveals severe vulnerabilities: verdicts change across identical replications at temperature zero, position-order swaps flip the majority of verdicts on challenging tasks, and the most deterministic judge achieves perfect consistency by trivially repeating incorrect verdicts, agreeing with ground truth only 51% of the time. To formalize these multi-faceted failure modes, we introduce the trustworthy verdict rate (T ), a unified metric capturing the joint probability that an evaluation is reproducible, order-invariant, and accurate. UsingT , we derive a theoretical upper bound on accuracy imposed by position bias and show that reliability is item-specific rather than modellevel. Finally, we demonstrate that shifting from pairwise win-rate to holistic rubric scoring improves trustworthiness more than any single-format prompting intervention, offering an actionable framework for robust NLP evaluation.
