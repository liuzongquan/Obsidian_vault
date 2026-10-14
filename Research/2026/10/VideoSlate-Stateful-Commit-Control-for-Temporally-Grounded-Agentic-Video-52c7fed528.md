---
title: "VideoSlate: Stateful Commit Control for Temporally Grounded Agentic Video Reasoning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16357"
tags: ["VideoSlate", "视频推理", "提交控制"]
---

# VideoSlate: Stateful Commit Control for Temporally Grounded Agentic Video Reasoning

提出VideoSlate有状态提交控制框架，通过证据黑板选择修订，提升视频时序定位。

[阅读原文](https://arxiv.org/abs/2610.16357)

## 内容

arXiv:2610.16357v1 Announce Type: new
Abstract: Agentic video reasoning systems gather and assess video evidence across stages, selecting relevant spans as visual evidence for answering questions. New candidates and observations prompt reassessment of the current span, but revisions can correct localization errors or discard useful evidence already present in the adopted span. Systems therefore need to connect evidence organization across stages with temporal state control, allowing accumulated information to jointly inform revision assessment while explicit adoption decisions govern how assessment outcomes affect downstream visual evidence. We introduce VideoSlate, a stateful commit-control framework built around shared evidence. A typed evidence blackboard links candidate spans, provenance, construction, and verifier observations, enabling an incumbent-relative certifier to assess revision support from the candidate, current span, and related proposals. Based on certification, the controller authorizes a revision or retains the current span, separating evidence accumulation from state updates and recording each decision and its evidence on the blackboard. Extensive evaluations across video grounding and grounded question-answering benchmarks show that VideoSlate can improve temporal localization through selective revision.
