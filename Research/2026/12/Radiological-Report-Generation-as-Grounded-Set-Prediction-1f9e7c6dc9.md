---
title: "Radiological Report Generation as Grounded Set Prediction"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40339"
tags: ["CheXTR", "胸片报告生成", "集合预测"]
---

# Radiological Report Generation as Grounded Set Prediction

提出CheXTR，把胸片报告生成转为带位置属性的发现集合预测，小模型临床效力超过大模型。

[阅读原文](https://arxiv.org/abs/2611.40339)

## 内容

arXiv:2611.40339v1 Announce Type: new
Abstract: Vision-language models have made next-token prediction the de-facto standard for medical report generation. But should identifying medical findings and writing a well-formulated text be treated as the same task? Instead, we argue that writing a report requires only an explicit set of medical findings, whose recognition can be separated from language generation. This allows us to evaluate and improve the accuracy of medical findings independently of report generation and trace them back to the image. We therefore revisit medical report generation as a set prediction problem and introduce CheXTR, a framework which predicts medical findings as a set of instances, each with a name, anatomical location, and attributes. A small resolver merges redundant finding predictions within one or multiple radiograph views. The final set can be inspected on its own or passed to an exchangeable report writer, e.g., a fixed template or a language model. With a fixed template, only 110M parameters and 0.17M radiograph-report training pairs, CheXTR achieves higher clinical efficacy scores than report generators with up to 85 times its parameters and seven times its training data, whereas using a 2B language model as writer leads to competitive writing quality while maintaining this lead. Through its set predictor, CheXTR also localises the reported findings more accurately on radiologist boxes than grounded report generators. Code and models will be made public.
