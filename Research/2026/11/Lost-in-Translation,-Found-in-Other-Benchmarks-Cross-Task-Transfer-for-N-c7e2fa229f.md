---
title: "Lost in Translation, Found in Other Benchmarks: Cross-Task Transfer for Natural Language Inference"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37176"
tags: ["NLI", "希伯来语", "跨任务迁移"]
---

# Lost in Translation, Found in Other Benchmarks: Cross-Task Transfer for Natural Language Inference

提出用目标语言已有标注任务重构NLI基准，构建16.1万训练与1.26万测试对的希伯来语HENTAILMENT。

[阅读原文](https://arxiv.org/abs/2611.37176)

## 内容

arXiv:2611.37176v1 Announce Type: new
Abstract: Natural language inference (NLI) is widely used to evaluate language understanding, yet evaluation in many mid- and low-resource languages still relies on benchmarks translated from English. Although translation enables cross-lingual comparison, it may fail to reflect the native linguistic and cultural nuances. We propose an alternative: construct NLI benchmarks by repurposing existing annotated tasks in the target language, rather than translating English NLI examples. Our pipeline synthesizes premise-hypothesis pairs from native task annotations, generates rule-based contradictions filtered by an LLM, and selects neutral pairs using semantic similarity. Applying this approach to five existing Hebrew datasets, we introduce HENTAILMENT, a native Hebrew NLI benchmark comprising 161K training and development pairs and 12.6K test pairs. We use it to examine transfer between native and translated NLI data in both directions. Fine-tuning on HENTAILMENT improves performance on translated HebNLI across three of the five source datasets. Conversely, fine-tuning on translated NLI improves performance on HENTAILMENT for weaker LLMs, but degrades performance for the strongest models, with losses concentrated on neutral examples. This asymmetric transfer shows that translated and native NLI data are not reliable substitutes for one another. Our approach reuses existing task annotations and is designed to generalize beyond Hebrew, offering a practical path toward native-language NLI benchmarks without translating English evaluation suites.
