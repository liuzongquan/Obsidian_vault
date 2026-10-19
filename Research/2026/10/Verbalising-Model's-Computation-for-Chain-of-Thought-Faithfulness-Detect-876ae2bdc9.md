---
title: "Verbalising Model's Computation for Chain-of-Thought Faithfulness Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23275"
tags: ["VERITAS", "思维链忠实性", "Jacobian投影"]
---

# Verbalising Model's Computation for Chain-of-Thought Faithfulness Detection

论文提出VERITAS逐token投影内部推理，检测思维链不忠实，平衡准确率较LLM裁判高28.4%。

[阅读原文](https://arxiv.org/abs/2610.23275)

## 内容

arXiv:2610.23275v1 Announce Type: new
Abstract: Current Chain-of-Thought (CoT) verification methods detect reasoning faithfulness from model outputs or static activations, but are limited in explaining how unfaithfulness develops during generation. We introduce VERITAS to verbalise the model's computation: how different reasoning anchors emerge, transfer across layers, and surface in the output. VERITAS adopts the layer-wise Jacobian projection to produce a verbalised account of the model's internal reasoning evolution at each generated CoT token. By training a classifier on the extracted features along the traces, we show that these structured features provide insightful perspectives on how and where reasoning diverges toward unfaithfulness. Experiments on four datasets from FaithCoT-Bench and BonaFide show that VERITAS achieves a significant performance gain over LLM-as-Judge, with a 28.4% gain in balanced accuracy, and an average improvement of 16.0% over activation probing. Further analysis shows VERITAS can be generalised to different datasets and model architectures. Our work shows that verbalising model computation provides a richer and more interpretable lens on CoT faithfulness, moving beyond detection toward a mechanistic understanding of how reasoning fails.
