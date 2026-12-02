---
title: "VibeVideoBench: Evaluating Multimodal Agents on Code-Driven Video Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 86
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.35864"
tags: ["VibeVideoBench", "多模态Agent", "代码生成视频"]
---

# VibeVideoBench: Evaluating Multimodal Agents on Code-Driven Video Generation

发布VibeVideoBench基准，评测9个Agent代码生成视频，最高严格成功率76.3%。

[阅读原文](https://arxiv.org/abs/2610.35864)

## 内容

arXiv:2610.35864v3 Announce Type: replace
Abstract: Multimodal agents can create videos by writing code and coordinating rendering and audio tools. Yet it remains unclear how reliably they can turn detailed specifications into complete videos. We introduce VibeVideoBench, a benchmark of 239 self-contained tasks across 12 categories in English and Chinese. Agents operate in their native harnesses within a sandbox and must deliver a finished video within one hour, with audio as required. No image or video generation models are available. Evaluation combines programmatic delivery checks, approximately 13,000 task-specific rubric checks, and whole-video quality assessment. Across nine frontier agent systems and 2,151 rollouts, GPT-6 Astra and Claude Opus 5.5 lead both the judge-based quality ranking and the human preference ranking. However, the highest strict task-success rate is only 76.3%. Agents typically build custom rendering pipelines, but their outputs still exhibit errors in required actions, state changes, and timing. Execution traces also reveal gaps between identifying a defect, revising the code, and delivering a corrected video. VibeVideoBench provides a testbed for evaluating video production as an end-to-end agent task, encompassing requirement satisfaction, audiovisual quality, and delivery reliability.
