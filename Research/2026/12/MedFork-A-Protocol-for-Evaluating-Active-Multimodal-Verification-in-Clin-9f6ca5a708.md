---
title: "MedFork: A Protocol for Evaluating Active Multimodal Verification in Clinical Consultations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40701"
tags: ["MedFork", "临床咨询", "多模态验证"]
---

# MedFork: A Protocol for Evaluating Active Multimodal Verification in Clinical Consultations

提出MedFork临床咨询多模态验证评估协议，定义识别、求证与诊断评分规则。

[阅读原文](https://arxiv.org/abs/2611.40701)

## 内容

arXiv:2611.40701v1 Announce Type: new
Abstract: In a multimodal clinical consultation, a model may need to identify and verify an unreliable history item or report field before reaching a diagnosis. Evaluation with only a final diagnosis can miss whether the model requested the evidence that resolved the flaw. MedFork specifies an evaluation protocol that branches consultations from the same dialogue and simulator state. A controlled flaw is introduced into a known field, and verified evidence is delivered on a fixed schedule, released after a qualifying question, or kept unavailable. The protocol records recognition, verification requests, actual evidence release, and diagnostic responses. Paired replay compares a targeted verification query with an unmodified continuation from the same pre-error state. A hand-worked case illustrates how to apply the rules and interpret their outputs. The contribution is the protocol and its scoring definitions. Empirical validation of the simulator and model behavior remains open.
