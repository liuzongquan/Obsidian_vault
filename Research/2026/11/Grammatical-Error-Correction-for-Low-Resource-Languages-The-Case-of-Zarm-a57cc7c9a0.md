---
title: "Grammatical Error Correction for Low-Resource Languages: The Case of Zarma"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2410.15539"
tags: ["Zarma语", "语法纠错", "M2M100"]
---

# Grammatical Error Correction for Low-Resource Languages: The Case of Zarma

比较规则、MT和LLM做Zarma语法纠错，M2M100检测率95.82%、建议准确率78.90%。

[阅读原文](https://arxiv.org/abs/2410.15539)

## 内容

arXiv:2410.15539v4 Announce Type: replace
Abstract: Grammatical error correction (GEC) aims to improve text quality and readability. Previous work on the task focused primarily on high-resource languages, while low-resource languages lack robust tools. To address this shortcoming, we present a study on GEC for Zarma, a language spoken by over five million people in West Africa. We compare three approaches: rule-based methods, machine translation (MT) models, and large language models (LLMs). We evaluated GEC models using a dataset of more than 250,000 examples, including synthetic and human-annotated data. Our results showed that the MT-based approach using M2M100 outperforms others, with a detection rate of 95.82% and a suggestion accuracy of 78.90% in automatic evaluations (AE) and an average score of 3.0 out of 5.0 in manual evaluation (ME) from native speakers for grammar and logical corrections. The rule-based method was effective for spelling errors but failed on complex context-level errors. LLMs -- Gemma 2b and MT5-small -- showed moderate performance. Our work supports use of MT models to enhance GEC in low-resource settings, and we validated these results with Bambara, another West African language.
