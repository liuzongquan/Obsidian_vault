---
title: "Differentiable Faithfulness Alignment for Cross-Model Circuit Transfer"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.24302"
tags: ["DFA", "电路迁移", "机制可解释"]
---

# Differentiable Faithfulness Alignment for Cross-Model Circuit Transfer

提出可微忠实度对齐DFA，将小模型电路节点重要性映射到大模型，在Llama-3与Qwen-2.5六个任务上验证跨模型电路迁移的有效性与局限。

[阅读原文](https://arxiv.org/abs/2604.24302)

## 内容

arXiv:2604.24302v2 Announce Type: replace
Abstract: Mechanistic interpretability has made it possible to localize circuits underlying specific behaviors in language models, but existing methods are expensive, model-specific, and difficult to scale to larger architectures. We introduce Differentiable Faithfulness Alignment (DFA), a framework that transfers circuit information from a smaller source model to a larger target model through a learned differentiable alignment. DFA projects source-model node importance scores into the target model and trains this mapping with a soft faithfulness objective, avoiding full circuit discovery on the target model. We evaluate DFA on Llama-3 and Qwen-2.5 across six tasks spanning factual retrieval, multiple-choice reasoning, and arithmetic. The strongest results occur when transferring from Llama-3 1B to 3B, where aligned circuits are often competitive with direct node attribution and zero-shot transfer remains effective. Recovery weakens for larger source--target gaps and is substantially lower on Qwen-2.5, suggesting that transfer becomes harder as architectural and scaling differences increase. Overall, DFA consistently outperforms simple baselines and, in some settings, recovers target-model circuits with faithfulness comparable to or stronger than direct attribution. These results suggest that smaller models can provide useful mechanistic priors for larger ones, while highlighting both the promise and the limits of node-level cross-model circuit alignment.
