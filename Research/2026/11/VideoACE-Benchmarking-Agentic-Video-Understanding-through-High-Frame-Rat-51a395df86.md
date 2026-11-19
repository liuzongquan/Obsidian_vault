---
title: "VideoACE: Benchmarking Agentic Video Understanding through High-Frame-Rate Actions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24184"
tags: ["VideoACE", "智能体视频理解", "高帧率动作"]
---

# VideoACE: Benchmarking Agentic Video Understanding through High-Frame-Rate Actions

提出VideoACE基准，含1000道高帧率动作多选题与工具+用户模拟环境，评估模型主动取证与修正判断的能力。

[阅读原文](https://arxiv.org/abs/2611.24184)

## 内容

arXiv:2611.24184v1 Announce Type: cross
Abstract: Agentic video understanding requires models to actively interact with video environments to gather evidence and form judgments. Evaluating this capability therefore requires assessing whether models can translate opportunities for interaction into better understanding. We introduce VideoACE, a benchmark for assessing video understanding under conditions that support sustained interaction. We focus on high-frame-rate action videos, where rapid, subtle changes make targeted observation especially valuable. The benchmark comprises 1,000 multiple-choice questions spanning six categories of fine-grained action understanding, accompanied by temporal evidence annotations and user hints screened for answer leakage. Its evaluation environment combines video inspection tools with a user simulator, allowing models to adjust temporal coverage, sampling density, and spatial detail, and to revisit evidence and revise their judgments under simulated user feedback. We evaluate single-pass observation, autonomous tool use, and tool use combined with user feedback to examine how effectively models exploit these opportunities. Evaluation of five models reveals distinct patterns in how they acquire evidence and respond to opportunities for further interaction. These findings establish VideoACE as a testbed for examining agentic video understanding beyond performance under a fixed observation setting.
