---
title: "Bringing Up a Bilingual BabyLM: Investigating Multilingual Language Acquisition Using Small-Scale Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.29552"
tags: ["BabyLM", "双语习得", "GPT-2"]
---

# Bringing Up a Bilingual BabyLM: Investigating Multilingual Language Acquisition Using Small-Scale Models

用匹配单双语数据训练GPT-2，发现双语输入未造成第一语言明显延迟且能掌握第二语言。

[阅读原文](https://arxiv.org/abs/2603.29552)

## 内容

arXiv:2603.29552v3 Announce Type: replace-cross
Abstract: Multilingualism is incredibly common around the world, leading to many important theoretical and practical questions, including whether multilingual acquisition leads to delays in learning and whether there are better and worse ways to structure multilingual input. Many correlational studies address these questions, but it is surprisingly difficult to get definitive answers because children cannot be randomly assigned to be multilingual and data are typically not matched between languages. We create matched mono- and bilingual datasets using synthetic data and machine translation to simulate a variety of controlled exposure conditions, pairing English with Spanish, Chinese, and Dutch input. We train GPT-2 models on these datasets and evaluate their performance on perplexity, grammaticality, and semantic knowledge. Across model scales, measures, and languages, bilingual models perform similarly to monolingual models in the first language, but show strong performance in the second as well. Control experiments show that our findings hold on real-world language data and even on shuffled second-language input. These results suggest that there are no strong differences between different bilingual exposure regimes, and bilingual input poses no in-principle challenges for agnostic statistical learners.
