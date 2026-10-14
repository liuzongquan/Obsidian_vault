---
title: "Differential Privacy Protected Preference Alignment on Survey Derived Data"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16458"
tags: ["差分隐私", "偏好对齐", "标签DP"]
---

# Differential Privacy Protected Preference Alignment on Survey Derived Data

用标签差分隐私在问卷派生偏好数据上做隐私保护对齐，标签级机制优于梯度级。

[阅读原文](https://arxiv.org/abs/2610.16458)

## 内容

arXiv:2610.16458v1 Announce Type: cross
Abstract: Preference alignment enables language models to better reflect human values, but the preference data contains sensitive information, especially when derived from surveys about political beliefs, social norms, religion, gender attitudes, and cultural values. This paper studies privacy-preserving alignment on questionnaire-derived data from the World Values Survey, where supervision takes the form of ordinal labels rather than standard pairwise rankings. Existing efforts mainly focus on general privacy protections upon model training, while data-specific methods for survey data remain unexplored. We first show the vulnerability of aligned models, then formulate the task as rating prediction and introduce label differential privacy. Building on this formulation, we construct a differential private pipeline utilizing three privacy mechanisms: randomized response, exponential mechanism, and DP-SGD. Experiments show that simple label-level mechanisms outperform gradient-level methods, and proper aggregation function for preprocessing also make large contribution. The new fine-grained private comparison motivates explorations toward language model alignment with formal privacy guarantees.
