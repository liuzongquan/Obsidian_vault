---
title: "CEVA: Complementary Evidence Verification via Frame-Level Reorganization for Short-Video Fake News Detection"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22141"
tags: ["虚假新闻检测", "短视频", "证据重组"]
---

# CEVA: Complementary Evidence Verification via Frame-Level Reorganization for Short-Video Fake News Detection

提出CEVA先按证据角色重组帧再做多模态融合，在FakeSV与FakeTT上取得最佳整体结果。

[阅读原文](https://arxiv.org/abs/2611.22141)

## 内容

arXiv:2611.22141v1 Announce Type: new
Abstract: Short-video platforms are now a common way for the public to follow unfolding events. Their rapid, visually persuasive format also makes fake news easier to spread. Unlike text-image posts, short-video news interleaves multiple modalities and changing scenes, making it difficult to identify which frames verify a claim. Existing detectors either pool sampled frames homogeneously or select them by text-frame similarity. Both overlook that aligned frames may repeat a misleading claim, whereas less dominant context may challenge it. We present CEVA (Complementary Evidence Verification Approach), to our knowledge the first short-video fake news detection framework to explicitly organize frames by their evidential roles before multimodal fusion. Its Dual-Branch Complementary Reorganization (DBCR) module separates explicit-alignment frames from candidate complementary-context frames, and cross-modal fusion with bidirectional contrastive regularization operates on the reorganized evidence. On FakeSV and FakeTT, CEVA achieves the best overall results among the compared methods. Under fixed frame budgets and backbones, DBCR outperforms uniform, random, and similarity-based selection and improves two structurally different detectors. Together, these results establish pre-fusion evidence organization as an effective and transferable component of short-video fake news detection.
