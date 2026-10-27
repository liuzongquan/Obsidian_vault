---
title: "High Scores, Hidden Failures: Evaluating Codebook-Based LLM Content Analysis"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.35179"
tags: ["内容分析", "失效模式", "编码本"]
---

# High Scores, Hidden Failures: Evaluating Codebook-Based LLM Content Analysis

对四个数据集五个模型的LLM编码流水线做系统扰动分析，发现高聚合分数下存在标签级差异、跨运行不稳定与解释偏移等隐藏失效模式。

[阅读原文](https://arxiv.org/abs/2610.35179)

## 内容

arXiv:2610.35179v1 Announce Type: new
Abstract: Large language models (LLMs) are increasingly used for codebook-based content analysis in computational social science, where codebooks translate theoretical concepts into labeling schemes. While prior work reports strong predictive performance, it remains unclear whether these systems produce reliable and robust text annotations. We conduct a large-scale empirical failure-mode analysis of LLM-based coding pipelines across four datasets and five models by systematically evaluating their stability, robustness, and conceptual validity under controlled perturbations, domain shifts, and optimization procedures. We uncover multiple failure modes that are largely invisible under standard metrics, showing that high aggregate scores frequently coexist with severe label-level disparities, instability across runs, domain sensitivity, and shifts in label interpretation. Importantly, these failure modes persist under widely used optimization strategies and remain largely invisible under standard metrics such as accuracy and micro-F1. Our results demonstrate that current LLM-based coding pipelines cannot be treated as stable measurement tools without targeted validation beyond aggregate performance.
