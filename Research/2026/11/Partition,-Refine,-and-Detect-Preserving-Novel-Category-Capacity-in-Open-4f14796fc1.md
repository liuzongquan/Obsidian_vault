---
title: "Partition, Refine, and Detect: Preserving Novel Category Capacity in Open-Vocabulary Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12976"
tags: ["PR-OVD", "开放词表检测", "新类容量"]
---

# Partition, Refine, and Detect: Preserving Novel Category Capacity in Open-Vocabulary Object Detection

提出划分-精炼框架为开放词表检测保留新类容量，新类指标平均提升6.5%。

[阅读原文](https://arxiv.org/abs/2611.12976)

## 内容

arXiv:2611.12976v1 Announce Type: new
Abstract: Open-vocabulary object detection (OVD) expects the model trained on base classes to recognize both base and novel classes at inference. Typical methods rely on CLIP-style vision-language embeddings, yet the learned space is often biased toward base categories, with limited effective capacity preserved for novel concepts. Such a base-dominated representation can compress novel semantics, leading to semantic collapse and mis-calibrated confidence at inference. To address this issue, we present PR-OVD, a partition-and-refine framework that explicitly reserves capacity for novel categories and strengthens category separation, while being seamlessly integrated into different detector architectures. Specifically, PR-OVD first performs coarse partitioning to build global divisions for base, novel, and an explicit background partition in both visual and textual modalities, preventing object-irrelevant embeddings from leaking into category-specific representations. It then applies category-level refinement within each partition to sharpen decision boundaries and alleviate the lack of fine-grained region-level pretraining in CLIP. To further provide reliable visual anchors for novel categories, we design a cognitively inspired Structure Prompt (SP) that encodes both egocentric attributes and allocentric context, facilitating stable partition-and-refine learning. Extensive experiments on two OVD benchmarks show that PR-OVD delivers an average 6.5\% proportional improvement on novel categories over the state-of-the-art methods. Notably, PR-OVD also benefits other open-vocabulary tasks, including segmentation and classification, further confirming its effectiveness and generality.
