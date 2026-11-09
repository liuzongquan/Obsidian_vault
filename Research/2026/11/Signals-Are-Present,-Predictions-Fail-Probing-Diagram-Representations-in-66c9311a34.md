---
title: "Signals Are Present, Predictions Fail: Probing Diagram Representations in Large Vision-Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.02865"
tags: ["LVLM", "图表理解", "线性探针"]
---

# Signals Are Present, Predictions Fail: Probing Diagram Representations in Large Vision-Language Models

线性探针显示LVLM隐状态已可解码节点与边方向，但输出层面仍难以正确回答这类关系问题。

[阅读原文](https://arxiv.org/abs/2603.02865)

## 内容

arXiv:2603.02865v2 Announce Type: replace
Abstract: Large vision-language models (LVLMs) demonstrate strong performance on diagram understanding benchmarks, yet they still struggle to understand relationships between elements, particularly those represented by directed edges between nodes. To investigate the causes of this limitation, we probe the internal representations of LVLMs using a synthetic diagram dataset based on directed graphs. Our linear probing experiments reveal that signals about nodes and edges are linearly decodable from the hidden states of LVLMs, even for aspects that LVLMs struggle with in VQA, such as edge direction and connectivity between nodes. These results reveal a gap between internal signals and model outputs. We further perform causal interventions on the model's hidden states, showing that, for some aspects, the signals identified through probing causally contribute to the model's final predictions. These findings also hold on flowcharts, not only on synthetic diagrams.
