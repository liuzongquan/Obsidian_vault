---
title: "SegDis: Foreground Segmentation Followed by Type Discrimination for Salient and Camouflaged Object Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.11378"
tags: ["SegDis", "显著目标检测", "伪装目标检测"]
---

# SegDis: Foreground Segmentation Followed by Type Discrimination for Salient and Camouflaged Object Detection

将前景分割与类型判别解耦，在USC12K上以约八分之一参数取得更优分割与分类表现。

[阅读原文](https://arxiv.org/abs/2611.11378)

## 内容

arXiv:2611.11378v1 Announce Type: new
Abstract: Salient and camouflaged object detection (SOD and COD) both recover foreground support, yet most joint methods output only a binary mask and therefore cannot distinguish the type. USC12K distinguishes the two types, but its baseline USCNet still binds foreground existence to the type within a single normalization, so the failure source cannot be attributed. Our cross-task study shows that foreground localization transfers between SOD and COD, whereas type discrimination does not: a COD-only model recovers foreground on SOD images but its type judgement follows the training distribution rather than the foreground-background relation, so the two decisions require separate mechanisms. SegDis factorizes the output into an explicit foreground probability and a conditional type probability given foreground: FLR provides high-quality task-agnostic support, and RTA refines the SOD/COD assignment from the foreground-background relation without a task identifier. Because support is explicit, each ground-truth foreground pixel is classified as correct-type, type-swapped, or missed, so foreground-recovery and type-assignment errors are diagnosed separately. With PVT-v2-B2, SegDis attains 68.98% FG-mIoU and 78.35% mIoU on USC12K at about one-eighth of USCNet's parameters; CSCS is 5.75.
