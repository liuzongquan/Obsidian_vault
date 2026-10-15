---
title: "More Than Seeing: Vision as Scalable Anchors in Native Multimodal Pre-Training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19443"
tags: ["原生多模态预训练", "视觉锚点", "空间推理"]
---

# More Than Seeing: Vision as Scalable Anchors in Native Multimodal Pre-Training

通过替换图像嵌入为无内容填充做受控消融，发现保留视觉内容对图文样本文本预测有增益且随算力呈幂律增长，收益延伸至文本空间推理任务。

[阅读原文](https://arxiv.org/abs/2610.19443)

## 内容

arXiv:2610.19443v1 Announce Type: new
Abstract: Native multimodal pre-training trains a single model from scratch on text and multimodal data, enabling it to understand both language and visual inputs. However, how visual signals shape scaling behavior and support capabilities beyond visual understanding remains unclear. We investigate this question through controlled visual-content ablations across model sizes and training budgets. Specifically, we replace image embeddings with content-free padding token embeddings. Retaining visual content improves text prediction on image-text examples without materially changing the lowest text-only loss at a given compute budget, the optimal balance of model size and training data, or aggregate language scores. The relative multimodal loss benefit grows approximately as a power law of compute. To test benefits beyond understanding images, we evaluate spatial reasoning from text descriptions alone. Both conditions improve with model and data scaling. During training of the largest model, visual gains are most sustained in localization, navigation, and symbolic planning, which involve maintaining object configurations or composing spatial updates; gains in spatial relations, geometry, and physical commonsense are less consistent. These findings identify visual content as a scalable anchor for multimodal learning, with benefits that extend beyond visual inputs while preserving aggregate language performance.
