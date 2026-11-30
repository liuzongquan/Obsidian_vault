---
title: "Adaptable multimodal Key Information Extraction from Screenshots: Combining Vision and Language Information"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37351"
tags: ["LoRA", "多模态抽取", "截图理解"]
---

# Adaptable multimodal Key Information Extraction from Screenshots: Combining Vision and Language Information

比较OCR规则、文档视觉模型与LoRA微调MLLM三种范式，后者在运动健身截图关键信息抽取达88.1%全槽召回。

[阅读原文](https://arxiv.org/abs/2611.37351)

## 内容

arXiv:2611.37351v1 Announce Type: cross
Abstract: Structured information extraction from visually rich documents is increasingly important for automating document-centric workflows, where relevant information is often embedded in screenshots from mobile applications, wearable devices, and machine interfaces. This paper investigates multimodal key information extraction from heterogeneous sports and fitness screenshots by comparing three paradigms: layout-aware OCR-based extraction, document-oriented vision encoder-decoder models, and parameter-efficiently adapted multimodal large language models (MLLMs). Experimental results show that incorporating visual semantics significantly improves extraction robustness over purely rule OCR-based approaches, while document-oriented generative models enable competitive OCR-free extraction. The best performance is achieved by a Low-Rank Adaptation (LoRA)-adapted MLLM, reaching $88.1\%$ All slots recall and outperforming both OCR-based and document-oriented approaches by approximately $8-10\%$. Furthermore, increased LoRA adaptation capacity yields additional gains, confirming the effectiveness of parameter-efficient multimodal adaptation. These findings demonstrate that adapted multimodal foundation models provide a robust and transferable solution for information extraction from heterogeneous visual documents and heterogeneous screenshot-based document understanding tasks applications.
