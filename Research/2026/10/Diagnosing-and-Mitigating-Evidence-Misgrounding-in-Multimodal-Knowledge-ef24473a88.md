---
title: "Diagnosing and Mitigating Evidence Misgrounding in Multimodal Knowledge Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33075"
tags: ["VICE", "多模态知识编辑", "证据误接"]
---

# Diagnosing and Mitigating Evidence Misgrounding in Multimodal Knowledge Editing

构建WaterBird-Edit分析集揭示多模态知识编辑的证据误接问题，并提出检索式框架VICE以视觉上下文示范暴露任务相关证据，降低背景变化敏感性。

[阅读原文](https://arxiv.org/abs/2610.33075)

## 内容

arXiv:2610.33075v1 Announce Type: new
Abstract: Multimodal knowledge editing aims to update visually grounded facts in Multimodal Large Language Models (MLLMs) while preserving unrelated text and visual behaviors. However, standard answer-level metrics can hide evidence misgrounding: an edit may produce the target answer on the original image yet remain sensitive to incidental context rather than the intended visual evidence. To examine this issue in a controlled setting, we construct WaterBird-Edit, an analysis set that decouples bird habitat labels from background context and measures whether edited predictions remain stable when the target evidence is preserved but the background changes. Motivated by this diagnosis, we propose VICE (Visual In-Context Editing), a retrieval-based framework that stores edits in external memory and applies them through visual in-context demonstrations designed to expose task-relevant evidence. Experiments on three standard benchmarks show that VICE achieves strong lifelong editing performance, while results on WaterBird-Edit show that it substantially reduces sensitivity to the controlled background shifts. Code and dataset are available in https://github.com/Wang-Z-W/VICE-main.
