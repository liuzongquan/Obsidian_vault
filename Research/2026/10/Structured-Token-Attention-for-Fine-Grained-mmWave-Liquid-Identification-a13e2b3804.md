---
title: "Structured-Token Attention for Fine-Grained mmWave Liquid Identification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 65
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.27512"
tags: ["StructAttn", "毫米波", "液体识别"]
---

# Structured-Token Attention for Fine-Grained mmWave Liquid Identification

StructAttn用结构化token注意力做毫米波液体识别，FG-LiquID上五种子平均最佳准确率96.70%。

[阅读原文](https://arxiv.org/abs/2610.27512)

## 内容

arXiv:2610.27512v1 Announce Type: new
Abstract: Fine-grained liquid identification requires a classifier to distinguish similar substances from compact millimeter-wave measurements. We investigate structured-token attention, which represents a radar feature tensor through complementary antenna, feature, branch, and global views. The proposed StructAttn model embeds these views into eleven tokens and combines them with a three-layer transformer. Experiments on the public FG-LiquID data cover 30 liquids and 3,000 samples. Over five seeds on the released split, StructAttn achieves 96.70\% mean best-epoch accuracy, matching the original-recipe MMNet baseline and exceeding a scalar-token attention model by 1.50 percentage points. A five-seed probability ensemble reaches 97\%, corresponding to 18 errors among 600 test samples. Final-epoch and five-fold results complement the checkpoint-selected comparison, with StructAttn obtaining 95.30\% out-of-fold accuracy. Token and feature analyses show that structured views are useful for prediction, while residual confusions concentrate in water, soft-drink, and edible-oil classes. These results support structured tokenization as a practical design choice for attention-based liquid recognition.
