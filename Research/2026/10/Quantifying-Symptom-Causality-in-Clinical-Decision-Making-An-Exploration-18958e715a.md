---
title: "Quantifying Symptom Causality in Clinical Decision Making: An Exploration Using CausaLM"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2503.19394"
tags: ["CausaLM", "症状因果", "临床NLP"]
---

# Quantifying Symptom Causality in Clinical Decision Making: An Exploration Using CausaLM

用CausaLM生成反事实文本表示，量化症状对临床诊断模型预测的因果影响。

[阅读原文](https://arxiv.org/abs/2503.19394)

## 内容

arXiv:2503.19394v2 Announce Type: replace-cross
Abstract: Current machine learning approaches to medical diagnosis often rely on correlational patterns between symptoms and diseases, risking misdiagnoses when symptoms are ambiguous or common across multiple conditions. In this work, we move beyond correlation to investigate the causal influence of key symptoms-specifically "chest pain" on diagnostic predictions. Leveraging the CausaLM framework, we generate counterfactual text representations in which target concepts are effectively "forgotten" enabling a principled estimation of the causal effect of that concept on a model's predicted disease distribution. By employing Textual Representation-based Average Treatment Effect (TReATE), we quantify how the presence or absence of a symptom shapes the model's diagnostic outcomes, and contrast these findings against correlation-based baselines such as CONEXP. Our results offer deeper insight into the decision-making behavior of clinical NLP models and have the potential to inform more trustworthy, interpretable, and causally-grounded decision support tools in medical practice.
