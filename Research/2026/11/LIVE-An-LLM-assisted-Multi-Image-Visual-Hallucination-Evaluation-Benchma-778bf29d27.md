---
title: "LIVE: An LLM-assisted Multi-Image Visual Hallucination Evaluation Benchmark"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35892"
tags: ["LIVE", "多图幻觉", "LVLM"]
---

# LIVE: An LLM-assisted Multi-Image Visual Hallucination Evaluation Benchmark

论文推出LIVE多图视觉幻觉评测基准，含逾4.2万道判断题及多粒度评估协议，发现幻觉率随目标图像数量增加而放大。

[阅读原文](https://arxiv.org/abs/2611.35892)

## 内容

arXiv:2611.35892v1 Announce Type: new
Abstract: Despite remarkable progress in Large Vision-Language Models (LVLMs), visual hallucination evaluation remains predominantly focused on single-image scenarios, leaving multi-image contexts largely underexplored. In this work, we identify two key challenges in multi-image hallucination evaluation: (1) context-dependent hallucination patterns, where LVLMs are prone to content confusion across similar images in Uniform Image Contexts (UIC) but suffer from content interference across heterogeneous visual cues in Diverse Image Contexts (DIC); and (2) incomplete evaluation coverage, where traditional single-query methods struggle to evaluate multi-image understanding systematically across different subset sizes. To address these issues, we introduce LIVE, an LLM-assisted multi-Image Visual hallucination Evaluation benchmark. For challenge (1), LIVE curates over 42k yes/no questions covering both UIC and DIC scenarios across six visual recognition tasks, ranging from low-level perception to high-level cognition. For challenge (2), we propose a Multi-granularity Assessment Protocol (MAP) to measure hallucination rates across varying numbers of target images. Experiments on various LVLMs demonstrate distinct performance variations between UIC and DIC scenarios. Moreover, MAP reveals that hallucination rates amplify with increasing image quantities, exposing failure modes overlooked by single-query evaluations. This provides a practical foundation for understanding and diagnosing multi-image hallucinations.
