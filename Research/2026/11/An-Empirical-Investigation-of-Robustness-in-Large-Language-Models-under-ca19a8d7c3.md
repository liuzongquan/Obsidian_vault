---
title: "An Empirical Investigation of Robustness in Large Language Models under Tabular Distortions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.05009"
tags: ["表格QA", "失真鲁棒性", "GPT-5.4"]
---

# An Empirical Investigation of Robustness in Large Language Models under Tabular Distortions

在506个失真表格问答样本上评测LLM鲁棒性，GPT-5.4与Opus-4.6仅68%准确率，微调后可自主修复失真表。

[阅读原文](https://arxiv.org/abs/2601.05009)

## 内容

arXiv:2601.05009v2 Announce Type: replace
Abstract: Distortions are a natural consequence of tables collected from real-world sources, where scraping, extraction, or manual intervention can introduce semantic and structural inconsistencies. Humans can often identify and mentally correct such errors autonomously before reasoning over the data. In this work, we investigate whether Large Language Models (LLMs) possess a similar capability by evaluating them on 506 distorted table question answering (TQA) samples derived from canonical tables. Our findings reveal systematic weaknesses in current LLM pre-training paradigms, where models exhibit a strong inductive bias toward assuming tables are well-formed, often overlooking distortions or discarding inconsistent entries instead of repairing them. Even frontier models like GPT-5.4 and Opus-4.6 achieve only 68% accuracy under distortion. While distortion-aware prompting partially mitigates these failures, errors persist. Through lightweight finetuning, we demonstrate that models can learn to autonomously detect and repair human-recoverable distorted tables.
