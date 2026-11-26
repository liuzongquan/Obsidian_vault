---
title: "Measuring and Predicting Image-Token Repair Boundaries in Vision-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33388"
tags: ["图像token修复", "视觉语言模型", "鲁棒性"]
---

# Measuring and Predicting Image-Token Repair Boundaries in Vision-Language Models

研究退化图像下视觉语言模型的修复边界，发现排序前12至23个token即可恢复约一半全patch修复效果，并可用灰度消融预测。

[阅读原文](https://arxiv.org/abs/2611.33388)

## 内容

arXiv:2611.33388v1 Announce Type: cross
Abstract: Degraded images make vision-language models answer wrongly. Using synthetic paired blur, noise, and low light, we trace which clean image states can still repair those answers from the vision encoder through the language model. In four encoder models, 12 to 23 ranked tokens recover half of the full-patch effect, whereas random orders require four to fifteen times as many; encoder-free Gemma needs 22.2 versus 53.1. Full-block repair expires at a model-specific language-model crossing. The matched reverse-direction intervention is algebraically identical to text-token restoration, so its gap from image restoration measures a redundancy band rather than an independent predictor. A clean-image gray-ablation crossing independently predicts held-out repair with 1.53-layer error, against 3.65 for shared depth. Gemma MMBench has the only large attention-to-repair point gap; Gemma GQA does not. Restormer provides a non-oracle consistency check on two models.
