---
title: "AMemOps: Evaluating Memory Updates in Long Audio Streams"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18652"
tags: ["AMemOps", "长音频记忆", "属性更新"]
---

# AMemOps: Evaluating Memory Updates in Long Audio Streams

提出AMemOps基准评估长音频流中的最新属性检索与保留，发现训练其他录音可使delta规则记忆更新优势提升13.4个百分点。

[阅读原文](https://arxiv.org/abs/2610.18652)

## 内容

arXiv:2610.18652v1 Announce Type: cross
Abstract: Audio memory must recognise recurring sources across acoustic changes while keeping their attributes up to date. Overall accuracy does not reveal how these demands interact. We introduce Audio Memory Operations (AMemOps), a benchmark for latest-attribute retrieval, preservation of unchanged attributes and absent-source rejection in long audio streams. Paired controls vary recordings, training identities and earlier events to examine their effects on updating. Training on other recordings of the test instruments increases a reference delta-rule memory's update advantage over matched attention by 13.4 percentage points. At retrieval delays of 120\,s, matched histories separate benefits of consistent repetition from costs of conflicting earlier values, while additive-memory controls identify benefits of erasure.
