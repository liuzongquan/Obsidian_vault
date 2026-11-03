---
title: "TopoQuant: Topological Framework to Characterize Behavioral Shifts in Quantized Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00631"
tags: ["TopoQuant", "拓扑数据分析", "量化漂移"]
---

# TopoQuant: Topological Framework to Characterize Behavioral Shifts in Quantized Large Language Models

用拓扑数据分析量化量化后LLM自注意力权重结构漂移，可预测注意力一致性。

[阅读原文](https://arxiv.org/abs/2611.00631)

## 内容

arXiv:2611.00631v1 Announce Type: new
Abstract: Post-training quantization (PTQ) reduces the com putational cost of large language models (LLMs), but it can introduce internal structural and behavioral changes that are not captured by traditional metrics such as accuracy and per plexity. We present TopoQuant, a topological framework that uses topological data analysis (TDA) to quantify structural drift in self-attention weights and relate it to behavioral changes in quantized LLMs. Across four LLM families and multiple quantization levels, we show that topological drift remains stable at moderate compression levels but increases sharply below 4 bit precision, closely tracking declines in attention agreement. Our results reveal a strong relationship between topological drift and attention agreement, indicating that structural changes in model parameters closely reflect behavioral degradation under quantization. We further demonstrate that topological features can accurately predict attention consistency using lightweight machine learning models, achieving R2 scores of up to 0.85. Predicting attention agreement enables efficient assessment of be havioral consistency in quantized LLMs, allowing quantization induced degradation to be detected without running expensive downstream tasks. The results indicate that topological drift pro vides an efficient early-warning signal for quantization-induced degradation and can help identify safe compression limits without extensive downstream evaluation.
