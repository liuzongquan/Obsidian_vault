---
title: "Pre-Trained Language Models as Zero-Shot Tools for Social Science Research"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19048"
tags: ["EnsembleLink", "名字推断族群", "零样本社会科学"]
---

# Pre-Trained Language Models as Zero-Shot Tools for Social Science Research

展示预训练语言模型无需任务训练即可完成记录链接与姓名族群推断，EnsembleLink超越多数既有方法，LLM在选民文件上族群推断准确率达83.8%。

[阅读原文](https://arxiv.org/abs/2610.19048)

## 内容

arXiv:2610.19048v1 Announce Type: new
Abstract: Record linkage and demographic inference from names are routine demands in social science. Most approaches to these problems require labeled training data that are difficult or costly to acquire. I show that pre-trained language models perform both tasks accurately without requiring task-specific training. For record linkage, I introduce EnsembleLink, an algorithm that uses pre-trained embeddings alongside string-based scorers to retrieve a short list of candidates and then identify the likeliest matches. EnsembleLink matches or exceeds the performance of most prior approaches while generalizing across scripts and formats that those methods are unable to handle. For ethnicity inference from names, I show that large language models (LLMs) achieve up to 83.8% accuracy on U.S. voter files, compared to 78.0% for name-supplemented BISG. Open-weight models offer reproducible implementations that approach these models in accuracy. Moreover, LLMs are able to infer group membership for religious, caste-based, and other ethnic group categories outside of the United States, and reduce bias in downstream estimates of geographic racial gaps. Where pre-training encodes the world knowledge required by each task, task-specific labels add less information.
