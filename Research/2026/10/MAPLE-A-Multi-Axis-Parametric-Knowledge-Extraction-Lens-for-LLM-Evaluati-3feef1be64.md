---
title: "MAPLE: A Multi-Axis Parametric Knowledge Extraction Lens for LLM Evaluation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19827"
tags: ["MAPLE", "知识抽取", "OLMo2"]
---

# MAPLE: A Multi-Axis Parametric Knowledge Extraction Lens for LLM Evaluation

提出MAPLE框架，从表层、概率与采样外三层分解知识抽取增强技术的答案恢复与破坏效应，统一评估六种技术。

[阅读原文](https://arxiv.org/abs/2610.19827)

## 内容

arXiv:2610.19827v1 Announce Type: cross
Abstract: LLMs absorb vast knowledge from training data, yet their inherently probabilistic nature offers no guarantee that this knowledge will surface in their outputs. To bridge this gap, Knowledge Extraction Enhancement (KEE) techniques such as activation steering, decoding adjustments, and prompting modify inference, potentially reinforcing existing predictions or surfacing less accessible answers. Yet their evaluations centered on aggregate accuracy, which obscures diverse effects by collapsing recovered failures and disrupted successes into a single score. We introduce MAPLE, a unified framework for characterizing how KEE techniques affect parametric knowledge extraction. Its diagnostic metrics disentangle these effects at the surface, probability, and beyond-sampling levels by measuring answer recovery and disruption, gold-token rank shifts on unrecovered failures, and recovery of answers missed by fixed-budget sampling. We evaluate six KEE techniques spanning decoding, activation steering, and prompting across three model families: OLMo2, Qwen2.5, and Llama3. Our analysis reveals distinct effects and trade-offs across techniques, highlighting the value of MAPLE for understanding and comparing KEE beyond aggregate accuracy.
