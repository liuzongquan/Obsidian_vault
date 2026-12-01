---
title: "AGrEe: a NeSy Automatic Gradient Engine"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.41478"
tags: ["AGrEe", "自动微分", "JIT编译"]
---

# AGrEe: a NeSy Automatic Gradient Engine

提出AGrEe自动梯度引擎，支持稀疏与稠密张量并优化EinSum查询，宣称性能超JIT编译的PyTorch。

[阅读原文](https://arxiv.org/abs/2611.41478)

## 内容

arXiv:2611.41478v1 Announce Type: new
Abstract: The Automatic GRadient Engine (AGrEe) offers an adaptive pipeline
seamlessly supporting both sparse and dense tensor inputs, while also
providing tensors or loss functions as output layer nodes. By enhancing
JIT-compile time and computation graph compression by reducing the
computation node size as well as providing novel solutions to
efficiently compute Einstein Sum queries, we offer a solution
outperforming PyTorch even when JIT compiled over C++. We also offer
ForESum, a learning-driven query plan algorithm using learning-based
agents to estimate the best kernel composition to be picked to schedule.
