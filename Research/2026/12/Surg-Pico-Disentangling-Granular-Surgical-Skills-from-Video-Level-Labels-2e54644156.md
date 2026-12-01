---
title: "Surg-Pico: Disentangling Granular Surgical Skills from Video-Level Labels"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38649"
tags: ["Surg-Pico", "手术技能评估", "多示例学习"]
---

# Surg-Pico: Disentangling Granular Surgical Skills from Video-Level Labels

用多示例部分标签学习把视频级评分拆到片段级，JIGSAWS上平均斯皮尔曼相关0.69，超此前最好0.07。

[阅读原文](https://arxiv.org/abs/2611.38649)

## 内容

arXiv:2611.38649v1 Announce Type: new
Abstract: Performance is mostly assessed at a few key moments across an exercise; despite this, deep-learning approaches to surgical skill assessment typically regress a single score from an entire video. This is further complicated by low inter-rater agreement, making a global score a noisy and ambiguous supervision target. We introduce Surg-Pico, a multiple-instance partial-label learning framework that addresses both challenges. Building on PiCO+, Surg-Pico assigns skill levels to individual clips, separating those consistent with video-level labels from those affected by label ambiguity. On JIGSAWS, Surg-Pico achieves a mean Spearman correlation of 0.69 across OSATS criteria, outperforming the best previous method by 0.07. On AIxSuture, it reaches 83% of the performance ceiling imposed by inter-rater reliability on the GRS. Beyond its improved predictive performance, Surg-Pico provides interpretable temporal skill profiles, suggesting that skill-related signals are concentrated in critical surgical gestures.
