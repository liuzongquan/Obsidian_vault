---
title: "ReasonXL: A Large-Scale Corpus for Language-Specific Reasoning in LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.12378"
tags: ["ReasonXL", "多语言推理", "2.5M语料"]
---

# ReasonXL: A Large-Scale Corpus for Language-Specific Reasoning in LLMs

发布ReasonXL，五种语言各250万条跨域推理轨迹，SFT+RLVR实现目标语言推理。

[阅读原文](https://arxiv.org/abs/2604.12378)

## 内容

arXiv:2604.12378v2 Announce Type: replace
Abstract: Despite advances in multilingual capabilities, most large language models (LLMs) remain English-centric in their training and, crucially, in the reasoning traces they produce: even for non-English problems, they predominantly reason in English, leaving non-English users with intermediate reasoning they cannot follow. We address this disparity with two contributions. \*\*(a)\*\* We introduce $\texttt{ReasonXL}$, the first large-scale parallel corpus of cross-domain reasoning traces in five European languages (English, German, French, Italian, and Spanish): over 2.5M aligned samples (11B tokens) per language, each comprising prompt, reasoning trace, and final output, enabling direct supervision of language-specific reasoning. \*\*(b)\*\* Using $\texttt{ReasonXL}$, we demonstrate that LLMs can be adapted to reason entirely in a target language through a simple two-stage pipeline of supervised fine-tuning (SFT) and reinforcement learning with verifiable rewards (RLVR), matching or exceeding the base models' English-reasoning performance in two of four languages and recovering most of it in the remaining two.
