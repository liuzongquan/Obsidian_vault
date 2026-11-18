---
title: "Synergizing Evidence Retrieval and Utilization for Self-Improving Multimodal Scientific Document Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22837"
tags: ["科学文档推理", "检索-感知-推理", "多模态"]
---

# Synergizing Evidence Retrieval and Utilization for Self-Improving Multimodal Scientific Document Reasoning

提出Retriever-Perceiver-Reasoner框架与诊断式协同进化，四个基准平均分超最强基线4.0与9.1。

[阅读原文](https://arxiv.org/abs/2611.22837)

## 内容

arXiv:2611.22837v1 Announce Type: new
Abstract: Scientific document reasoning requires an agent to acquire and integrate evidence distributed across text, figures, and tables. Retrieval can identify relevant sources while missing complementary support, and answer-level feedback alone does not reveal whether an error stems from evidence acquisition or evidence use. We present an agentic Retriever--Perceiver--Reasoner framework for multimodal scientific document reasoning. The Retriever sequentially selects source-aligned evidence under a context budget. Given the selected evidence and question, the Perceiver constructs a question-conditioned latent ontology, an implicit organization of multimodal evidence in a shared continuous space. The Reasoner combines this latent guidance with the original sources to produce grounded answers. We train the three components through diagnostic-guided co-evolution: alternating updates optimize them with a shared answering reward, while Retrieval Potential Feedback (RPF) and Latent Efficacy Feedback (LEF) identify questions that need better retrieval or latent guidance and direct targeted resampling. Across four benchmarks and seven evaluation settings, our framework obtains average scores of 69.9 and 75.0 with 7B and 8B Reasoner backbones, exceeding the strongest baseline by 4.0 and 9.1 points, respectively.
