---
title: "Knowing Without Naming: Availability Without Accessibility in Language Models, and the Tip-of-the-Tongue Talk That Misses It"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35380"
tags: ["舌尖现象", "词汇检索", "双语数据"]
---

# Knowing Without Naming: Availability Without Accessibility in Language Models, and the Tip-of-the-Tongue Talk That Misses It

构建2406个双语定义词项，发现语言模型存在可识别但难命名的“舌尖现象”。

[阅读原文](https://arxiv.org/abs/2611.35380)

## 内容

arXiv:2611.35380v1 Announce Type: cross
Abstract: When a word is on the tip of the tongue, people cannot recall it but can still recognize it and guess its first letter. Do language models have an analogous state, and do their own reports reveal it? We build a bilingual dataset of 2,406 definition-word items and test six open-weight models. Models persistently fail to name 15-29% of English and 57-72% of Chinese items, yet recognize most of these words in a multiple-choice test. Our central test is causal: after a model fails 21 times, giving the correct first letter or character raises production by 50 points in English (30 in Chinese) over a matched retry, while a wrong one pushes it below that retry. First-letter cues elicit real words but almost never pseudowords, and in English they favor the target over equally fitting decoys, though our controls cannot separate retrieval from constrained search; Chinese is a boundary case. We call this graded, cue-dependent availability. Models' self-reports do not separate recognition-positive from recognition-negative failures, whereas signals computed from the model tell failed from successful naming, two of them before any output. We release the dataset and code.
