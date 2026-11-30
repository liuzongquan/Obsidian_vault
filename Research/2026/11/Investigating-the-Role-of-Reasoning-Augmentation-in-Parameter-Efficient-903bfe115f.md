---
title: "Investigating the Role of Reasoning Augmentation in Parameter-Efficient Fine-Tuning for Implicit Sentiment Analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36255"
tags: ["隐式情感分析", "LoRA", "推理增强"]
---

# Investigating the Role of Reasoning Augmentation in Parameter-Efficient Fine-Tuning for Implicit Sentiment Analysis

用Gemma-7B与LoRA结合GPT-4o蒸馏的语言学理由增强隐式情感分析，发现主观与客观领域效果相反。

[阅读原文](https://arxiv.org/abs/2611.36255)

## 内容

arXiv:2611.36255v1 Announce Type: new
Abstract: Implicit Sentiment Analysis (ISA) demands complex reasoning often absent in standard supervised models. This paper explores the potential of parameter-efficient fine-tuning (PEFT) for ISA using Gemma-7B with Low-Rank Adaptation (LoRA). We introduce a reasoning-aware framework that augments training with structured linguistic rationales distilled from GPT-4o. Experiments on SemEval-2014 benchmarks demonstrate that our framework significantly outperforms BERT-based and prompt-based baselines, achieving parity with 11B-parameter models. Crucially, we identify a domain dependency: while reasoning augmentation enhances performance in subjective contexts (Restaurant) by bridging semantic gaps, it can introduce detrimental noise in objective technical domains (Laptop) through the over-interpretation of factual specifications.
