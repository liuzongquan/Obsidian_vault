---
title: "Edit in Sync: Unified End-to-End Audio-Visual Editing for Human-Centric Videos"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.27947"
tags: ["AVE", "音视频编辑", "人物替换"]
---

# Edit in Sync: Unified End-to-End Audio-Visual Editing for Human-Centric Videos

提出首个端到端音视频联合编辑框架AVE，无需掩码完成参考引导的人物替换插入删除，并发布10万对数据集。

[阅读原文](https://arxiv.org/abs/2610.27947)

## 内容

arXiv:2610.27947v2 Announce Type: replace
Abstract: Human-centric audio-visual editing requires precise alignment of lip movements, gestures, and expressions with speech. Existing methods process inputs through independent video and audio pipelines, preventing cross-modal interaction between visual editing and audio dubbing. Many of these pipelines further rely on mask-based inpainting. As a result, they suffer from poor lip-audio synchronization, cumulative pipeline errors, and an inherent mask-size dilemma. We present AVE, the first unified end-to-end framework that jointly performs reference-guided person swapping, insertion, and deletion across both audio and video modalities without requiring spatial masks. To overcome data scarcity, we design a synthesis pipeline and introduce AVE-Dataset, the first audio-visual editing dataset to provide 100K pairs with appearance and voice references. By combining Synthetic-to-Real reconstruction with preliminary audio warm-up, our framework transcends synthetic pipeline limits and mitigates audio-video token imbalance. AVE outperforms modality-separate audio-visual editing pipelines in editing realism, temporal consistency, and audio-visual alignment.
