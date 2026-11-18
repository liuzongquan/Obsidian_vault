---
title: "The Shared Word: Evaluating Language Models on Dutch Word Puzzles"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22935"
tags: ["TSW-NL", "荷兰语", "词谜基准"]
---

# The Shared Word: Evaluating Language Models on Dutch Word Puzzles

发布荷兰语词谜基准TSW-NL，GPT-5.6 Sol达88.8%，开源权重最好模型仅39.3%。

[阅读原文](https://arxiv.org/abs/2611.22935)

## 内容

arXiv:2611.22935v1 Announce Type: new
Abstract: Many LLM benchmarks for languages other than English are translated, multiple-choice, or difficult to score automatically. We introduce The Shared Word (TSW-NL), a Dutch benchmark built around four core principles: it is language-specific, open-vocabulary, human-curated, and deterministically scored. Each puzzle gives three clues that describe different senses or uses of the same Dutch word. The clues are individually ambiguous, requiring the solver to combine evidence across multiple clues. We construct the benchmark from Dutch Wikipedia disambiguation pages, followed by automatic filtering and extensive manual curation. The final dataset contains 222 instances, with three independent human answers per test item. The task is clearly challenging: scores in our human study range from 49.5% to 61.0% and the highest-scoring open-weight model we tested reaches only 39.3%. Many others even score below 20%. At the same time, closed-source models show great progress: GPT-4.1 (April 2025) scores 59.2%, whereas GPT-5.6 Sol with max reasoning scores 88.8%. We believe this task provides a useful addition to Dutch model evaluation, plus a clear recipe that can be applied to construct a similar benchmark for other languages.
