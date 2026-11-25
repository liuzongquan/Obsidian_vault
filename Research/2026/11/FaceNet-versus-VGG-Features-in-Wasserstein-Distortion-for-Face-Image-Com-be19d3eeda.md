---
title: "FaceNet versus VGG Features in Wasserstein Distortion for Face Image Compression"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32220"
tags: ["FaceNet", "人脸压缩", "Wasserstein失真"]
---

# FaceNet versus VGG Features in Wasserstein Distortion for Face Image Compression

用FaceNet特征替换VGG构建Wasserstein失真，20张人脸压缩图主观偏好率72.5%。

[阅读原文](https://arxiv.org/abs/2611.32220)

## 内容

arXiv:2611.32220v1 Announce Type: new
Abstract: Wasserstein distortion (WD) compares local statistics of deep features and has been used to optimize learned image codecs for perceptual quality, but existing WD objectives rely on features from networks trained for generic image classification, such as VGG. We ask whether features from a face recognition network better reflect the perceived quality of compressed faces. In the Cool-Chic codec, we replace the VGG features in a WD-based objective with intermediate feature maps of FaceNet, and compare the two objectives on 20 LFW face images at a matched average bitrate of about 0.15 bits per pixel. In a preliminary pairwise human study, FaceNet-based reconstructions were preferred in 72.5% of judgments and by a majority of participants on 16 of the 20 images. These results suggest that the choice of feature network inside WD affects the perceived quality of face images, and that face recognition features are a promising direction for face-aware perceptual compression.
