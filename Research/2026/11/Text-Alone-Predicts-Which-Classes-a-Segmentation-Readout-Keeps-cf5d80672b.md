---
title: "Text Alone Predicts Which Classes a Segmentation Readout Keeps"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11926"
tags: ["开放词表分割", "类别坍缩", "词表距离"]
---

# Text Alone Predicts Which Classes a Segmentation Readout Keeps

发现仅凭类别名列表即可预测分割读出会丢失哪些类别（AUROC 0.69-0.96），并给出无需重训的幅度调节恢复方法。

[阅读原文](https://arxiv.org/abs/2611.11926)

## 内容

arXiv:2611.11926v1 Announce Type: cross
Abstract: An open-vocabulary segmentation readout silently loses a class deployed beyond its training categories. It still emits masks with high confidence, but the class never wins a single pixel. The training loss falls anyway, and mIoU can even rise while classes die. We show that which classes collapse is written in the class-name list alone. Before any image is seen, we rank each class's collapse risk from its text similarity to the training vocabulary alone. The ranking holds at AUROC 0.69-0.96 across nine model families, twelve backbones and eight pretraining recipes. Two further families, measured only after the predictions were written down, land in the same band. What the list writes, it can rewrite. With identical images and a class's counterpart moved in or out of the training list, retraining flips that class's gain over the frozen baseline by 21 IoU points; swapping in unrelated names changes nothing. We find a vocabulary-distance mechanism behind the collapse. Collapsed classes lose every vote to near-name neighbors, but in the frozen features they survive. Turning down the readout's amplitude, or stopping training early, brings them back, up to +16 points, without retraining; trained with its amplitude held down, the readout never collapses.
