---
title: "Gold vs.~Translation: Are We Measuring Language, Knowledge, or Locality in Translated Benchmarks?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38788"
tags: ["翻译基准", "MMLU", "效度"]
---

# Gold vs.~Translation: Are We Measuring Language, Knowledge, or Locality in Translated Benchmarks?

比较DeepL翻译版MMLU与六种原生基准，发现代理效度取决于内容重叠，本地知识难以被代理。

[阅读原文](https://arxiv.org/abs/2610.38788)

## 内容

arXiv:2610.38788v1 Announce Type: new
Abstract: Translated versions of English-origin benchmarks such as MMLU are widely used to evaluate large language models in non-English languages, yet it remains unclear whether they measure the same constructs as natively created benchmarks. We frame this as a proxy validity question and compare DeepL-translated MMLU proxies against six native benchmarks in seven pairings across five Nordic and Baltic languages, evaluating 29 models on each pairing. Beyond ranking agreement, we test incremental proxy validity: does the translated score add predictive value for native performance after controlling for model size and language proficiency? Proxy validity varies substantially across benchmark pairings. Applying the same robustness criteria to all seven pairings, we find four robust effects, two marginal effects, and one null result. The strongest evidence occurs for curriculum-overlap benchmarks such as Skolprov ($\Delta R^2$=.128, 95% CI [.038,.253]), whereas translated MMLU provides no significant incremental value for Sweden-specific factual knowledge in SwedishFacts (p=.242). Because SwedishFacts is also the only open-ended benchmark, we cannot fully separate the effects of local content and response format. Overall, the results indicate a clear pattern: translated benchmarks provide a better proxy when their source content overlaps with the native evaluation target, while locally anchored knowledge is less reliably captured.
