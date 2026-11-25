---
title: "Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32018"
tags: ["PATH", "层级授权", "个人智能体"]
---

# Structure-Aware Transformers for Hierarchical Authorization in Personal AI Agents

提出父门控授权的PATH架构，以层级注意力掩码预测个人智能体权限偏好并实现零层级违规。

[阅读原文](https://arxiv.org/abs/2611.32018)

## 内容

arXiv:2611.32018v1 Announce Type: cross
Abstract: Personal AI agents can carry out complex, multi-step tasks on users' behalf, but doing so often involves numerous permission requests. Manually reviewing each request is time-consuming, while indiscriminate approval poses privacy and security risks. Predicting users' authorization preferences offers a way to reduce this burden while preserving user control. However, authorization prediction is challenging because permission requests are often hierarchical and observed user decisions are sparse and potentially correlated. To address these challenges, We propose the Parent-gated Authorization Transformer for Hierarchies (PATH) to predict users' authorization preferences for personal AI agents. PATH is a novel neural network architecture that combines hierarchy-aware attention masks with a parent-gated probability formulation to ensure hierarchy-consistent predictions. Hierarchy-level embeddings further support learning from sparse observations and patterns shared within each authorization level. We establish finite-sample risk bounds and provide sufficient conditions for consistent authorization probability estimation and algorithmic convergence. Experiments on simulated data, AI-generated user profiles, and real user authorization data demonstrate strong predictive performance with zero hierarchy violations.
