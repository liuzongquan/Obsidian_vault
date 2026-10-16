---
title: "CART: Compatible Routing for Multimodal Continual Instruction Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22137"
tags: ["CART", "多模态持续学习", "路由专家"]
---

# CART: Compatible Routing for Multimodal Continual Instruction Tuning

提出CART兼容路由协调投影器与语言模型适配，缓解多模态持续指令微调遗忘。

[阅读原文](https://arxiv.org/abs/2610.22137)

## 内容

arXiv:2610.22137v1 Announce Type: new
Abstract: Multimodal Large Language Models (MLLMs) achieve strong performance through instruction tuning, yet real-world applications often require them to continually acquire new capabilities from sequential tasks, i.e., Multimodal Continual Instruction Tuning (MCIT). In typical MLLMs, a projector is employed to align visual representations with the language model. However, existing methods primarily protect the language model from forgetting while continuously updating the projector across tasks. Such asymmetric adaptation can cause substantial representation drift in the projector, increasing the mismatch between the projector and language model and consequently exacerbating catastrophic forgetting. To address this issue, we propose Compatible Routing (CART), which explicitly coordinates the adaptation of the projector and language model. Specifically, CART maintains task-specific experts for both modules and combines them through weighted mixtures. CART jointly infers their weights by considering both expert relevance and cross-module compatibility, thereby promoting coordinated adaptation between the two modules. To further control model growth, we introduce relevance-guided expert consolidation, which merges experts exhibiting similar relevance profiles across samples within each module. Extensive experiments demonstrate that CART achieves state-of-the-art performance.
