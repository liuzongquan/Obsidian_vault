---
title: "VidSum-R1: Optimizing Video-to-Video Summarization with GRPO"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41138"
tags: ["VidSum-R1", "GRPO", "视频摘要"]
---

# VidSum-R1: Optimizing Video-to-Video Summarization with GRPO

提出VidSum-R1，用SFT与GRPO训练视频LLM输出可变长区间评分，提升视频摘要。

[阅读原文](https://arxiv.org/abs/2611.41138)

## 内容

arXiv:2611.41138v1 Announce Type: new
Abstract: Generic video-to-video summarization aims to select informative content from a video to form a video summary under a predefined duration budget. Earlier methods in this domain score frozen visual features or intermediate captions, which limits representation quality. Recent generative approaches based on large language models (LLMs) are typically trained via supervised methods, without explicitly optimizing task-specific metrics. To address these limitations, we introduce VidSum-R1, a framework, which adapts a pretrained video LLM through supervised fine-tuning (SFT) and Group Relative Policy Optimization (GRPO). In contrast to other generative methods that output or score only the selected frames, our model learns an adaptive variable-length interval representation that scores the entire video timeline in a single LLM response. This lets the model adapt the temporal granularity of its scores to each video. SFT establishes this representation from reference importance score annotations. Furthermore, in contrast to prior generative methods that typically perform supervised training only, we introduce GRPO-style training, jointly optimizing two summarization-specific rewards via reinforcement learning (reference-summary overlap and frame-score mean squared error). We evaluate our proposed approach on the large-scale VideoXum and Mr.~HiSum video summarization datasets, showing that our model achieves state-of-the-art results among all compared methods in the literature, across 3 metrics on both datasets, while also studying and highlighting the limitations of the evaluation protocols with respect to the F1 metric.
