---
title: "Mixture-of-Readers (MoRe): Enabling Scanpath Generation for Different Reader Groups"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03499"
tags: ["MoRe", "眼动轨迹", "阅读认知"]
---

# Mixture-of-Readers (MoRe): Enabling Scanpath Generation for Different Reader Groups

提出混合专家模型MoRe生成不同读者群体的扫视路径，在预测性能与组内外多样性上均改善。

[阅读原文](https://arxiv.org/abs/2612.03499)

## 内容

arXiv:2612.03499v1 Announce Type: new
Abstract: Eye movements during reading constitute a rich behavioural signal of moment-to-moment cognitive processing. As such, they have long served as a central dependent variable in psycholinguistic research, and, recently, have been leveraged for cognitively enhancing language models. However, eye-tracking data are scarce, which has motivated the development of deep learning models of eye movements during reading. Previous work has shown that these models benefit from training on multiple reader groups, partly because this increases the amount of training data. A central limitation of previous approaches, however, is that, despite being trained on heterogeneous data, the models generate overly homogeneous scanpaths and fail to capture group-specific reading patterns. Preserving such group-level differences is important for both psycholinguistic and NLP research. In this paper, we introduce Mixture-of-Readers (MoRe), a model based on a mixture-of-experts architecture for generating group-specific scanpaths. We experiment with different routing mechanisms and evaluate our approach by predicting scanpaths for dyslexic and neurotypical L1, as well as L2 readers across English and Danish. We evaluate the models in terms of predictive performance and their ability to preserve scanpath diversity between and within reader groups. We further analyse the expert selection patterns across the reader groups.
