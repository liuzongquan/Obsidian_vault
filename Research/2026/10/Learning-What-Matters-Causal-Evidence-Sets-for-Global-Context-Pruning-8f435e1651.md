---
title: "Learning What Matters: Causal Evidence Sets for Global Context Pruning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 86
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.21692"
tags: ["上下文剪枝", "因果证据", "注意力蒸馏"]
---

# Learning What Matters: Causal Evidence Sets for Global Context Pruning

研究长上下文剪枝中注意力与因果依赖的不一致，改用因果证据集训练选择器，多跳任务各轮达99%以上。

[阅读原文](https://arxiv.org/abs/2607.21692)

## 内容

arXiv:2607.21692v5 Announce Type: replace-cross
Abstract: Pruning a long context means committing to the blocks a model will keep, and a common selector is distilled from a dense teacher's attention. That assumes attention shows which context the answer depends on. We test the assumption on retrieval tasks where the evidence is known exactly, by masking context and measuring whether the answer changes. Attention and causal dependence disagree. Teachers attend to outdated facts the answer does not use, and a selector distilled from that attention routes a multi-hop task at 36% to 98% across runs. The same selector trained on causal evidence sets reaches 99% or better on every run, and known evidence labels beat attention-imitation and accumulated-attention eviction through 32B when the context must be pruned before the question arrives. A reconstruction compressor, KVzip, is stronger on natural-text QA with native per-head KV eviction. Under our paragraph-level adaptation, its scores do no better than labels recovered by intervention.
