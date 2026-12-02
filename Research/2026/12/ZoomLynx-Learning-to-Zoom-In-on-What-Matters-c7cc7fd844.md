---
title: "ZoomLynx: Learning to Zoom In on What Matters"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40816"
tags: ["ZoomLynx", "主动视觉推理", "缩放策略"]
---

# ZoomLynx: Learning to Zoom In on What Matters

提出ZoomLynx学习何时检查、向哪缩放与何时停止，4B模型在ZoomBench超过GPT-5.5。

[阅读原文](https://arxiv.org/abs/2611.40816)

## 内容

arXiv:2611.40816v2 Announce Type: replace
Abstract: Active reasoning matters. High-resolution visual tasks require models to seek local evidence and adapt their next move to what they observe. Yet base vision-language models may repeat uninformative zoom calls without correcting localization or recognizing when to stop. Existing approaches compensate for localization errors through multi-round search, region refinement, and feedback verification, increasing inference cost. Effective visual reasoning therefore calls for a structured observation process in which reasoning guides evidence acquisition and actual observations shape subsequent decisions. We introduce ZoomLynx, a visual reasoning agent named for the lynx's keen sight and agility. Using a single zoom tool, ZoomLynx organizes evidence acquisition around three explicit decisions: When to inspect, Where to zoom, and when to Stop. To supervise these decisions, we develop a data pipeline that converts real tool interactions into structured training trajectories tailored to the model's current capabilities. Drawing on both successful and failed observations, the pipeline provides complementary supervision for selective inspection, recovery, and stopping. We learn observation policies from these trajectories through Selective Zoom Training and subsequent preference optimization. We further introduce Aperture-580, a benchmark for a more comprehensive evaluation of active visual reasoning. On ZoomBench and V\*Bench, the 4B GSPO model scores above GPT-5.5 and Gemini-3.1-pro in their direct-answer settings. Behavioral analyses show reduced unnecessary calls and improved evidence localization. These results demonstrate the value of coupling structured observation data with policy learning to enable purposeful zooming for active visual reasoning.
