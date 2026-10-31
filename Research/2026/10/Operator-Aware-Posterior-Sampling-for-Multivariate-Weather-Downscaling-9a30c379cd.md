---
title: "Operator-Aware Posterior Sampling for Multivariate Weather Downscaling"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.39592"
tags: ["气象降尺度", "后验采样", "扩散先验"]
---

# Operator-Aware Posterior Sampling for Multivariate Weather Downscaling

提出算子感知后验采样，用扩散先验和逐通道梯度归一化做气象降尺度。

[阅读原文](https://arxiv.org/abs/2610.39592)

## 内容

arXiv:2610.39592v1 Announce Type: new
Abstract: Statistical downscaling is the task of reconstructing high-resolution meteorological fields from coarse inputs. A principled approach formulates downscaling as a Bayesian inverse problem, using a diffusion prior over high-resolution fields and incorporating the coarse field only at inference through a likelihood. This decouples the prior from the coarse source, allowing one pretrained model to adapt to different sources. However, two challenges limit this flexibility: (1) when coarse and target fields come from different reanalysis systems, no fixed coarsening operator can capture their relationship; and (2) guidance gradients can differ by orders of magnitude across variables, making a single guidance strength ineffective. This paper addresses both challenges within the guidance loop, leaving the prior unchanged. We learn the forward operator from paired data and normalize the gradient per channel. We show that this normalization corresponds to steepest descent under a block-max norm, allowing a single guidance strength across variables. Our code is publicly available at https://github.com/CarloSaccardi/operator-aware-weather-downscaling.
