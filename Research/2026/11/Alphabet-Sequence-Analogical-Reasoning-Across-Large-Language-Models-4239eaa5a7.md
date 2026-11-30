---
title: "Alphabet-Sequence Analogical Reasoning Across Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35158"
tags: ["类比推理", "GPT-5.4", "多模型评测"]
---

# Alphabet-Sequence Analogical Reasoning Across Large Language Models

论文用1200道打乱字母表类比题评测五个前沿模型，GPT-5.4高推理档以97.33%-99.17%准确率居首，GLM-5.3在大间隔下明显下滑。

[阅读原文](https://arxiv.org/abs/2611.35158)

## 内容

arXiv:2611.35158v1 Announce Type: new
Abstract: Recent advances in analogical reasoning by large language models have raised the question of whether these capabilities extend across model families or remain specific to particular models. In this paper, we evaluate five frontier models on counterfactual letter-string analogies in a scrambled alphabet that covers six transformation tasks at two interval sizes, with 1,200 problems per model configuration. Under the evaluated settings, GPT-5.4 at high reasoning effort achieves the highest overall accuracy at both intervals (99.17% and 97.33%), followed by Kimi-K3, DeepSeek-V4-Pro, Qwen3.8-27B, and GLM-5.3. The overall ranking remains stable as interval size increases, but performance declines vary substantially: GLM-5.3 falls from 58.67% to 29.50%, which is below the previously reported interval-2 human baseline of 51.5%. Task-level results highlight sequence correction as a recurring difficulty across several models. Comparisons across GPT-5.4 reasoning-effort settings further demonstrate sensitivity to inference configuration, while longer inference latency across providers does not consistently correspond to higher accuracy. These findings establish a comparative baseline for analogical reasoning under the tested configurations and motivate further evaluation with matched inference budgets.
