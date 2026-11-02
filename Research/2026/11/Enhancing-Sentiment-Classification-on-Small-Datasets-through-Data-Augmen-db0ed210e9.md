---
title: "Enhancing Sentiment Classification on Small Datasets through Data Augmentation and Transfer Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41518"
tags: ["数据增强", "回译", "情感分类"]
---

# Enhancing Sentiment Classification on Small Datasets through Data Augmentation and Transfer Learning

对比EDA、回译与上下文替换三种数据增强在小样本情感分类上的效果，上下文增强对BERT最稳定有效。

[阅读原文](https://arxiv.org/abs/2610.41518)

## 内容

arXiv:2610.41518v1 Announce Type: cross
Abstract: Small-scale sentiment classification often suffers from data scarcity, which limits the generalization ability of the models. This study evaluates and compares the effectiveness of three data augmentation strategies: Easy Data Augmentation (EDA), back-translation, and contextual token substitution (nlpaug-style), with both traditional machine learning classifiers (Logistic Regression, Random Forest) and transformer-based models (BERT). We perform a comprehensive empirical comparison with low-resource sentiment datasets by summarizing the results of recent studies and performing targeted head-to-head experiments. Our findings indicate that all augmentation methods improve performance. Contextual augmentation yields the most consistent gains for BERT models, while EDA and back-translation provide greater benefits for traditional classifiers. These insights help guide the selection of data augmentation techniques tailored to model type and dataset size, filling a critical gap in research on data augmentation for sentiment classification on small datasets.
