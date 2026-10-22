---
title: "Effects of Model Scale and Quantization on Social Bias and Abstention in Question Answering"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29657"
tags: ["量化", "社会偏见", "弃答"]
---

# Effects of Model Scale and Quantization on Social Bias and Abstention in Question Answering

研究模型规模与量化对社会偏见和弃答的影响，发现偏见下降可能部分反映过度弃答。

[阅读原文](https://arxiv.org/abs/2610.29657)

## 内容

arXiv:2610.29657v1 Announce Type: new
Abstract: The deployment of small and quantized language models in resource-constrained settings raises an important fairness question: when a compressed model produces fewer biased responses, does this reflect fairer behavior or greater abstention? We study this problem in Question Answering (QA) using the BBQ benchmark across multiple model sizes and quantization settings from Qwen3, Gemma-3, and SmolLM2. We also examine whether the observed trends remain stable across alternative prompt formulations and when the ``Unknown'' option is removed in a forced-choice setting. Our results show that larger models achieved higher QA accuracy, but bias showed no simple scaling trend and quantization effects varied across configurations. Notably, 20 of the 26 configurations with fewer biased responses also show increased over-abstention, indicating that lower observed bias can partly reflect greater abstention. These findings show that lower observed bias can partly reflect greater abstention, and that fairness evaluation should consider biased responses, abstention, prompt formulation, and answer-option design jointly.
