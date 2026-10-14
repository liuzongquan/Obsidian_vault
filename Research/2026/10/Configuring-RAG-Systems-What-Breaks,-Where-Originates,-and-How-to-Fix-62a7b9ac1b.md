---
title: "Configuring RAG Systems: What Breaks, Where Originates, and How to Fix"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18567"
tags: ["RAG配置", "实证研究", "故障修复"]
---

# Configuring RAG Systems: What Breaks, Where Originates, and How to Fix

首次大规模实证研究10个RAG系统的654个真实配置问题，给出症状、根因、相关阶段与修复模式的完整分类及九条实践建议。

[阅读原文](https://arxiv.org/abs/2610.18567)

## 内容

arXiv:2610.18567v1 Announce Type: new
Abstract: Retrieval-Augmented Generation (RAG) has emerged as a dominant paradigm for improving Large Language Model (LLM) by intertwining it with other components, such as a vector/graph database. Therefore, the resulting RAG systems are often highly configurable, under which a non-trivial amount of failures are related to the configurations. However, there remains a lack of systematic understanding regarding the configuration issues for RAG systems. To bridge this gap, in this paper, we conduct the first large-scale empirical study of 654 real-world configuration issues collected from 10 diverse RAG systems. Drawing on this, we provide a complete categorization of the symptoms, root causes, relevant stages, and fix patterns of configuration issues for RAG systems, as well as several new observations. Our findings not only reveal the characteristics of configuration issues, but also strongly link them to the unique pipeline stages of RAG, e.g., we found that most symptoms can be observed at the early or late stage, while the stage of the root cause might not be at the same stage as where the symptom is identified. We also provide nine actionable insights to the practitioners on testing, localizing, and fixing the configuration issues for RAG systems.
