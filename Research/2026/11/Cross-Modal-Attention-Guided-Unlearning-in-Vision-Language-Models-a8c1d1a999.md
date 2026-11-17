---
title: "Cross-Modal Attention Guided Unlearning in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.07567"
tags: ["CAGUL", "VLM遗忘", "跨模态注意力"]
---

# Cross-Modal Attention Guided Unlearning in Vision-Language Models

提出基于跨模态注意力的轻量VLM遗忘框架CAGUL，通过改写低重要视觉token抑制敏感信息泄露且不改原模型参数。

[阅读原文](https://arxiv.org/abs/2510.07567)

## 内容

arXiv:2510.07567v2 Announce Type: replace
Abstract: Vision-Language Models (VLMs) have demonstrated remarkable capabilities in multi-modal understanding for tasks such as Visual Question Answering (VQA), which requires models to infer outputs based on visual and textual context simultaneously. However, models may memorize some private and/or sensitive information during training and regurgitate it in inference. Recently, machine unlearning has been leveraged to address such leakage of private data in LLMs. VLMs add a layer of complexity to this process, as the visual context in the query may additionally contain sensitive information. To address this issue, we explore unlearning for VLMs, specifically for the VQA task. We explore the role of visual tokens for output generation in VLMs using cross-modal attention and utilize it to formulate Cross-Modal Attention Guided Unlearning (CAGUL), a lightweight and efficient VLM unlearning framework. In contrast to computationally expensive finetuning methods, CAGUL utilizes external modules to encode unlearning information in visual tokens of low importance for relevant queries. Empirical results show that the transformed visual tokens prevent leakage and retain reference model behavior to achieve desirable trade-offs in forget quality and model utility without altering pretrained model parameters.
