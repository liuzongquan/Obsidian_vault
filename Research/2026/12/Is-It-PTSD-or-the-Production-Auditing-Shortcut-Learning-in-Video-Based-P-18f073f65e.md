---
title: "Is It PTSD or the Production? Auditing Shortcut Learning in Video-Based PTSD Detection"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38070"
tags: ["PTSD检测", "捷径学习", "元数据偏差"]
---

# Is It PTSD or the Production? Auditing Shortcut Learning in Video-Based PTSD Detection

审计视频PTSD检测发现仅容器元数据即达AUC 0.986，背景探针0.945，提示模型依赖来源与制作特征。

[阅读原文](https://arxiv.org/abs/2611.38070)

## 内容

arXiv:2611.38070v1 Announce Type: cross
Abstract: Deep learning models have reported promising results in detecting post-traumatic stress disorder (PTSD) from interview videos. High scores, however, do not show that a model has learned patterns related to the condition. It may instead rely on how videos were recorded, produced or discussed. We investigate this possibility on PTSD in the Wild, a dataset of 634 public videos labeled through self-disclosure. We compare facial, behavioral, vocal and textual models with probes that never see the person. The evaluation becomes progressively stricter: subject-grouped, source-disjoint and metadata-balanced. Under subject-grouped evaluation, container metadata alone reaches an AUC of 0.986, and a background probe with the person removed reaches 0.945, comparable to facial models (0.93-0.96). The frame-selection, attention and temporal components of a reproduced recent system show no consistent advantage over simpler alternatives. On a metadata-balanced subset of 134 videos, facial models reach AUCs of 0.67-0.73, while interviewee-only voice reaches 0.886 and a transcript-only probe 0.923. The text signal persists after diagnostic and military terms are removed, suggesting that broader conversational content contributes. These findings do not establish what the models learn about PTSD itself. They do indicate that source, production and content differences may substantially influence performance on this benchmark.
