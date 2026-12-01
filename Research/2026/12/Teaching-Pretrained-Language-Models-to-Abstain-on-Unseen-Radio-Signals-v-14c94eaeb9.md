---
title: "Teaching Pretrained Language Models to Abstain on Unseen Radio Signals via Complementary Candidate Lists"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40870"
tags: ["OSCAL", "开放集识别", "射频信号"]
---

# Teaching Pretrained Language Models to Abstain on Unseen Radio Signals via Complementary Candidate Lists

提出OSCAL，用互补候选列表指令微调冻结语言模型做开放集射频信号识别，在未列候选时输出UNKNOWN。

[阅读原文](https://arxiv.org/abs/2611.40870)

## 内容

arXiv:2611.40870v1 Announce Type: cross
Abstract: Open-set radio signal recognition requires classifying known modulation schemes while abstaining on unseen types. One of the main challenges lies in a fundamental supervision gap: when training, model selection, and calibration access only known classes, no example directly supervises rejection of unseen categories, leaving closed-set classifiers prone to overconfident errors and split-dependent collapses. To address this, we propose OSCAL (Open-Set Candidate-conditioned Abstention Learning), an abstention learning framework that adapts a frozen pretrained language model (LM) to continuous waveforms via complementary candidate-conditioned instruction tuning (OpenSFT). Building on dual-view signal tokens initialized by masked reconstruction, OpenSFT pairs each known waveform with disjoint candidate subsets to supervise class selection when listed and UNKNOWN when omitted within the native vocabulary space. We further introduce native-likelihood margin scoring with known-only predicted-class standardization to align margin scales across modulation families. Extensive experiments across four open-set protocols and 18 baselines demonstrate strong cross-protocol robustness without split-specific collapses. Further analysis highlights that language pretraining converts partial-list abstention from a shortcut into unseen-class transfer, and characterizes how signal reconstruction, score standardization, and modulation proximity govern rejection.
