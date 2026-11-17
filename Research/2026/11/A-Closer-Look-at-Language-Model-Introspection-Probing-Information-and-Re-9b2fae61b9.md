---
title: "A Closer Look at Language Model Introspection: Probing Information and Reporting"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15267"
tags: ["内省", "线性探针", "OLMo 3"]
---

# A Closer Look at Language Model Introspection: Probing Information and Reporting

用线性分类器定位激活扰动位置，OLMo 3 32B上探针准确率98.3%而模型自答接近随机。

[阅读原文](https://arxiv.org/abs/2611.15267)

## 内容

arXiv:2611.15267v2 Announce Type: replace
Abstract: One way to study language-model introspection is to test whether models can identify where their activations have been perturbed. We train a simple linear classifier to identify the perturbed sentence from the model's activations, then compare its predictions with the model's own answers across pretraining and injection strengths. This tests whether the model is being asked to report information that is already easy to recover. If so, successful localization may be less demanding than it first appears and may not extend to the broader uses that motivate introspection research, such as faithfully explaining a model's reasoning or helping researchers assess the reliability of its answers. With an injection four times the typical activation norm at layer 0 and probe readout at layer 24 in OLMo 3 32B, the supervised probe reaches 98.3 % accuracy after 8.4 billion training tokens, while the model's zero-shot answer remains at chance (11.1 %). At the released base checkpoint, these accuracies reach 99.1 % and 89.6 %, respectively. Across 7B and 32B, location is already decodable in randomly initialized networks, showing that the architecture can support these traces without pretraining. In these experiments, location information lies close enough to the surface for a simple linear probe to recover it, so successful reporting need not imply broader access to the model's internal computation.
