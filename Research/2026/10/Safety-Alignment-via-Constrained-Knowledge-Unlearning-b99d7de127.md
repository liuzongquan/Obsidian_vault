---
title: "Safety Alignment via Constrained Knowledge Unlearning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2505.18588"
tags: ["CKU", "知识遗忘", "安全对齐"]
---

# Safety Alignment via Constrained Knowledge Unlearning

CKU先定位MLP中有用知识神经元再剪枝其梯度做有害知识遗忘，在提升安全性的同时保持整体性能。

[阅读原文](https://arxiv.org/abs/2505.18588)

## 内容

arXiv:2505.18588v2 Announce Type: replace
Abstract: Despite significant progress in safety alignment, large language models (LLMs) remain susceptible to jailbreak attacks. Existing defense mechanisms have not fully deleted harmful knowledge in LLMs, which allows such attacks to bypass safeguards and produce harmful outputs. To address this challenge, we propose a novel safety alignment strategy, Constrained Knowledge Unlearning (CKU), which focuses on two primary objectives: knowledge localization and retention, and unlearning harmful knowledge. CKU works by scoring neurons in specific multilayer perceptron (MLP) layers to identify a subset U of neurons associated with useful knowledge. During the unlearning process, CKU prunes the gradients of neurons in U to preserve valuable knowledge while effectively mitigating harmful content. Experimental results demonstrate that CKU significantly enhances model safety without compromising overall performance, offering a superior balance between safety and utility compared to existing methods. Additionally, our analysis of neuron knowledge sensitivity across various MLP layers provides valuable insights into the mechanics of safety alignment and model knowledge editing.
