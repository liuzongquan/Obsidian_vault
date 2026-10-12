---
title: "Does Financial Speech Need Continual Learning Regularization? A Study of EWC and mini-KFAC on Earnings Call ASR"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13432"
tags: ["持续学习", "EWC", "语音识别"]
---

# Does Financial Speech Need Continual Learning Regularization? A Study of EWC and mini-KFAC on Earnings Call ASR

在财报电话会议ASR上比较EWC与mini-KFAC，发现任务互补使正则化适得其反，需要时mini-KFAC更优。

[阅读原文](https://arxiv.org/abs/2610.13432)

## 内容

arXiv:2610.13432v1 Announce Type: cross
Abstract: Earnings call transcription presents a realistic continual learning scenario where Automatic Speech Recognition (ASR) systems are updated with new recordings but risk catastrophic forgetting of previously learned financial speech patterns. Adapting Whisper-small from a general-domain speech corpus to the Earnings22 benchmark reveals the opposite: all evaluated methods exhibit improvement on held-out financial speech from the same domain during adaptation rather than forgetting. This task complementarity makes regularization counterproductive. Nevertheless, when regularization is warranted, a layer-wise mini-Kronecker-Factored Approximate Curvature (mini-KFAC) approximation seems to achieve lower word error rates (WERs) and more stable optimization than standard diagonal Elastic Weight Consolidation (EWC). The results suggest that task complementarity should be assessed before applying continual learning constraints, and prefer mini-KFAC EWC over diagonal EWC when needed.
