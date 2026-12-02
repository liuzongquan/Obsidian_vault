---
title: "Learning Color Grading, No Photo Sharing: Federated Aesthetic Preference Learning for Personalized Image Enhancement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.27659"
tags: ["FedPAIE", "联邦学习", "色彩调色"]
---

# Learning Color Grading, No Photo Sharing: Federated Aesthetic Preference Learning for Personalized Image Enhancement

提出联邦个性化美学图像增强框架FedPAIE，不上传照片即可在设备端学习用户调色偏好，增强器单图约1毫秒、约1MB。

[阅读原文](https://arxiv.org/abs/2607.27659)

## 内容

arXiv:2607.27659v2 Announce Type: replace-cross
Abstract: Users take photographs with smartphones and often retouch them with automatic enhancement, but a single built-in style cannot match the color-grading taste of every user, and learning that taste centrally requires uploading personal photographs and ratings, which conflicts with user privacy. We present FedPAIE, a federated personalized aesthetic image enhancement framework that learns user-specific color grading on consumer devices without uploading photographs or ratings. Devices jointly train a lightweight aesthetic scorer through federated learning with square-root device weighting. On the device of a new user, a few ratings calibrate this scorer, which is then frozen to guide a compact lookup-table enhancer on the user's ordinary unrated photographs. Only the coefficient predictor of the enhancer is updated, and fidelity terms with an excess-gap penalty keep the output natural. After adaptation, the device keeps only the compact enhancer, which runs in about one millisecond per image and stores about one megabyte per user. Experiments on users unseen during federated training show that federated preference learning generalizes better than centralized training, that the adapted enhancers capture the taste of their own users and outperform user-agnostic enhancement methods, and that a single factor adjusts the strength of personalization. The code is available at https://github.com/LouckXu/FedPAIE.
