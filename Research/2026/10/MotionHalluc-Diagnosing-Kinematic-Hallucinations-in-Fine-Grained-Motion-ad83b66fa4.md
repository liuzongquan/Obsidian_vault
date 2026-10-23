---
title: "MotionHalluc: Diagnosing Kinematic Hallucinations in Fine-Grained Motion Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.23061"
tags: ["MotionHalluc", "运动幻觉", "跨视频比较"]
---

# MotionHalluc: Diagnosing Kinematic Hallucinations in Fine-Grained Motion Reasoning

构建553对视频、1540题的跨视频运动幻觉基准，提出免训练PPV测量注入平均提升10.6%。

[阅读原文](https://arxiv.org/abs/2606.23061)

## 内容

arXiv:2606.23061v2 Announce Type: replace-cross
Abstract: Motion instruction generation in cross-video comparison aims to produce corrective feedback that describes the differences between a query and a reference motion. However, existing models often generate instructions that exhibit motion hallucinations, failing to reflect actual kinematic differences between paired videos. To systematically investigate these hallucinations, we introduce MotionHalluc, a dedicated benchmark for evaluating motion hallucinations in paired-video comparison. MotionHalluc comprises 1540 fine-grained questions over 553 video pairs, evaluating hallucinations along three core dimensions: (1)directional hallucination, (2)attributional hallucination, and (3)temporal hallucination. Extensive evaluations of state-of-the-art large multimodal models demonstrate high susceptibility to these hallucinations. Furthermore, we provide Perceive-Parse-Verify (PPV) as a training-free measurements extraction and verification baseline that converts candidate instructions into executable measurement queries and supplies kinematic measurements at inference time. Our results show that this simple measurements injection yields an average 10.6% performance gain across models, suggesting that motion reasoning with explicit quantitative measurements is a key factor in reducing hallucinations in cross-video comparison. Our code and dataset are available at https://github.com/Leocoding0971/MotionHalluc.
