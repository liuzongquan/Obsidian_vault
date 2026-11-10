---
title: "BharatSynthQA: A Context-Grounded Question Answering Dataset on Indian Temples and Religious Heritage"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11952"
tags: ["BharatSynthQA", "印度寺庙", "检索增强"]
---

# BharatSynthQA: A Context-Grounded Question Answering Dataset on Indian Temples and Religious Heritage

发布印度寺庙等宗教遗产的段落接地质问答数据集，保留98,677条问答对，五个LLM无原文时事实型F1仅0.18-0.30。

[阅读原文](https://arxiv.org/abs/2611.11952)

## 内容

arXiv:2611.11952v1 Announce Type: cross
Abstract: India's temples and other places of worship are among its richest repositories of cultural heritage, bringing together religious tradition, history, architecture, and art. Due to the widespread curiosity, people increasingly turn to Artificial Intelligence (AI) assistants for information about them. Current models are rarely trained or evaluated on this domain. We present BharatSynthQA, a passage grounded question answering (QA) dataset focused on Indian temples, which also covers other religious sites connected to them. Our pipeline crawls Wikipedia from topics seeded by authentic heritage sources, filters articles for topical relevance, and locations in India. Further it generates Boolean, factoid, and explanatory QA pairs with a fewshot prompted LLM. An LLM judge filters the pairs on answer correctness, retaining 98,677 of 131,494 generated pairs. Additionally, 300 human-annotated pairs are released separately as a reference set. Human evaluation of the subsample of this dataset showed 89.83% of the questions were formed correctly. Benchmarking five current LLMs shows that factoid token F1 is only 0.18-0.30 without the source passage but 0.73-0.77 with it, indicating that this domain is poorly captured in model knowledge. The dataset is available at https://huggingface.co/datasets/theshivam7/bharatsynth-qa to support research on culturally grounded QA and retrieval-augmented generation for Indian heritage.
