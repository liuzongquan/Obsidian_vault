---
title: "Linear Representations of Hierarchical Concepts in Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.07886"
tags: ["LHE", "层级概念", "线性表示"]
---

# Linear Representations of Hierarchical Concepts in Language Models

提出线性层级编码LHE，在4个模型5个领域验证父子概念关系可线性解码且干预可因果操控预测。

[阅读原文](https://arxiv.org/abs/2604.07886)

## 内容

arXiv:2604.07886v4 Announce Type: replace
Abstract: Prior work on hierarchical representations in language models (LMs) has focused on static unembedding representations and single-token concepts. To examine hierarchical representations across intermediate layers and for multi-token entities, we extend the analytical approach of Chanin et al. (2024) to entire concept hierarchies. We refer to this analytical setup as Linear Hierarchical Encoding (LHE). Across four LMs and five domains (locations, persons, organizations, organisms, and research topics), parent--child relations are linearly decodable, and interventions along the extracted directions can causally steer predictions. The behaviorally relevant information is concentrated in relatively low-dimensional, domain-specific subspaces, yet their internal organization is similar across domains. Finally, editing only a direct-parent relation can produce hierarchy-consistent changes and preservation effects in predictions about higher ancestors, although success varies across domains and models. These results show that LMs instantiate concept hierarchies in distinct subspaces with similar geometry, and that these representations can influence hierarchical predictions.
