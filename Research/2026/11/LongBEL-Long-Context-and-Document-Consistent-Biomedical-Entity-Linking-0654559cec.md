---
title: "LongBEL: Long-Context and Document-Consistent Biomedical Entity Linking"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.13451"
tags: ["LongBEL", "生物医学实体链接", "文档级一致"]
---

# LongBEL: Long-Context and Document-Consistent Biomedical Entity Linking

文档级生成式实体链接框架，用交叉验证预测记忆减少级联误差，在五个多语基准上优于句级基线。

[阅读原文](https://arxiv.org/abs/2605.13451)

## 内容

arXiv:2605.13451v2 Announce Type: replace
Abstract: Biomedical entity linking maps textual mentions to concepts in structured knowledge bases such as UMLS or SNOMED CT. Most existing systems link each mention independently, using only the mention or its surrounding sentence. This ignores dependencies between mentions in the same document and can lead to inconsistent predictions, especially when the same concept appears under different surface forms. We introduce LongBEL, a document-level generative framework that combines full-document context with a memory of previous predictions. To make this memory robust, LongBEL is trained with cross-validated predictions rather than gold labels, reducing the mismatch between training and inference and limiting cascading errors. Experiments on five biomedical benchmarks across English, French, and Spanish show that LongBEL improves over sentence-level generative baselines, with the largest gains on datasets where concepts frequently recur within documents. An ensemble of local, global, and memory-based variants achieves the best results across all benchmarks. Further analysis shows that the largest gains occur on recurring concepts, suggesting that LongBEL mainly improves document-level consistency rather than isolated mention disambiguation.
