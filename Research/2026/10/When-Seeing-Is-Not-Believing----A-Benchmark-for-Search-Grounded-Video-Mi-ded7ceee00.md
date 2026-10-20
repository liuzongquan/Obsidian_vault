---
title: "When Seeing Is Not Believing -- A Benchmark for Search-Grounded Video Misinformation Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 82
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.04098"
tags: ["EVID-Bench", "视频虚假信息", "检索验证"]
---

# When Seeing Is Not Believing -- A Benchmark for Search-Grounded Video Misinformation Detection

发布EVID-Bench，含222个视频、9种篡改类型的检索增强视频虚假信息检测基准，九个前沿多模态模型最佳仅61.43%点级准确率。

[阅读原文](https://arxiv.org/abs/2606.04098)

## 内容

arXiv:2606.04098v2 Announce Type: replace
Abstract: Video misinformation increasingly operates at the semantic and evidential level: authentic footage may be selectively edited, temporally reordered, spliced across sources, or augmented with AI-generated content to construct false narratives. Such evidence-dependent manipulations cannot be reliably verified from the input video alone, because the missing, reordered, replaced, or recontextualized evidence lies outside the video itself. We introduce \textbf{EVID-Bench}, a benchmark for search-grounded video misinformation detection, where a system must search the open web for related videos and identify what information is false through cross-video comparison. EVID-Bench comprises 222 videos spanning 9 manipulation types across 3 categories: AI generation, single-source editing, and multi-source editing. All samples are verified to be undetectable by frontier models through visual inspection alone. We evaluate nine frontier multimodal models using a retrieval-augmented verification baseline. The best system achieves only 61.43\% point-level accuracy and 43.24\% video-level accuracy, while AI-generated manipulations remain especially challenging. Error analysis reveals recurring challenges: models fixate on irrelevant anchors, misattribute synthetic content to editorial splicing, and terminate search prematurely before fully explaining the manipulation.
