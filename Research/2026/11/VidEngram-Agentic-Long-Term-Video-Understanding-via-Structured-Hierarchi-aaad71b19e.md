---
title: "VidEngram: Agentic Long-Term Video Understanding via Structured Hierarchical Memory"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 83
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18578"
tags: ["VidEngram", "分层记忆", "长视频问答"]
---

# VidEngram: Agentic Long-Term Video Understanding via Structured Hierarchical Memory

提出VidEngram，一次性构建分层记忆再回答长视频问题，OmniVideoBench上以37.0%优于单遍基线32.3%。

[阅读原文](https://arxiv.org/abs/2611.18578)

## 内容

arXiv:2611.18578v1 Announce Type: cross
Abstract: Long-video question answering is wasteful and lossy when a multimodal model must re-encode the same video for every query: context limits force sparse sampling or truncation, and no reusable representation remains for later questions. We present VidEngram, an agentic video QA system that builds a persistent hierarchical memory once at ingest and answers later questions from that memory. VidEngram captions video and audio jointly with Qwen2.5-Omni, consolidates segment memories into episode and entity layers, and uses a text-only agentic planner with specialized retrieval tools to produce grounded answers. The web interface makes this process inspectable: users can watch memory formation, inspect retrieval traces, verify cited evidence in the video player, and explore entity relationships. On the full OmniVideoBench, VidEngram with a GPT-5-mini planner outperforms a strong single-pass Qwen2.5-Omni baseline (37.0% vs. 32.3%), with gains concentrated on longer videos where single-pass coverage becomes sparse. Because perception is paid once, subsequent queries use low-cost text-only planning.
