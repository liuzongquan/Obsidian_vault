---
title: "CytoAgent: An Agentic AI System Integrating Multiple Diagnostic Tools for Pulmonary Cytology"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01018"
tags: ["CytoAgent", "肺细胞学", "人机协同"]
---

# CytoAgent: An Agentic AI System Integrating Multiple Diagnostic Tools for Pulmonary Cytology

提出CytoAgent，整合三个诊断工具并检查结果一致性，被判不一致的样本85.3%含分类错误。

[阅读原文](https://arxiv.org/abs/2612.01018)

## 内容

arXiv:2612.01018v1 Announce Type: new
Abstract: Deep learning-based image classification and cytological finding generation have been investigated to support pulmonary cytology diagnosis. We propose CytoAgent, an AI agent system integrating three diagnostic support tools for benign-malignant classification, lung cancer subtype classification, and cytological finding generation. Its Agent Controller comprises hard-coded logic (HCL) for workflow management and a local large language model (LLM) for reasoning and decision-making. Rather than analyzing images directly, the LLM selects tools based on their outputs, interprets generated cytological findings, and assesses consistency with classification results. A human-in-the-loop mechanism escalates inconsistent results to an expert and directs consistent results to routine final review. Using 1,059 paired pulmonary cytology images and finding descriptions from 279 cases, we trained the diagnostic support tools and evaluated the system. Without additional training, Qwen3.5 27B and Qwen3.8 27B correctly performed finding interpretation and consistency assessment for all evaluated cases. With Qwen3.8 27B, 85.3% of images judged inconsistent contained classification errors. These results suggest that CytoAgent may support expert review in pulmonary cytology by coordinating diagnostic tools and identifying inconsistencies among their outputs.
