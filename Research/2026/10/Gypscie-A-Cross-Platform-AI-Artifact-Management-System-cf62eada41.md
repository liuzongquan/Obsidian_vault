---
title: "Gypscie: A Cross-Platform AI Artifact Management System"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.10311"
tags: ["AI资产管理", "知识图谱", "数据流调度"]
---

# Gypscie: A Cross-Platform AI Artifact Management System

介绍Gypscie跨平台AI资产管理平台，用知识图谱统一数据集、模型与数据流视图并支持溯源。

[阅读原文](https://arxiv.org/abs/2604.10311)

## 内容

arXiv:2604.10311v3 Announce Type: replace
Abstract: Artificial Intelligence (AI) models, encompassing both traditional machine learning (ML) and more advanced approaches such as deep learning and large language models (LLMs), play a central role in modern applications. AI model lifecycle management involves the end-to-end process of managing these models, from data collection and preparation to model building, evaluation, deployment, and continuous monitoring. This process is inherently complex, as it requires the coordination of diverse services that manage AI artifacts such as datasets, dataflows, and models, all orchestrated to operate seamlessly. In this context, it is essential to isolate applications from the complexity of interacting with heterogeneous services, datasets, and AI platforms.
In this paper, we introduce Gypscie, a cross-platform AI artifact management system. By providing a unified view of all AI artifacts, the Gypscie platform simplifies the development and deployment of AI applications. This unified view is realized through a knowledge graph that captures application semantics and a rule-based query language that supports reasoning over data and models. Model lifecycle activities are represented as high-level dataflows that can be scheduled across multiple platforms, such as servers, cloud platforms, or supercomputers. Finally, Gypscie records provenance information about the artifacts it produces, thereby enabling explainability. Our qualitative comparison with representative AI systems shows that Gypscie supports a broader range of functionalities across the AI artifact lifecycle. Our experimental evaluation demonstrates that Gypscie can successfully optimize and schedule dataflows on AI platforms from an abstract specification.
