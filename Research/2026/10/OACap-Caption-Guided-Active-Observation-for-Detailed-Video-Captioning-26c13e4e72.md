---
title: "OACap: Caption-Guided Active Observation for Detailed Video Captioning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29327"
tags: ["OACap", "视频描述", "主动观察"]
---

# OACap: Caption-Guided Active Observation for Detailed Video Captioning

论文提出 OACap 视频描述 Agent，按缺失信息主动请求观察并迭代修正，配套 FSCap-Bench 评测。

[阅读原文](https://arxiv.org/abs/2610.29327)

## 内容

arXiv:2610.29327v2 Announce Type: replace-cross
Abstract: Unlike question answering, where a query specifies a perceptual target, open-ended detailed captioning must determine what evidence to acquire and how to integrate it into a coherent global description. We propose Observation-Adaptive Video Captioner (OACap), a caption-centered agent that turns unsupported or missing information into targeted observation requests, uses spatiotemporal tools to acquire evidence, and iteratively verifies and revises the caption. OACap captions consistently improve performance across general video-understanding benchmarks using a fixed text-only reader. To better diagnose the information they preserve, we introduce Factual-Semantic Captioning Bench (FSCap-Bench). Its Core-Support Factuality Score (CSFS) combines claim precision with importance-aware fact coverage and responds as expected to four controlled perturbation types on 93.0-98.3% of valid caption pairs. Its Cross-Modal Semantic Round-Trip Score (CSRS) measures semantic preservation through a video-caption-video-caption round trip by matching atomic facts from source and recovered captions. Together, they connect downstream textual-memory utility with factual and semantic preservation.
