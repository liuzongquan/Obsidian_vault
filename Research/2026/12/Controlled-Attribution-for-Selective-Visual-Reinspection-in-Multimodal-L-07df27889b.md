---
title: "Controlled Attribution for Selective Visual Reinspection in Multimodal LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02370"
tags: ["SVR", "视觉重检", "多模态LLM"]
---

# Controlled Attribution for Selective Visual Reinspection in Multimodal LLMs

用重复图、中心裁剪等对照控制实验研究多模态LLM选择性视觉重检，区分增益来源。

[阅读原文](https://arxiv.org/abs/2612.02370)

## 内容

arXiv:2612.02370v1 Announce Type: cross
Abstract: Multimodal large language models typically apply one visual processing path to questions with sharply different evidence requirements. A localized second view can reveal small objects or text, but it can also add cost, remove global context, or induce a generic second-pass effect. Accuracy gains alone therefore leave the source of improvement ambiguous. We present a controlled study of selective visual reinspection for frozen multimodal models. Active utility records repairs of incorrect direct answers and harms to correct ones, while matched controls replace the question-conditioned crop with a repeated original image, center crop, or random crop. On the pooled detail-centric family, localized reinspection outperforms all three controls under cluster-aware tests, while confidence routing concentrates positive utility on selected examples. A fixed-answerer intervention raises InternVL3 accuracy when its self-predicted crop is replaced by a Qwen-predicted crop, indicating that localization quality is a major bottleneck on V\*. MMVP and Diagram+Table reveal generic reconsideration and lost-context failure modes. Reinspection helps when the acquired view supplies relevant evidence without removing necessary context. The code is publicly available at https://github.com/detimage123/SVR.
