---
title: "RSI-Prime: Training Models to Train Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23138"
tags: ["RSI-Prime", "自主后训练", "GLM-5.3"]
---

# RSI-Prime: Training Models to Train Models

构建350条训练实验轨迹的RSI-Prime数据集，GLM-5.3在PostTrainBench上相对提升31.95%。

[阅读原文](https://arxiv.org/abs/2611.23138)

## 内容

arXiv:2611.23138v1 Announce Type: new
Abstract: Enabling large language models (LLMs) to autonomously conduct training and improve target models is an important foundation for recursive self-improvement (RSI). As LLMs expand their role from being trained to conducting training, their model-training capability warrants dedicated study and systematic development. To this end, we construct RSI-Prime, a dataset for improving model-training capability, comprising 350 complete experimental trajectories across seven task categories. To help LLMs learn to make high-quality experimental decisions from training practice, we perform fine-grained decision identification and quality annotation, then apply decision-level loss masking to exclude supervision on low-quality behavior. Experiments with GLM-5.3 on PostTrainBench, a benchmark for autonomous post-training, show that training on RSI-Prime yields a 31.95% relative improvement in overall performance over the original GLM-5.3, highlighting a path toward future RSI systems in which models autonomously sustain their own advancement.
