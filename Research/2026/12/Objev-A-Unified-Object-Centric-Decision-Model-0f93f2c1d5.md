---
title: "Objev: A Unified Object-Centric Decision Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04416"
tags: ["Objev", "目标决策模型", "Objev-Bench"]
---

# Objev: A Unified Object-Centric Decision Model

提出统一候选选择模型Objev，单次前向输出候选概率，Objev-4B在自建基准达64.6%精确集合准确率。

[阅读原文](https://arxiv.org/abs/2612.04416)

## 内容

arXiv:2612.04416v1 Announce Type: new
Abstract: We study whether a single candidate-selection model can make object-level decisions across image referring, reasoning segmentation, video track selection, and object association. We present Objev, which takes an image or video, a question, and candidate masks, boxes, or tracks from an external generator, and outputs a probability for every candidate in one forward pass to select one, several, or no instances. Each candidate enters a vision-language model as a hybrid instance, a token pooled from the model's own visual features followed by its box as text, and a Yes/No readout scores all candidates without generating an answer. One checkpoint per scale (0.8B, 4B, and 9B) is trained on all tasks. We also introduce Objev-Bench, groups of related image and video questions whose answers must stay fixed when options are reordered or added, and must change when the question, the referenced instance, or the target changes. Objev-4B achieves 64.6% exact-set accuracy on Objev-Bench test, against at most 18.2% for released decision models, and 77.8 gIoU on gRefCOCO val versus 68.9 for RAS-13B using the same candidates. Because a RAS-style selector trained with the same backbone and data matches Objev-4B there, this lead stems mostly from backbone and data. Under the same training recipe, hybrid instances outperform text boxes and object tokens by 3.0 and 1.8 points on Objev-Bench test, while generating the answer is more accurate but slower. Accuracy is bounded by candidate recall and by the question types seen in training.
