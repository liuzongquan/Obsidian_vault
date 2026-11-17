---
title: "Analysis of Inverse Relation Directionality in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.03512"
tags: ["逆向关系", "方向语义", "基准测试"]
---

# Analysis of Inverse Relation Directionality in Large Language Models

构建5457条实例的逆向关系基准，发现LLM在方向相关语义上存在系统性不对称。

[阅读原文](https://arxiv.org/abs/2608.03512)

## 内容

arXiv:2608.03512v2 Announce Type: replace
Abstract: Large language models (LLMs) have achieved strong performance on text-to-knowledge graph generation and related tasks. Nevertheless, it is still unclear whether they accurately model the direction-dependent semantics of inverse relations, in which reversing the order of the arguments alters the meaning of a relation (e.g., \textit{mother} versus \textit{child}). To the best of our knowledge, this work presents the first systematic study of inverse relation directionality in LLMs, using a benchmark consisting of 5,457 instances spanning 27 distinct inverse relation labels. We evaluate five open-source LLMs under a multiple-choice prompting framework and further examine the influence of relation descriptions and entity representations by substituting the original entities with synthetic and masked entities. Our findings reveal systematic asymmetries in inverse relation classification across LLMs, indicate that relation descriptions do not consistently improve performance, and show that model performance can be sensitive to variations in entity representations.
