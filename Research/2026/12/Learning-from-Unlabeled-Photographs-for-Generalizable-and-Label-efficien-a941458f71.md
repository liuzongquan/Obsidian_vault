---
title: "Learning from Unlabeled Photographs for Generalizable and Label-efficient Oral Image Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04709"
tags: ["DOVE", "口腔图像", "自监督预训练"]
---

# Learning from Unlabeled Photographs for Generalizable and Label-efficient Oral Image Analysis

用约53万张公开无标注口腔照片继续DINOv3自监督预训练得到DOVE，在少样本分类和分割上优于DINOv3。

[阅读原文](https://arxiv.org/abs/2611.04709)

## 内容

arXiv:2611.04709v2 Announce Type: replace
Abstract: Most AI models for oral photography rely on task-specific supervised learning, limiting cross-disease and cross-center transferability while requiring repeated expert annotation. General-purpose vision foundation models reduce label dependence but are pretrained on natural images and miss fine-grained intraoral cues, whereas institutional oral datasets remain scarce and fragmented. We investigated whether continued self-supervised pretraining on web-scale, publicly accessible unlabeled oral photographs improves transferability and label efficiency. We curated ~530,000 unlabeled oral photographs from public sources to develop DOVE (Dental Optical Visual Encoder) via continued self-supervised pretraining within the DINOv3 teacher-student self-distillation framework. Benchmarked against established baselines across 5 classification and 4 segmentation datasets from diverse populations and imaging sources under frozen-backbone and end-to-end finetuning protocols, DOVE achieved the strongest overall performance. With a frozen backbone and 20 labeled examples, DOVE outperformed the second-best model, DINOv3, by 4.37 percentage points in mean macro F1 (classification) and 4.80 percentage points in mean macro Dice (segmentation). Under end-to-end finetuning with only 10% of labeled data, DOVE retained at least 80% of the strongest baseline's full-data performance across most datasets. Qualitative retrieval and feature analyses further confirmed better-organized visual representations. Continued self-supervised pretraining on large-scale public oral photographs yields measurable gains in generalization and label efficiency, establishing DOVE as a transferable visual backbone for oral imaging under limited annotation. The pretrained model and data acquisition tools are available at https://renzheairen1.github.io/DOVE/.
