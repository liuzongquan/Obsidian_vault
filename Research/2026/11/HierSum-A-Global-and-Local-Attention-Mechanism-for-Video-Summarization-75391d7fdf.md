---
title: "HierSum: A Global and Local Attention Mechanism for Video Summarization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2504.18689"
tags: ["HierSum", "视频摘要", "最常回放"]
---

# HierSum: A Global and Local Attention Mechanism for Video Summarization

提出HierSum分层视频摘要方法，结合字幕局部线索与视频级指令，并用最常回放统计作监督。

[阅读原文](https://arxiv.org/abs/2504.18689)

## 内容

arXiv:2504.18689v2 Announce Type: replace-cross
Abstract: Video summarization creates an abridged version (i.e., a summary) that provides a quick overview of the video while retaining pertinent information. In this work, we focus on summarizing instructional videos and propose a method for breaking down a video into meaningful segments, each corresponding to essential steps in the video. We propose \*\*HierSum\*\*, a hierarchical approach that integrates fine-grained local cues from subtitles with global contextual information provided by video-level instructions. Our approach utilizes the "most replayed" statistic as a supervisory signal to identify critical segments, thereby improving the effectiveness of the summary. We evaluate on benchmark datasets such as TVSum, BLiSS, Mr.HiSum, and the WikiHow test set, and show that HierSum consistently outperforms existing methods in key metrics such as F1-score and rank correlation. We also curate a new multi-modal dataset using WikiHow and EHow videos, and associated articles containing step-by-step instructions. Through extensive ablation studies, we demonstrate that training on this dataset significantly enhances summarization on the target datasets. The code and dataset will be available at https://github.com/ApoorvaBeedu/HierSum.
