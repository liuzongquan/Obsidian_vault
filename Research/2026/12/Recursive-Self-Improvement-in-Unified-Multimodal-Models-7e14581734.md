---
title: "Recursive Self-Improvement in Unified Multimodal Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.03002"
tags: ["RSI", "多模态自进化", "图表基准"]
---

# Recursive Self-Improvement in Unified Multimodal Models

提出RSI递归自改进，统一多模态模型以Painter/Inspector/Coder/Executor互供数据，三轮后图表问答准确率26.6%→31.7%。

[阅读原文](https://arxiv.org/abs/2610.03002)

## 内容

arXiv:2610.03002v2 Announce Type: replace
Abstract: Unified multimodal models (UMMs) understand and generate both text and images, which lets a model produce its own training data. Existing self-improvement in UMMs keeps supervision on the visual side, where image understanding judges image generation. We propose recursive cross-capability self-improvement (RSI), a training loop in which the text and visual abilities of a UMM supply training data for one another. In each round, the model acts as a Painter that generates images and an Inspector that reads them to find where it falls short. As a Coder, it then writes programs aimed at these shortcomings, and an Executor runs them and verifies every result against its specification. Verified renders train the Painter, while labeled renders and the model's own correct programs train the Inspector and the Coder. Program execution thus acts as a source of truth outside the model, so errors do not accumulate across rounds. We study RSI on charts and build BasicChartBench, which checks every element of a generated chart, from its structure and text to how values are bound to categories, with atomic questions. On BasicChartBench, three rounds of RSI raise question accuracy from 26.6% to 31.7%, while continued training reaches only 27.3%. Verified construction carries most of the gain, and targeting the model's failures adds 0.6% on BasicChartBench and 1.7% on StructT2IBench after two rounds. Along the way, the Inspector's accuracy on a fixed chart understanding set rises from 72.7% to 94.2% in question answering and from 17.0% to 84.1% in verification.
