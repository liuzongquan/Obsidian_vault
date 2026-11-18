---
title: "VRLLM: Turning LLMs into Powerful Tabular Classifiers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22308"
tags: ["VRLLM", "表格分类", "Llama 3.2 1B"]
---

# VRLLM: Turning LLMs into Powerful Tabular Classifiers

Visa Research用数十亿行表格数据微调Llama 3.2 1B，超越多种表格分类器与自有生产深度模型。

[阅读原文](https://arxiv.org/abs/2611.22308)

## 内容

arXiv:2611.22308v1 Announce Type: cross
Abstract: Large Language Models (LLMs) have shown strong performance on text, but whether pretrained LLMs are effective for large-scale tabular classification remains unclear, as many previous works demonstrate that LLMs' tabular data classification performance falls behind tree-based models or neural architectures designed for tabular data. At Visa Research, we managed to fine-tune a pretrained Llama 3.2 1B LLM on billions of rows of labeled tabular data and make it outperform a wide array of tabular classifiers and even our competitive production deep learning model. For ease of reference, we refer to the model as the Visa Research LLM (VRLLM). In this paper, we share how we achieved this exciting result, covering data preparation, training recipe, ablation studies of design choices and deployment validation. We also benchmark frontier LLMs on the same task and analyze their prediction behavior across model families and generations. Our interpretability experiments suggest that VRLLM learns feature-specific predictive associations, while component ablations indicate that the earliest two FFN layers contribute to the emergence of linearly decodable task information. Our paper provides an engineering recipe and a focused empirical case study on adapting compact LLMs to industrial tabular prediction tasks.
