---
title: "Distilling Multilingual Vision-Language Models: When Smaller Models Stay Multilingual"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.26271"
tags: ["多语言VLM", "知识蒸馏", "CLIP"]
---

# Distilling Multilingual Vision-Language Models: When Smaller Models Stay Multilingual

论文系统比较五种蒸馏方法在多语言视觉语言模型上的表现，发现部分配置在文本编码器减半时仍保持跨语言检索稳健性。

[阅读原文](https://arxiv.org/abs/2510.26271)

## 内容

arXiv:2510.26271v2 Announce Type: replace
Abstract: Vision-language models (VLMs) often perform unevenly across languages, and model compression further amplifies these gaps. While knowledge distillation (KD) demonstrates promising results in transferring knowledge from larger to smaller VLMs, applying KD to multilingual VLMs remains underexplored. This paper presents a controlled empirical study of KD behavior across five distillation approaches, isolating their effects on cross-lingual representation consistency and downstream performance stability under model compression. We apply them to CLIP and SigLIP2 teachers and evaluate them on in-domain retrieval and out-of-domain image classification. We find that some configurations preserve or even improve multilingual retrieval robustness despite halving the size of the text encoder, but others fail to maintain cross-task stability, exposing design-sensitive trade-offs that aggregate scores alone do not reveal.
