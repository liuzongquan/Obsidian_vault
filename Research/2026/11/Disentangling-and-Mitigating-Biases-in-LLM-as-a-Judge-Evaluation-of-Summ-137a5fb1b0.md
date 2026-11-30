---
title: "Disentangling and Mitigating Biases in LLM-as-a-Judge Evaluation of Summaries"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37292"
tags: ["LLM-as-Judge", "摘要评测", "位置偏差"]
---

# Disentangling and Mitigating Biases in LLM-as-a-Judge Evaluation of Summaries

用200篇科学文章与四个LLM评审分析摘要评测偏差，长度与位置主导判定，加入Equal选项与反思可降44-65%顺序不一致。

[阅读原文](https://arxiv.org/abs/2611.37292)

## 内容

arXiv:2611.37292v1 Announce Type: cross
Abstract: Large language models (LLMs) increasingly both generate and evaluate summaries, but fair comparison is difficult because judge bias can dominate genuine quality differences. We summarize 200 recent Guardian Science articles with four open-weight LLMs and compare them with four LLM judges. Length dominates uncontrolled comparisons, with the longer summary winning 74% of decided pairs, a share that drops to 57% once a fixed length budget is enforced with Divide-Verify-Refine. Position then takes over - under forced choice, order-swapped comparisons flip on up to 53% of pairs, and the favored slot is the one adjacent to the article, surfacing as recency or primacy according to prompt layout - yet the pairs a judge flips on are only negligibly more similar than those it ranks consistently. This is consistent with position serving as a fallback when quality differences are difficult to distinguish. Combining an Equal option with reflection reduces total order disagreement by 44-65% in all eight judge-placement settings. These outcomes are label-free diagnostics of judge invariance. They measure self-consistency rather than agreement with human preference. Within this setting, they argue for designing LLM summarization evaluation jointly around candidate-side length control and order-swapped judge protocols combining an Equal option with reflection.
