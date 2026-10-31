---
title: "AdalReID: Auto-selected Knowledge Adapters for Lifelong Person Re-identification"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2405.19005"
tags: ["AdalReID", "终身ReID", "知识适配器"]
---

# AdalReID: Auto-selected Knowledge Adapters for Lifelong Person Re-identification

提出AdalReID用知识适配器与自动选择机制实现终身行人重识别，已见/未见域mAP分别提升约5%和3%。

[阅读原文](https://arxiv.org/abs/2405.19005)

## 内容

arXiv:2405.19005v3 Announce Type: replace
Abstract: Lifelong Person Re-Identification (LReID) extends traditional ReID by requiring systems to continually learn from non-overlapping datasets across different times and locations, adapting to new identities while preserving knowledge of previous ones. Existing approaches, either rehearsal-free or rehearsal-based, still suffer from the problem of catastrophic forgetting since they try to cram diverse knowledge into one fixed model. To overcome this limitation, we introduce a novel framework AdalReID, that adopts knowledge adapters and a parameter-free auto-selection mechanism for lifelong learning. Concretely, we incrementally build distinct adapters to learn domain-specific knowledge at each step, which can effectively learn and preserve knowledge across different datasets. Meanwhile, the proposed auto-selection strategy adaptively calculates the knowledge similarity between the input set and the adapters. On the one hand, the appropriate adapters are selected for the inputs to process ReID, and on the other hand, the knowledge interaction and fusion between adapters are enhanced to improve the generalization ability of the model. Extensive experiments are conducted to demonstrate the superiority of our AdalReID, which significantly beats SOTAs by about 5\% and 3\% mAP on seen and unseen domains.
