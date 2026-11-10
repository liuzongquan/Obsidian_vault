---
title: "Process then Retrieve: Investigating the Origins of the Modality Gap in Vision-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09897"
tags: ["模态鸿沟", "视觉语言模型", "信息密度"]
---

# Process then Retrieve: Investigating the Origins of the Modality Gap in Vision-Language Models

论文分析视觉语言模型模态鸿沟成因，指出文本token语义密度远低于视觉token，使早期层优先处理文本表示。

[阅读原文](https://arxiv.org/abs/2611.09897)

## 内容

arXiv:2611.09897v1 Announce Type: cross
Abstract: Understanding the origins of the modality gap in vision language models remains a significant challenge. This work investigates whether differences in information density between modality specific tokens at the embedding layer contribute to this imbalance. We show that text tokens enter the model with much lower semantic density than visual tokens, driving early layers to focus on processing text representations before combining them with vision. Through mechanistic analysis, we demonstrate that replacing vision token positions with their semantically closest text token counterparts elicits increased attention to those positions in early layers. These findings provide a foundation for addressing the modality gap and provide insight to improve multimodal reasoning in VLM architectures.
