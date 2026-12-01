---
title: "PARMA: PARallel Memory Arbitration Policies for SAM-Based Visual Object Tracking"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38094"
tags: ["PARMA", "SAM 2.1", "目标跟踪"]
---

# PARMA: PARallel Memory Arbitration Policies for SAM-Based Visual Object Tracking

提出并行记忆仲裁框架PARMA，用门控在多个记忆策略分支间选择预测，LaSOT成功率AUC达77.20。

[阅读原文](https://arxiv.org/abs/2611.38094)

## 内容

arXiv:2611.38094v1 Announce Type: new
Abstract: Memory-based visual object trackers must adapt to appearance changes while preventing erroneous predictions from contaminating subsequent tracking. Different memory policies make different trade-offs between these objectives, creating complementary strengths that a tracker can exploit. Inspired by mixture of experts, we propose PARMA (PARallel Memory Arbitration), a framework that treats parallel memory-policy branches as tracking experts and learns which output to trust at each frame. The experts share a frozen Segment Anything 2.1 model and image features while maintaining distinct tracking histories. A learned gate uses current and past branch signals to select among competing predictions, without modifying any branch's memory. With common box extraction and scoring, PARMA achieves SOTA results among the SAM 2.1-L trackers in our controlled evaluation. It outperforms all five re-run baselines on all three metrics across LaSOT, LaSOT-ext, UAV123 and NFS, reaching 77.20 success AUC on LaSOT and 63.30 on LaSOT-ext. On TNL2K, an external benchmark unused during development, PARMA reaches 62.73 success AUC on 699 test sequences. Pre-registered tests show gains of 1.89 AUC points over the DAM4SAM branch of the same run and 1.32 over an untrained consensus rule whose switching rate was matched on training data.
