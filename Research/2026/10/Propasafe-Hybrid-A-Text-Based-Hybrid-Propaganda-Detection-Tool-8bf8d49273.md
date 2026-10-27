---
title: "Propasafe-Hybrid: A Text-Based Hybrid Propaganda Detection Tool"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33464"
tags: ["宣传检测", "混合检测器"]
---

# Propasafe-Hybrid: A Text-Based Hybrid Propaganda Detection Tool

论文提出Propasafe-Hybrid句级宣传识别系统，融合微调Transformer分类器与LLM手法分类并输出解释，通过成本感知预过滤仅将高概率句子送入LLM。

[阅读原文](https://arxiv.org/abs/2610.33464)

## 内容

arXiv:2610.33464v1 Announce Type: new
Abstract: Propagandistic content increasingly circulates through online news and social media, where readers often encounter it with limited scrutiny, highlighting the need for reliable and fine-grained detection. This paper introduces Propasafe-Hybrid, a sentence-level system that integrates a fine-tuned transformer classifier with LLM-based technique classification to identify, label, and explain specific propaganda strategies. The pipeline generates actionable outputs, including highlighted sentences, technique assignments, and concise rationales, so users can immediately understand why a sentence was flagged and how each label was determined. To control inference cost, Propasafe-Hybrid employs a cost-aware pre-filtering stage that forwards only high-likelihood sentences to LLMs, reducing token usage while preserving the underlying decision logic. Together, these design choices enhance the explainability, efficiency, and practical usability of sentence-level propaganda detection in real-world news environments.
