---
title: "From Documents to Spans: Span-Centric Learning for LLM-based Explainable Medical Coding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.15270"
tags: ["SCL", "医学编码", "跨度学习"]
---

# From Documents to Spans: Span-Centric Learning for LLM-based Explainable Medical Coding

提出Span-Centric Learning，将医学编码知识获取与应用分离，8B模型仅用248文档即超SOTA。

[阅读原文](https://arxiv.org/abs/2603.15270)

## 内容

arXiv:2603.15270v3 Announce Type: replace-cross
Abstract: Medical coding, which assigns standardized ICD codes to clinical documents, is a fundamental yet challenging task in modern healthcare. It requires extensive knowledge of a large code space and the ability to identify and interpret sparse supporting evidence in long, noisy clinical documents. Most existing methods rely on document-level supervision, which provides limited guidance on supporting evidence and insufficient training signals for rare codes. To address these limitations, we propose Span-Centric Learning (SCL), which separates coding knowledge acquisition from its application in full documents. SCL first learns coding knowledge from short spans, then learns to use this knowledge in full documents from a small set of annotated data. Experiments show that, our approach enables an 8B LLM to surpass state-of-the-art methods using only 248 complete documents for training. It also provides explicit supporting evidence for each predicted code, with strong alignment to human annotations. Further analysis shows that the model can learn knowledge of codes absent from documents through spans and apply that knowledge to full documents.
