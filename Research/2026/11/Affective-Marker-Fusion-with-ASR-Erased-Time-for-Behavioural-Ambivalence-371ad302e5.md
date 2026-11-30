---
title: "Affective Marker Fusion with ASR-Erased Time for Behavioural Ambivalence and Hesitancy Recognition"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 66
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2607.11120"
tags: ["矛盾心理识别", "ASR时间", "情感融合"]
---

# Affective Marker Fusion with ASR-Erased Time for Behavioural Ambivalence and Hesitancy Recognition

提出情感标记融合AMF与ASR擦除时间表示识别犹豫矛盾，BAH测试集宏F1达0.731。

[阅读原文](https://arxiv.org/abs/2607.11120)

## 内容

arXiv:2607.11120v2 Announce Type: replace-cross
Abstract: Ambivalence and hesitancy (A/H) means being drawn toward and away from a behaviour at the same time. It is a key trigger signal for digital behaviour-change systems. Unlike the canonical emotions studied in affective computing, A/H has no consistent facial signature. It surfaces instead through sparse cues in language, speech, and timing. Prior systems model A/H as cross-modal conflict, pairing several pretrained encoders with explicit disagreement operators. However, none of them isolates whether the conflict operator contributes anything. We run that isolation on the BAH corpus and find it does not help: with encoders and training fixed, changing the operator moves performance less than changing the random seed does, while representation choice matters more and the selection of ensemble weights and decision threshold matters most. Guided by these findings we propose Affective Marker Fusion (AMF), a reliability-gated fusion of affect-specialised representations with interpretable lexical hesitation markers. We also introduce ASR-erased time, a compact representation recovered from ASR chunk timestamps that captures hesitation events the recogniser deletes from the transcript. AMF with AP-weighted ensembling at a fixed threshold reaches 0.731 macro-F1 on the BAH test split, against 0.694 for the existing system.
