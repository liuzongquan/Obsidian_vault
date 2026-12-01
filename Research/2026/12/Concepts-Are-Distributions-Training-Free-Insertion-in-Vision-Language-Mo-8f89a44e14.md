---
title: "Concepts Are Distributions: Training-Free Insertion in Vision-Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39120"
tags: ["概念分布", "视觉插入", "VLM"]
---

# Concepts Are Distributions: Training-Free Insertion in Vision-Language Models

发现VLM视觉token中概念需用低秩高斯分布表示，单方向难以插入物体，协方差表示可在无训练下完成插入。

[阅读原文](https://arxiv.org/abs/2611.39120)

## 内容

arXiv:2611.39120v1 Announce Type: cross
Abstract: Many activation-steering methods represent a concept as a direction in activation space. We test whether this representation also supports object insertion in the visual tokens of frozen vision-language models (VLMs). We find a clear asymmetry. A single direction can suppress an object, but it does not reliably introduce an object that is absent from the image. Learned directions, text-derived directions, and individual real activations all perform poorly. We show that the limitation is distributional. Repeating one concept vector across visual tokens can match the mean while collapsing covariance. By contrast, sampling the tokens from a Gaussian whose mean and covariance match those of real object activations performs on par with transplanting a real object. We therefore store each concept as a low-rank Gaussian estimated from a few images. On CLIP-L/14, four covariance directions are sufficient, giving a 20 KB representation per concept. Other vision encoders require modestly higher rank. The method requires no training and no reference image at inference time, can be used without modification with three language models that share a vision encoder, extends to two further models with different encoders, and works without object-location annotations. Our results show that the covariance first makes the concept mean readable and that its concept-specific part then contributes identity. This suggests that, for object insertion, a concept in the visual stream is better described by a distribution over tokens than by a single direction.
