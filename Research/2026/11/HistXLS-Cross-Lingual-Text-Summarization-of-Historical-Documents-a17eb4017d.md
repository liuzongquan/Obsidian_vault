---
title: "HistXLS: Cross-Lingual Text Summarization of Historical Documents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37746"
tags: ["HistXLS", "拉丁文摘要", "Qwen2.5"]
---

# HistXLS: Cross-Lingual Text Summarization of Historical Documents

为约2600份拉丁特许状生成德语摘要，微调Qwen2.5-72B综合评分最佳，8B模型胜过70B少样本。

[阅读原文](https://arxiv.org/abs/2611.37746)

## 内容

arXiv:2611.37746v1 Announce Type: cross
Abstract: An edition of approximately 2,600 medieval Latin charters issued by Emperor Frederick~II (1194--1250) requires \emph{Kopfregesten}---standardized single-sentence German summaries following strict diplomatic rules. Writing them manually demands senior Latin scholars and remains a major bottleneck in the multi-decade project. We investigate the potential of large language models (LLMs) for this low-resource cross-lingual summarization task, comparing few-shot prompting, modular translation/summarization pipelines, and parameter-efficient end-to-end finetuning across encoder--decoder and decoder-only architectures ranging from 0.3B to 72B parameters. To assess quality beyond standard NLP metrics, we develop an evaluation framework that aggregates 14 metrics across five equally weighted categories into a composite score in $[0,1]$, using an LLM-as-a-Judge to verify the diplomatic rules that surface-level metrics miss. A finetuned Qwen2.5-72B achieves the best overall score, and a finetuned 8B model surpasses the strongest 70B few-shot result; nevertheless, guideline-explicit few-shot prompting remains a competitive training-free baseline for large models, but it fails for small ones. Modular pipelines perform substantially worse: first-stage errors propagate irreversibly, as the second stage never attends to the original source. The finetuned small models (3B--8B) run on consumer hardware, making them deployable in a resource-constrained workflow as draft-generation tools with expert review.
