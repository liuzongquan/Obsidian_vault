---
title: "Taomate-F1: Trajectory-Aware Streaming Audio-Visual Generation from First and Last Frames"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38003"
tags: ["Taomate-F1", "流式音视频", "首尾帧生成"]
---

# Taomate-F1: Trajectory-Aware Streaming Audio-Visual Generation from First and Last Frames

提出首个流式首尾帧到视频音频生成方法Taomate-F1，在168个一分钟转场上八项质量指标领先。

[阅读原文](https://arxiv.org/abs/2611.38003)

## 内容

arXiv:2611.38003v1 Announce Type: cross
Abstract: Interactive digital humans and live storytelling require real-time audiovisual streams whose visual evolution remains controllable over long durations. First and last frames guide each segment toward a specified visual state, while linking successive transitions through shared boundary states supports smooth long-video continuation. The challenge is to reach these targets while preserving temporal continuity, since emitted content becomes irreversible history that constrains subsequent generation. We introduce \emph{Taomate-F1}, which, to the best of our knowledge, is the first method for streaming first-and-last-frame-to-video-and-audio (FL2VA) generation. Given two boundary images, text, and a duration, our model causally emits synchronized audiovisual blocks. During distillation, we encode the target image at its global terminal time using rotary position embeddings and combine endpoint reconstruction with supervision of intermediate spatial structure and temporal change from paired teacher trajectories. Full-chain gradients propagate this supervision through every retained denoising step within each block. We then refine the distilled generator through reinforcement learning with Cross-Block Group Relative Policy Optimization (CB-GRPO). Building on consistency-model policy optimization, CB-GRPO propagates reward-weighted losses from later blocks through selected history dependencies into earlier content generation. Quality and terminal-image rewards define preferences over complete rollouts. On 168 one-minute transitions, Taomate-F1 leads on eight of nine quality metrics, including temporal stability and color consistency. At ten seconds, its quality is comparable to the bidirectional base model.
