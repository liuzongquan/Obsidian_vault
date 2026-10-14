---
title: "LIFT: Likelihood-Based Intervention Faithfulness Training"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2509.13334"
tags: ["LIFT", "CoT忠实性", "因果干预"]
---

# LIFT: Likelihood-Based Intervention Faithfulness Training

提出LIFT自动评分推理步骤因果影响，微调提升CoT忠实性且精度相当。

[阅读原文](https://arxiv.org/abs/2509.13334)

## 内容

arXiv:2509.13334v2 Announce Type: replace
Abstract: Chain-of-thought (CoT) reasoning improves LLM accuracy on complex tasks, but CoTs are often unfaithful; that is, the model does not rely on the stated reasoning steps to produce its answer. Existing methods to improve faithfulness require human annotations. We propose LIFT, which automatically scores each reasoning step by its causal influence: we replace it with a domain-matched but irrelevant fact and measure the drop in answer log-probability. We fine-tune on high-scoring CoT traces where interventions successfully disrupted reasoning, jointly optimizing for faithfulness and accuracy. LIFT improves faithfulness across three models (Mistral-7B-Instruct, Qwen3-8B, and Qwen3-4B-Instruct) and three benchmarks, with accuracy comparable to a model fine-tuned solely for accuracy.
