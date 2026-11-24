---
title: "Learning how to Forget: Fine-tuning for Long-Context Sparse Attention"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.19920"
tags: ["稀疏注意力", "KV缓存", "微调"]
---

# Learning how to Forget: Fine-tuning for Long-Context Sparse Attention

提出适用于任意KV缓存策略的稀疏注意力微调方法，单张A100即可运行，模型可与策略共同适应并常优于精确注意力训练。

[阅读原文](https://arxiv.org/abs/2608.19920)

## 内容

arXiv:2608.19920v3 Announce Type: replace
Abstract: A lot of prior work addressed key-value (KV) cache selection and compression by sparse attention to enable long-context inference for transformer language models without excessive hardware budgets. We provide a new method for fine-tuning models with sparse attention. It works for any KV cache policy, runs on a moderate hardware budget (e.g., a single Nvidia A100 GPU with 40 GB RAM), and allows the model to co-adapt with the policy, often outperforming models trained with exact attention (sequence parallelism). We also provide an efficient implementation of H2O sparse attention (the leading policy in our experiments) with dedicated scaled dot product attention kernel support. KeysAndValues (https://github.com/awslabs/keys\_values), a new open source library for long-context inference and fine-tuning, provides easy-to-use and performant code for all methods discussed here.
