---
title: "Counting Clues: A Lightweight Probabilistic Baseline Can Match an LLM"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2512.12868"
tags: ["FBPR", "MedQA", "朴素贝叶斯"]
---

# Counting Clues: A Lightweight Probabilistic Baseline Can Match an LLM

提出基于概念-诊断共现统计的轻量排序器，在MedQA诊断题上与对应LLM相当并可互补融合。

[阅读原文](https://arxiv.org/abs/2512.12868)

## 内容

arXiv:2512.12868v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) excel on multiple-choice clinical diagnosis benchmarks, yet it is unclear how much of this performance reflects underlying probabilistic reasoning. We study this through questions from MedQA that ask for the most likely diagnosis. We introduce Frequency-Based Probabilistic Ranker (FBPR), a lightweight method that scores options with a smoothed Naive Bayes over concept-diagnosis co-occurrence statistics from a large corpus. When co-occurrence statistics are sourced from Dolma, the pretraining corpus for OLMo, and RedPajama, an open reproduction of the LLaMA pretraining-data recipe, FBPR achieves comparable performance to the corresponding LLMs. Furthermore, direct LLM inference and FBPR exhibit complementary strengths, correctly answering largely different subsets of questions with overlap barely above chance. Combining them with a simple hybrid method yields a notable gain over either method alone. These findings show that explicit probabilistic baselines can account for a substantial portion of the benchmark performance on diagnosis questions, while serving as historically grounded reference points and complementary signals for hybridization.
