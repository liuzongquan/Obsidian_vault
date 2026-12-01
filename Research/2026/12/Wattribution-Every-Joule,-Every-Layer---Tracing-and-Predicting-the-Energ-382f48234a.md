---
title: "Wattribution: Every Joule, Every Layer - Tracing and Predicting the Energy of Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40821"
tags: ["Wattribution", "能耗预测", "逐层归因"]
---

# Wattribution: Every Joule, Every Layer - Tracing and Predicting the Energy of Language Models

提出Wattribution逐层能耗归因工具，基于近3400万层测量预测模型能耗，中位误差4.8%。

[阅读原文](https://arxiv.org/abs/2611.40821)

## 内容

arXiv:2611.40821v1 Announce Type: new
Abstract: Choosing or deploying a language model requires knowing its energy consumption in advance. Layer-wise estimators predict it from the architecture, but are trained on layers measured in isolation, under GPU conditions that differ from those of the complete model. We introduce Wattribution, a protocol and tool that attributes the energy of a language model to each of its layers within its actual execution, building on the buffer of timestamped NVML power samples, which we characterize for the first time to our knowledge on nine GPUs from Turing to Blackwell, and which provides a new reading every 20 ms instead of a one-second average. Using Wattribution, we collect nearly 34M per-layer values from 11 language models (0.6B to 8B parameters) over 1,548 model--configuration runs; these values are repeatable, add up to the energy of the full generation without any correction factor, and show that the prefill can account for two thirds of the energy of a run with long prompts. A lightweight layer-wise estimator trained on these measurements predicts the energy of a language model from its configuration alone, with a median absolute percentage error of 4.8% on unseen configurations, 13.1% on language models never seen during training, and 16.9% on unseen model families.
