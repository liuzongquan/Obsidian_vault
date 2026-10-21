---
title: "Interpreting Speaker Characteristics in the Dimensions of Self-Supervised Speech Features"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.03096"
tags: ["自监督语音", "说话人特征", "PCA"]
---

# Interpreting Speaker Characteristics in the Dimensions of Self-Supervised Speech Features

对自监督语音特征做PCA，发现主成分维度编码音高与性别，且可通过操纵维度改变特征。

[阅读原文](https://arxiv.org/abs/2603.03096)

## 内容

arXiv:2603.03096v3 Announce Type: replace-cross
Abstract: How do speech models trained through self-supervised learning structure their representations? Previous studies have looked at how information is encoded in feature vectors across different layers. But few studies have considered whether speech characteristics are captured \textit{within} individual dimensions of SSL features. In this paper, we specifically look at speaker information using PCA on utterance-averaged representations. For a range of SSL models, we find that the principal dimension that explains most variance encodes pitch and associated characteristics like gender. Other individual principal dimensions correlate with intensity, noise levels, the second formant, and higher frequency characteristics. We then use synthesis analyses to show that the dimensions for most characteristics are isolated from each other's influence. We further show that characteristics can be changed by manipulating the corresponding dimensions.
