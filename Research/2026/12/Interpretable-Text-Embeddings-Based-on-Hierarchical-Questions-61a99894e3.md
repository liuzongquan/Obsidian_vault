---
title: "Interpretable Text Embeddings Based on Hierarchical Questions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06402"
tags: ["层次问题", "可解释嵌入", "文本嵌入"]
---

# Interpretable Text Embeddings Based on Hierarchical Questions

用递归聚类与对比提示构建层次化是非问题嵌入，兼顾可解释性与任务性能。

[阅读原文](https://arxiv.org/abs/2611.06402)

## 内容

arXiv:2611.06402v2 Announce Type: replace
Abstract: QA-based text embeddings represent texts as vectors consisting of 1/0 answers to yes/no questions. Although these embeddings provide detailed information for interpretation and achieve high task performance, they often require humans to examine a large number of questions. Furthermore, the relationship between the number of questions and the appropriate level of question granularity has not been sufficiently studied. To address these challenges, we propose a method for constructing hierarchical questions for text embeddings. As the hierarchy deepens, questions become more specific and their number increases. During interpretation, we reduce the number of questions that humans need to examine by replacing questions at deeper levels with aligned questions at shallower levels. The question hierarchy is constructed through recursive clustering, contrastive prompting, and question alignment. Experimental results on general-purpose tasks show that our method improves interpretability while maintaining task performance. It is also found that, when only a limited number of questions are available, questions at shallower levels tend to achieve higher task performance than those at deeper levels, even with the same number of questions.
