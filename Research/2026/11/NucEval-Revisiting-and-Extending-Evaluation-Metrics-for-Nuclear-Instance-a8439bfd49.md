---
title: "NucEval: Revisiting and Extending Evaluation Metrics for Nuclear Instance Segmentation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 75
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.03144"
tags: ["NucEval", "细胞核分割", "评估指标"]
---

# NucEval: Revisiting and Extending Evaluation Metrics for Nuclear Instance Segmentation

指出细胞核实例分割评估四类问题并提出统一改进框架NucEval，可改变相近方法的排名。

[阅读原文](https://arxiv.org/abs/2605.03144)

## 内容

arXiv:2605.03144v2 Announce Type: replace
Abstract: In computational pathology, nuclear instance segmentation is a fundamental task with many downstream clinical applications. With the advent of deep learning, many approaches, including convolutional neural networks (CNNs) and vision transformers (ViTs), have been proposed for this task, along with both machine learning-based and non-machine learning-based pre- and post-processing techniques to further boost performance. However, one fundamental aspect that has received less attention is the evaluation pipeline. In this study, we identify four key issues associated with nuclear instance segmentation evaluation and propose corresponding solutions. Our proposed modifications, namely handling vague regions, score normalization, overlapping instances, and border uncertainty, are integrated into a unified framework called NucEval, which extends commonly used metrics for evaluating nuclear instance segmentation. We evaluate this framework on the NuInsSeg dataset, which provides unique characteristics that make it particularly suitable for this study, as well as two additional external datasets, using three CNN- and ViT-based nuclear instance segmentation models. Beyond its effect on the metrics, we show that NucEval increases inter- and intra-observer agreement between expert annotations and can change the ranking of closely competing methods on an external benchmark, indicating that the choice of evaluation protocol can affect model selection. The code, along with complete guidelines and illustrative examples, is publicly available at: https://github.com/masih4/nuc\_eval.
