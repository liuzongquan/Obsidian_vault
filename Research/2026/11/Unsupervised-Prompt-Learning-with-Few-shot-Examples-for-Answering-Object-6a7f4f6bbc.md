---
title: "Unsupervised Prompt Learning with Few-shot Examples for Answering Objective Questions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2410.03124"
tags: ["UFPL", "提示学习", "客观题问答"]
---

# Unsupervised Prompt Learning with Few-shot Examples for Answering Objective Questions

提出无监督少样本提示学习UFPL，联合优化提示与伪监督，在客观题问答与分子优化任务上有效。

[阅读原文](https://arxiv.org/abs/2410.03124)

## 内容

arXiv:2410.03124v3 Announce Type: replace
Abstract: Large language models (LLMs) have been highly successful on diverse tasks, while some applications require specialized models to meet stricter accuracy or latency needs; here we focus on objective question answering, a widely encountered and important real-world setting. Most existing methods require parameter retraining or human supervision, both entailing high computational and data collection burdens. To handle these challenges, a direct approach is to generate ``high-confidence'' data from downstream tasks and use them for prompt learning or in-context learning to refine pseudo-supervision. We consider combining both approaches for better performance, but naively learning the prompt first and selecting pseudo supervised examples only at inference creates a mismatch between training and use. In this paper, we propose unsupervised few-shot prompt learning (UFPL), which jointly learns the prompt and refines the pseudo-supervision. The learning objective aligns prompt training with usage by requiring the learned prompt to produce consistent answers when pseudo-supervised data are used as in-context examples. We optimize the prompt by using textual feedback to propose prompt updates, and iteratively refine the prompt and the pseudo supervision. In a binary classification model, we give a sufficient condition for one prompt update with pseudo-labeled demonstrations to improve expected accuracy across the dataset. Empirical results on diverse benchmarks and a real world molecule optimization task show its effectiveness.
