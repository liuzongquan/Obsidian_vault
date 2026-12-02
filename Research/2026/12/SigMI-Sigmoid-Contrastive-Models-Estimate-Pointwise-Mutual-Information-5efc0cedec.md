---
title: "SigMI: Sigmoid Contrastive Models Estimate Pointwise Mutual Information"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00292"
tags: ["SigMI", "互信息估计", "图像配准"]
---

# SigMI: Sigmoid Contrastive Models Estimate Pointwise Mutual Information

证明SigLIP式sigmoid对比模型实为点对互信息估计，并据此设计全卷积SigMI用于医学图像配准。

[阅读原文](https://arxiv.org/abs/2612.00292)

## 内容

arXiv:2612.00292v1 Announce Type: new
Abstract: Histogram-based approximations of mutual information (MI) have long been used as multimodal similarity measures for medical image registration. Representation learning emerged as an alternative approach, but its connection to mutual information is lost when applied to image registration. We connect both lines of work by making explicit that sigmoid contrastive models like SigLIP estimate pointwise mutual information (PMI): trained to distinguish samples from a joint distribution from deranged pairs approximating the product of its marginals, their optimal logits recover PMI up to a correction for the sampling class prior. These sigmoidal mutual information estimators (SigMIs) can estimate calibrated PMI, independent of the training prior. Their estimation error can be described in terms of excess classification risk, and they provide information-theoretic interpretations of SigLIP's temperature and bias parameters. Applying our findings to medical image registration, we propose fully convolutional SigMIs that learn dense image representations whose dot products estimate local PMI. We train our models on domain-randomized synthetic images from just five brain segmentation maps. Across three registration algorithms and four datasets, two SigMI variants each win in 6 of 12 settings, together in 8. Our code and weights are available at https://github.com/aramis-lab/SigMI.
