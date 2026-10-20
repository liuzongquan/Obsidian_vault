---
title: "Zero-Shot Tabular Learning via Hypergraph Reasoning with LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23923"
tags: ["TABHGR+", "零样本表格", "超图推理"]
---

# Zero-Shot Tabular Learning via Hypergraph Reasoning with LLMs

提出TABHGR+用LLM生成规则打弱标签并构建超图传播，以常数次LLM调用实现零样本表格分类。

[阅读原文](https://arxiv.org/abs/2610.23923)

## 内容

arXiv:2610.23923v1 Announce Type: cross
Abstract: Tabular data are prevalent across diverse domains such as healthcare and finance. Zero-shot tabular learning aims to make predictions without labeled data. However, existing LLM-based approaches rely on row-wise prompting, resulting in high inference cost and limited use of inter-row dependencies. In this work, we propose TABHGR+, an efficient relation-aware zero-shot framework for tabular data that leverages LLM-generated rules to label and group rows. Specifically, based on column and task descriptions, we use LLMs to generate rules that assign weak labels to all rows. To refine these noisy weak labels, we construct a hypergraph by grouping semantically related rows using LLM-generated rules and perform hypergraph-based label propagation. Lastly, we further enhance the LLM-generated hypergraph for propagation, which is potentially sub-optimal, by assigning label-adaptive weights to hyperedges. By requiring only a constant number of LLM calls independent of dataset size, TABHGR+ substantially reduces inference cost while achieving higher classification accuracy than zero-shot and strong few-shot baselines.
