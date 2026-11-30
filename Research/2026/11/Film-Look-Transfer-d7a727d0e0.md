---
title: "Film Look Transfer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37237"
tags: ["AnswerPrint", "电影质感迁移", "免训练"]
---

# Film Look Transfer

提出AnswerPrint免训练电影质感迁移方法，按调色师两遍流程保持内容并迁移影调。

[阅读原文](https://arxiv.org/abs/2611.37237)

## 内容

arXiv:2611.37237v1 Announce Type: new
Abstract: A film's look is authored in the grading suite, where a colourist times every shot to a consistent visual signature, i.e., palette, tonality and texture. Matching new footage to that look remains a largely manual, time-consuming process. We study the still-image form of this step, which we term film look transfer (FLT): given a reel, a set of reference frames sampled from one film, transfer the film's shared look to a target frame while preserving its content and composition. Existing approaches, from colour transfer to single- and multi-reference diffusion and instruction-based editing, fall short in this task: none reads the look from a reel, carries it beyond colour and keeps the content intact at a practical per-shot cost. We introduce AnswerPrint, a training-free method built on a frozen diffusion model that follows the colourist's two-pass workflow: a primary grade transfers the global look, and a secondary pass reinstates the content's own attention inside a sparse structural matte, so that fine detail survives the grade. To evaluate FLT, we build Reel-30, a benchmark of thirty films in eight categories with metrics for film identity and local structure. On Reel-30, AnswerPrint achieves the best trade-off, and human studies with trained colourists and a video diagnostic show its practical value as an assistive tool for film post-production.
