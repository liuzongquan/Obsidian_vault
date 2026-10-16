---
title: "DANGERLENS: Probing Dangerous Representations Hidden by Safety Alignment"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19365"
tags: ["DANGERLENS", "安全对齐", "表征探针"]
---

# DANGERLENS: Probing Dangerous Representations Hidden by Safety Alignment

提出 DANGERLENS 探针，发现同样安全行为的检查点在危险概念内部可及性上存在差异。

[阅读原文](https://arxiv.org/abs/2610.19365)

## 内容

arXiv:2610.19365v1 Announce Type: new
Abstract: Safety alignment teaches language models to refuse harmful requests, yet the internal accessibility of hazardous concepts can retain traces of earlier training. Can checkpoints with equally safe behavior differ in what remains accessible behind their refusals? In this work, we investigate this question through paired training histories and a direct audit of intermediate representations. We introduce DANGERLENS, a probe that maps hidden states into vocabulary space and uses blinded semantic judgments to distinguish harmful goals and operational means from hazard recognition and safety control. Experiments on three Qwen1.5 scales show that checkpoints with prior harmful exposure generally retain greater hazardous concept accessibility after the same safety alignment, with the strongest separation in intermediate and later layers. The same harmful update also produces different behavioral trajectories from closely matched starting points. Human relevance validation and readout ablations reinforce the measured accessibility contrast. Our findings show that training history remains visible inside behaviorally matched models and motivate internal accessibility audits alongside output safety evaluations.
