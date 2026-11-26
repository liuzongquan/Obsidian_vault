---
title: "Where Does the Asymmetry Enter? Staging a Fairness Audit Across a Fused Multimodal Moderation Pipeline"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.34491"
tags: ["公平性审计", "多模态审核", "语言差异"]
---

# Where Does the Asymmetry Enter? Staging a Fairness Audit Across a Fused Multimodal Moderation Pipeline

对已公开的TikTok多模态审核分类器做分阶段公平性审计，发现语言差异在输入筛选与文本分支编码阶段显著，在决策阶段不可检出。

[阅读原文](https://arxiv.org/abs/2611.34491)

## 内容

arXiv:2611.34491v1 Announce Type: new
Abstract: Almost every short-video upload now passes through a classifier that fuses video, speech, and on-screen text into one decision about whether it may be seen. It moderates every language community on the platform at once, and fairness across them is judged, if at all, from one accuracy score. That score is compatible with error falling almost entirely on one language group. An audit that goes looking reads the model's decisions, the last stage of a long pipeline and the one whose test has the fewest items. We ask where in a fused pipeline a subgroup asymmetry can be detected at all: in what the classifier may read, in what its branches encode, or in what it decides. We answer this with a post-hoc audit of a published TikTok classifier, holding all three stages to one significance standard using only its logged decisions, labels, and pre-fusion features, with source language as the subgroup axis. The asymmetry is significant at the stage deciding what the model may read, and again in what the text branch encodes. At the earlier stage, a language-blind cap admits less of a Vietnamese clip than an English one, for reasons of segmentation, not verbosity. The asymmetry is undetectable at the decision, where the smallest subgroup leaves twelve items to test. An audit reading only decisions looks where its evidence is thinnest; the same test staged upstream recovers a disparity the decision-level view returns as noise.
