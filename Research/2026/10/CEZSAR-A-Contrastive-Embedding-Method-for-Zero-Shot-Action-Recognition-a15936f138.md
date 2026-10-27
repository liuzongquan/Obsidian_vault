---
title: "CEZSAR: A Contrastive Embedding Method for Zero-Shot Action Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.01165"
tags: ["零样本动作识别", "对比学习", "CEZSAR"]
---

# CEZSAR: A Contrastive Embedding Method for Zero-Shot Action Recognition

提出CEZSAR联合嵌入与自动负采样方法，在UCF-101和Kinetics-400取得零样本动作识别最优结果。

[阅读原文](https://arxiv.org/abs/2605.01165)

## 内容

arXiv:2605.01165v2 Announce Type: replace
Abstract: This paper proposes a novel Zero-Shot Action Recognition~(ZSAR) method based on contrastive learning. In ZSAR, we aim to classify examples from classes that were missing during training. Two well-known problems remain in ZSAR: the semantic gap and the domain shift. A semantic gap occurs because label representations come from the textual domain (i.e., language models) and must be associated with visual representations (i.e., CNNs, RNNs, transformer-based). This multimodal nature implies that the semantic properties of the two spaces are not identical. On the other hand, the domain shift arises from differences between the training and test sets and is inherent to ZSAR once the test set is unknown. One of the most promising methods to address both issues is learning joint embedding spaces. Therefore, we propose a new model that encodes videos and sentences in a joint embedding space, trained by aligning videos with their natural-language descriptions. We design an automatic negative sampling procedure to augment the training dataset and generate unpaired data, i.e., visual appearance and unrelated descriptions. Our results are state-of-the-art on the UCF-101 and Kinetics-400 datasets under several split configurations. Our code is available at https://github.com/valterlej/cezsar.
