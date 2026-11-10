---
title: "Evaluating Cross-Signal Coherence in Mammography Vision-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12574"
tags: ["乳腺钼靶", "视觉语言模型", "置信度一致性"]
---

# Evaluating Cross-Signal Coherence in Mammography Vision-Language Models

论文在乳腺密度与BI-RADS任务上评估四个VLM的答案-置信度-解释一致性，发现换图后置信度不降且存在自述推理与最终答案矛盾。

[阅读原文](https://arxiv.org/abs/2611.12574)

## 内容

arXiv:2611.12574v1 Announce Type: cross
Abstract: As vision-language models (VLMs) move toward interpreting medical images directly, their outputs increasingly include not just a label but a stated confidence and a written justification. Yet the field still predominantly evaluates VLMs using just accuracy. We evaluate the coherence between answer, confidence, and explanation across four VLMs on breast density and BI-RADS categorization, using two mammography datasets. We perform controlled perturbations of the question, multiple choice option orders, and the images and assess changes in the three outputs. Our results suggest confidence does not decrease even as the mammography image is changed. Shuffling the options also changes most VLMs' answers. Notably, there are cases where a model's own stated reasoning contradicts its final answer, a distinction accuracy alone cannot capture but one that governs whether an AI-generated answer can be trusted.
