---
title: "HumanVQA: Human Baselines for VQA Under Controlled Viewing Conditions"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36878"
tags: ["HumanVQA", "人类基线", "观看条件"]
---

# HumanVQA: Human Baselines for VQA Under Controlled Viewing Conditions

HumanVQA在受控观看条件下收集3.5万次人类VQA回答，发现观看条件可使人准确率变化24个百分点。

[阅读原文](https://arxiv.org/abs/2611.36878)

## 内容

arXiv:2611.36878v1 Announce Type: new
Abstract: Vision-Language Models (VLMs) are frequently evaluated on benchmarks, which offer human baselines as a guide. How reproducible are these baselines? We conduct an audit of 101 VQA benchmark reports and find roughly half do not include a human baseline and very few describe the viewing conditions. Further, we show human accuracy can vary greatly based on testing protocol. To address this gap, we introduce HumanVQA, a dataset of human responses collected under controlled viewing conditions. 153 participants completed 35,136 trials on 960 image-question pairs from ten VQA benchmarks, under four conditions that cross image exposure (80 ms or self-paced) with question order (before or after the image), using a mix of binarized and multiple choice options. In parallel we test 20 VLMs on the same visual questions. We find that viewing conditions change human accuracy by as much as 24 percentage points, and that whether a model exceeds humans depends on human evaluation protocol and model architecture. Beyond accuracy, we examine whether humans and models tend to err on the same questions. Dual encoder models share error patterns with participants who glimpse the image briefly, about as much as their accuracy alone predicts - while autoregressive VLMs, on average and most clearly among the more accurate ones, share error patterns with participants who view the image at their own pace. We will release the human responses, model outputs and experiment protocol in the hopes of supporting more reproducible and consistent VLM evaluations.
