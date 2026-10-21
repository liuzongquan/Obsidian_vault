---
title: "Memory Internalization via Test-Time Training for Long-Video Understanding"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26910"
tags: ["MIT³", "测试时训练", "长视频理解"]
---

# Memory Internalization via Test-Time Training for Long-Video Understanding

提出MIT³将长视频写入视频专属自适应参数并蒸馏视觉记忆，实现免视频输入的文本问答，在LVBench等基准数据高效。

[阅读原文](https://arxiv.org/abs/2610.26910)

## 内容

arXiv:2610.26910v1 Announce Type: new
Abstract: Long-video understanding often requires answering many questions about a single video whose evidence is distributed across extended temporal contexts. Conventional video-language models repeatedly encode frames or retrieve visual evidence for every question. Parameterized video memory offers a write-once alternative, but existing methods rely primarily on synthesized text and fixed adaptation configurations, leaving open where video knowledge should be written and how visual evidence should shape the memory. We introduce Memory Internalization via Test-Time Training (MIT^3), a per-video adaptation framework that writes each long video into compact, video-specific adaptive parameters for video-free, text-only question answering. Under compact multi-scale supervision, causal tracing measures the causal memory utility of each model layer for video-grounded answering and selects video-specific adaptation locations. Visual memory distillation then trains the text-only memory to reproduce the representation change induced by the relevant video clip, preserving the internal effect of visual evidence beyond textual supervision. Across LVBench, LongVideoBench, and Video-MME, MIT^3 achieves data-efficient video-free question answering with substantially fewer synthesized samples than prior parameterized video-memory methods, demonstrating that effective video internalization depends on both where knowledge is written and how visual evidence is distilled into the model.
