---
title: "IDTCount: Counting Every Instance in Open Vocabulary Video Counting"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 71
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35164"
tags: ["IDTCount", "视频计数", "身份跟踪"]
---

# IDTCount: Counting Every Instance in Open Vocabulary Video Counting

提出IDTCount身份驱动时序计数框架，恢复并校验对象身份，BURST-Count计数误差降62.5%。

[阅读原文](https://arxiv.org/abs/2611.35164)

## 内容

arXiv:2611.35164v1 Announce Type: new
Abstract: Open-vocabulary video counting counts distinct objects that match a text query across a video. The core challenge is maintaining consistent object identities across scene changes to prevent double counting or merged identities. To address this, we introduce IDTCount, an identity-driven temporal counting framework that maintains and validates persistent object identities across a video. It recovers lost identities during tracking and uses evidence from completed trajectories to resolve duplicate identities and suppress spurious ones. Across five counting benchmarks spanning long-tailed scenes, dense crowds, and long videos, IDTCount outperforms CountVid and SAM3Count, reducing CountVid's counting error (MAE) by 62.5% on BURST-Count and 78.2% on TAO-Count, and SAM3Count's by 9.6% and 27.6%. Furthermore, on three video instance segmentation benchmarks, IDTCount improves identity tracking over CountVid by up to 8.8% in AssA, 55.8% in HOTA, and 78.1% in IDF1. Code is available at https://github.com/Joan947/IDTCount
