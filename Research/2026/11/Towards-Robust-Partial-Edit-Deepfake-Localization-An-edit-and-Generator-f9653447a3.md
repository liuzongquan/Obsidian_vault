---
title: "Towards Robust Partial-Edit Deepfake Localization: An edit and Generator Conditioned Analysis"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26903"
tags: ["深度伪造定位", "语音编辑", "WavLM"]
---

# Towards Robust Partial-Edit Deepfake Localization: An edit and Generator Conditioned Analysis

论文按编辑类型与生成器分类分析部分编辑深度伪造语音定位，发现删除操作最难，SSR-Speech场景性能明显更弱。

[阅读原文](https://arxiv.org/abs/2611.26903)

## 内容

arXiv:2611.26903v1 Announce Type: new
Abstract: Partial-edit deepfake localization aims to identify manipulated regions within otherwise authentic speech. Recent systems report strong overall results, but aggregate scores do not reveal whether this performance holds across different editing conditions. In this work, we present an edit- and generator-conditioned analysis of Segment-Aware Localization (SAL) using WavLM-Large and XLS-R representations on the VoiceCraft and SSR-Speech subsets of PartialEdit. We categorize edits along three transcript-derived axes, namely content, meaning change, and editing operation, and evaluate each generator separately. While both representations achieve strong overall performance, localization is noticeably weaker on SSR-Speech. From our experiments, we found that the deletion is the hardest operation, and deletions produced by SSR-Speech are the most challenging condition for both representations. In contrast, edit content, meaning change, and sentence novelty have smaller effects. These findings show that a single aggregate score can mask important weaknesses, and that partial-edit localization should be evaluated separately across generators and edit types.
