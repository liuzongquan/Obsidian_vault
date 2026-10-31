---
title: "Integrating Heterogeneous Echocardiography AI Outputs in Language Space: Learnable Late Fusion with a Supervised LLM"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39464"
tags: ["超声心动图", "晚期融合", "监督LLM"]
---

# Integrating Heterogeneous Echocardiography AI Outputs in Language Space: Learnable Late Fusion with a Supervised LLM

用监督LLM在语言空间融合视图特异超声心动图模型输出，859次检查中表现媲美最佳参考策略。

[阅读原文](https://arxiv.org/abs/2610.39464)

## 内容

arXiv:2610.39464v1 Announce Type: cross
Abstract: View- and target-specific echocardiography AI models capture useful but complementary information and may not achieve sufficient predictive performance in isolation. A learned ensemble is a natural way to combine these outputs, but heterogeneous models typically require each output to be converted into a binary decision, probability, confidence score, or fixed-length feature vector. We developed a supervised large language model (LLM)-based late-fusion module that directly aggregates view-specific predicted finding statements and predicted measurements in language space and learns a case-level fusion function. In patient-level three-fold cross-validation of 859 examinations from 646 patients, the proposed method integrated heterogeneous outputs within a single framework, performed comparably to the best-performing reference strategy evaluated, and outperformed a general-purpose LLM without task-specific training. These results suggest that a supervised LLM can combine multiple upstream models without model-specific output conversion or feature engineering that requires medical knowledge.
