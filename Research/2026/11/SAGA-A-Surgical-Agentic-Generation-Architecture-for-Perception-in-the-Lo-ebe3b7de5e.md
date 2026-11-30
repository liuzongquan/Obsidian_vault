---
title: "SAGA: A Surgical Agentic Generation Architecture for Perception-in-the-Loop Controllable Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37029"
tags: ["SAGA", "手术视频生成", "感知闭环"]
---

# SAGA: A Surgical Agentic Generation Architecture for Perception-in-the-Loop Controllable Video Generation

提出SAGA手术视频生成架构，以感知闭环智能体协调状态估计、验证与跨段反馈，并构建SurgControl-Bench。

[阅读原文](https://arxiv.org/abs/2611.37029)

## 内容

arXiv:2611.37029v1 Announce Type: new
Abstract: Recent advances in video generation provide new opportunities for surgical video synthesis, yet controllable surgical video generation remains challenging due to the stochastic nature of generative models and the strict requirements on instrument manipulation and surgical consistency. Existing approaches typically follow an open-loop paradigm, assuming that generated videos faithfully execute the given motion commands, which may lead to visually plausible but uncontrollable surgical motions. In this work, we propose SAGA, a Surgical Agentic Generation Architecture for perception-in-the-loop controllable video generation. SAGA decouples frozen video synthesis from perception-driven control through an agent that coordinates state estimation, verification, refinement, and cross-segment feedback. Goal gating separates motion requirements from structural ranking, while observed outcomes guide subsequent commands without generator training. We further introduce SurgControl-Bench, a benchmark that jointly evaluates responsiveness to trajectory inputs, image-space geometric consistency, and instrument appearance consistency. Experiments across four frozen generator families characterize the effects and trade-offs of search, verification, refinement and feedback. Independent TAPIR evaluation shows lower endpoint error with best-of-six selection across all four hosts, while DINOv2 measurements and geometric diagnostics characterize verification trade-offs and refinement gains on the shared evaluation set.
