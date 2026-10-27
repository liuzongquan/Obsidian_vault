---
title: "A Computer Vision Approach to Visual Fraud Detection in Phishing Websites Using YOLOv8"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 65
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.34015"
tags: ["YOLOv8", "钓鱼网站", "视觉检测"]
---

# A Computer Vision Approach to Visual Fraud Detection in Phishing Websites Using YOLOv8

用YOLOv8对整页网页截图做钓鱼识别，留出测试集准确率92%，单图约100毫秒，数据增强后误报率降11%。

[阅读原文](https://arxiv.org/abs/2609.34015)

## 内容

arXiv:2609.34015v2 Announce Type: replace-cross
Abstract: Phishing remains one of the most common vectors for financial and identity fraud, and most detection systems still rely on inspecting a page's URL, HTML markup, or domain registration history. These signals are easy for an attacker to rotate or obfuscate, and they say very little about what actually convinces a victim to hand over a password or a card number: the way the page looks. This paper describes a visual, image-based approach to phishing detection that treats a rendered webpage the same way a human eye would, as a picture that either matches a trusted brand or doesn't. A YOLOv8 convolutional neural network was trained to classify full-page website screenshots as phishing or legitimate based on layout, logo placement, color scheme, and login-form structure, rather than on text extracted from the page. The system reached 92% classification accuracy on a held-out test set, processed a single screenshot in roughly 100 milliseconds, and, after a round of data augmentation aimed specifically at lighting, compression, and scaling variation, cut the false-positive rate by 11% relative to the pre-augmentation baseline. The paper walks through the dataset construction, the augmentation strategy, the model architecture and training setup, and the resulting performance, and closes with a discussion of where this kind of visual detector fits alongside, rather than instead of, existing URL- and content-based defenses.
