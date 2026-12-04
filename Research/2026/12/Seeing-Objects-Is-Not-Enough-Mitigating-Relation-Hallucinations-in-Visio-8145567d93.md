---
title: "Seeing Objects Is Not Enough: Mitigating Relation Hallucinations in Vision-Language Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05017"
tags: ["关系幻觉", "VLM", "注意力校准"]
---

# Seeing Objects Is Not Enough: Mitigating Relation Hallucinations in Vision-Language Models

发现两种注意力信号可区分真假关系，用少量标注校准即可纠正VLM关系幻觉，无需训练或额外前向。

[阅读原文](https://arxiv.org/abs/2612.05017)

## 内容

arXiv:2612.05017v1 Announce Type: new
Abstract: Vision-language models are widely used across domains, but visual hallucinations continue to limit their reliability. Although many prior studies have focused on mitigating object hallucinations, relation judgments pose a greater challenge because recognizing two objects does not by itself reveal how they are related. Many real-world visual tasks require models to understand how objects interact or are arranged in a scene, yet models can misjudge these relations even when they correctly identify the objects involved. We found that two attention signals help distinguish true relations from false ones. One measures attention from the tokens describing the relation to the image tokens, and the other measures attention from the answer position to those same text tokens. In some cases, these signals indicate the correct answer even when the model's final prediction is wrong. Therefore we propose a simple but effective method that selects and calibrates these signals on a small set of labeled examples, then uses them to correct the model's final predictions. The method requires no language model training, no external vision tools, and no extra forward passes at inference time. Experiments on a range of benchmarks show that our method improves the accuracy of relation judgments across several recent open-source VLMs.
