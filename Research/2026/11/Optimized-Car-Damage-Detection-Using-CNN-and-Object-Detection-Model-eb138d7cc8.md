---
title: "Optimized Car Damage Detection Using CNN and Object Detection Model"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 68
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10001"
tags: ["车损检测", "CNN", "目标检测"]
---

# Optimized Car Damage Detection Using CNN and Object Detection Model

提出两级车损检测架构，先用CNN分类清晰/损坏图像，再用目标检测定位划痕、凹痕、玻璃破碎和撞毁，报告CNN准确率98%、检测mAP 0.5。

[阅读原文](https://arxiv.org/abs/2611.10001)

## 内容

arXiv:2611.10001v1 Announce Type: new
Abstract: Car damage detection systems play a vital role in scenarios, like the insurance claims process, accident reporting systems, or a documented write-up of the various damages a vehicle in a car garage exhibits upon entry and exit. This paper presents a two-fold model architecture encompassing a convolutional neural network used to classify the collected input samples as clear or damaged, thereby filtering out the undamaged images, before the input is passed on to the object detection layer for further localization and classification of defects into Scratch, Dent, Glass Shatter, and Smash. A deviation from the focus of related work, this paper poses the use of unified models while applying transfer learning techniques to augment performance that caters to multiple use cases. The design of this model has been made to optimize performance by incorporating the two models to streamline the processing of input samples. The model boasts significant performance with accuracies of 98% for the CNN layer and 0.5 mAP for the object detection layer. However, the metric for the object detection layer seems to understate its performance due to reasons discussed within the paper.
