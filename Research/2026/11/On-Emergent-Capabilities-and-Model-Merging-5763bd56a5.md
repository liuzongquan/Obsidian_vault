---
title: "On Emergent Capabilities and Model Merging"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.24504"
tags: ["模型合并", "涌现能力", "错位模型"]
---

# On Emergent Capabilities and Model Merging

论文研究模型合并对涌现能力的影响：合并保留双亲共有能力，但无法产生超加性新能力。

[阅读原文](https://arxiv.org/abs/2609.24504)

## 内容

arXiv:2609.24504v3 Announce Type: replace-cross
Abstract: Model merging combines separately fine-tuned checkpoints by arithmetic on their weights, and is now a routine way to assemble capabilities cheaply. We ask what it does to emergent capabilities: behaviors that arise from fine-tuning but were never an explicit training target. Studying two independent testbeds (activation oracles and emergent-misaligned models) across three model families, we find that the answer is threefold. First, merging preserves an emergent capability that both parents carry: merging two misaligned checkpoints retains most of their broad misalignment across the whole mixing range. Second, merging cannot create an emergent capability that is superadditive in its parents: no weighted merge of two single-task oracles reaches the jointly-trained oracle's auditing ability. Third, when only one parent carries the capability, merging dilutes it faster than the trained capability that accompanies it: the gap is significant in most settings.
