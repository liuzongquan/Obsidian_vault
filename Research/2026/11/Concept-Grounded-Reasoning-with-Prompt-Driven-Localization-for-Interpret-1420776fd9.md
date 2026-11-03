---
title: "Concept-Grounded Reasoning with Prompt-Driven Localization for Interpretable Structured Report Generation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.15334"
tags: ["CORAL", "概念瓶颈", "报告生成"]
---

# Concept-Grounded Reasoning with Prompt-Driven Localization for Interpretable Structured Report Generation

CORAL用提示驱动分割定位病灶并结合概念瓶颈属性，与掩码调制视觉特征一起生成结构化医学报告。

[阅读原文](https://arxiv.org/abs/2609.15334)

## 内容

arXiv:2609.15334v2 Announce Type: replace-cross
Abstract: Medical imaging modalities such as ultrasound and X-ray are widely used in clinical practice, where diagnosis follows a structured, evidence-driven workflow aligned with standardized criteria. While multimodal large language models (MLLMs) show promise for automated medical report generation, most existing systems rely on end-to-end multimodal fusion without modeling clinically defined intermediate attributes, leading to limited grounding and interpretability. To address this issue, we propose CORAL (COncept-grounded ReAsoning with Localization), a multimodal framework that integrates spatial grounding and concept-level supervision into a unified reasoning process. CORAL employs a prompt-driven medical segmentation model to localize lesions and predicts multi-class clinical attributes through a Concept Bottleneck module. The resulting textual concept tokens are combined with mask-modulated visual features within an MLLM to enable structured report generation and diagnostic prediction. Experiments on BUS-CoT and IU X-ray datasets demonstrate consistent improvements in diagnostic accuracy, concept consistency, and report quality over strong general-purpose and medical MLLMs, indicating that concept-grounded reasoning better aligns generation with clinical decision processes.
