---
title: "InFi-Check: Interpretable and Fine-Grained Fact-Checking of LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.06666"
tags: ["InFi-Check", "事实核查", "细粒度错误"]
---

# InFi-Check: Interpretable and Fine-Grained Fact-Checking of LLMs

提出InFi-Check数据管线与InFi-Checker，联合输出证据、细粒度错误类型、理由和更正。

[阅读原文](https://arxiv.org/abs/2601.06666)

## 内容

arXiv:2601.06666v2 Announce Type: replace-cross
Abstract: Large language models (LLMs) often hallucinate, yet most existing fact-checking methods treat factuality evaluation as a binary classification problem, offering limited interpretability and failing to capture fine-grained error types. In this paper, we introduce InFi-Check, a framework for interpretable and fine-grained fact-checking of LLM outputs. Specifically, we first propose a controlled data synthesis pipeline that generates high-quality data featuring explicit evidence, fine-grained error type labels, justifications, and corrections. Based on this, we further construct large-scale training data and a manually verified benchmark InFi-Check-FG for fine-grained fact-checking of LLM outputs. Building on these high-quality training data, we further propose InFi-Checker, which can jointly provide supporting evidence, classify fine-grained error types, and produce justifications along with corrections. Experiments show that InFi-Checker achieves state-of-the-art performance on InFi-Check-FG and strong generalization across various downstream tasks, significantly improving the utility and trustworthiness of factuality evaluation.
