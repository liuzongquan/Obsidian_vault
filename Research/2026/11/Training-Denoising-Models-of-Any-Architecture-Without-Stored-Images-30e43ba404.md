---
title: "Training Denoising Models of Any Architecture Without Stored Images"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 84
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24223"
tags: ["教师监督", "扩散模型", "无图像训练"]
---

# Training Denoising Models of Any Architecture Without Stored Images

提出教师监督训练，使连续时间扩散与流模型无需存储图像即可从随机初始化训练，在CIFAR-10上接近教师模型。

[阅读原文](https://arxiv.org/abs/2611.24223)

## 内容

arXiv:2611.24223v1 Announce Type: new
Abstract: Can a pretrained denoising model replace the dataset used to train it? We investigate this question through teacher-supervised training, showing for the first time that continuous-time diffusion and flow models of any architecture and size can be trained from random initialization without stored images. Our students regress the teacher's velocity on a rolling pool of noisy samples, advanced along trajectories of random step counts to obtain independent, dense and approximately continuous noise levels. This saves considerable storage for large datasets and applies even when the data are unreleased or private. Our experiments include 12 teachers of 6 families and 6 datasets. Our method outperforms standard training of the same network on CIFAR-10 for students 4x smaller than the teacher, comes within 0.75 to 1.92 FID of it at the teacher's size and surpasses training on teacher-generated images and step reduction methods without teacher-based initialization. Our code is available at https://github.com/mever-team/ddm.
