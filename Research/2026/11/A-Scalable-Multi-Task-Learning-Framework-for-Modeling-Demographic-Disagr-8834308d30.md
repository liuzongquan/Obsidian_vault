---
title: "A Scalable Multi Task Learning Framework for Modeling Demographic Disagreements in Annotation Tasks"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21458"
tags: ["SAJ-MTL", "人口群体", "毒性检测"]
---

# A Scalable Multi Task Learning Framework for Modeling Demographic Disagreements in Annotation Tasks

论文提出Stakeholder-Aware联合多任务学习建模标注者人口群体分歧，在毒性检测提升群体级表现。

[阅读原文](https://arxiv.org/abs/2611.21458)

## 内容

arXiv:2611.21458v1 Announce Type: new
Abstract: Annotators from different demographic backgrounds often disagree in systematic ways due to varying lived experiences, cultural contexts, and their relationship to the content. When such disagreement occurs, one group's perspective may sometimes warrant prioritization because they hold an epistemically advantaged standpoint or bear greater stake in the outcome. For example, when assessing toxicity of posts on social media, it may be important to prioritize a targeted group's viewpoint. We propose a Stakeholder-Aware Joint Multi-Task Learning (SAJ-MTL) framework to jointly model demographic disagreement both across- and within- annotator groups. The model uses conditional gradient routing to handle sparsity induced by group-conditional labeling, and parameterization supports customized weighting of groups in different task settings. SAJ-MTL improves group-level performance in toxicity detection through better context-aware understanding of demographic-sensitive content. Only annotator group-membership information is required, which is more practical than existing methods requiring more privacy-invasive individual-level annotator details. Our scalable architecture is also computationally efficient to support large-scale deployment.
