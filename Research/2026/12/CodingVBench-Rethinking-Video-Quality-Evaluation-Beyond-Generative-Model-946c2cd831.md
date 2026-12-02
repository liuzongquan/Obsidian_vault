---
title: "CodingVBench: Rethinking Video Quality Evaluation Beyond Generative Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36927"
tags: ["CodingVBench", "视频质量评测", "代码生成视频"]
---

# CodingVBench: Rethinking Video Quality Evaluation Beyond Generative Models

提出CodingVBench评测代码渲染与像素生成视频，发现原生指标难以识别行为缺失。

[阅读原文](https://arxiv.org/abs/2611.36927)

## 内容

arXiv:2611.36927v2 Announce Type: replace
Abstract: Video generation benchmarks such as VBench assess visual quality and prompt adherence using metrics validated against human judgments on pixel-generated clips. Coding agents now answer the same prompts through executable scene programs. Yet action scores can reverse visible completion: a code-rendered baby wakes and stretches but scores zero, while a pixel-generated baby stays asleep but scores one. Recognition-based semantic scores can accept familiar content without verifying the requested event. We introduce CodingVBench, a benchmark for testing video evaluators across both production routes. It contains 360 matched code-rendered and MiniMax-H3 videos labeled by three annotators for task completion and visual preference, and 60 controlled pairs in which an edit to a verified scene program either removes a required behavior or only shifts the hue. Native modules often give an edited video the same score as its original, accept videos that lack the requested event, and rank aesthetics against human preference. Two eight-frame VLM judges outperform them in agreement with human completion, reaching 92.7% and 93.9% against 71.6%, and the primary judge ranks every behavioral violation below its original. Cross-route comparison therefore needs task completion, visual quality, and scoring coverage reported separately, and we will release the videos, labels, controlled pairs, and evaluation code.
