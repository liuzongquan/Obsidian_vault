---
title: "Latent Bridges for Multi-Table Question Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.28916"
tags: ["GRAB", "表格问答", "隐桥接"]
---

# Latent Bridges for Multi-Table Question Answering

提出GRAB：图编码器加查询条件隐token向冻结LLM传递关系结构，多表问答提升显著。

[阅读原文](https://arxiv.org/abs/2606.28916)

## 内容

arXiv:2606.28916v2 Announce Type: replace-cross
Abstract: We introduce GRAB, a constructor-encoder-bridge pipeline for table question answering. Our method lifts relational data into an heterogeneous graph, encodes it via message passing, and transfers the signals to an LLM through a small set of query-conditioned latent tokens. This provides the LLM with a compact, task-relevant structural representation together with the flattened text. Crucially, the LLM remains strictly frozen to preserve its general reasoning capabilities; we train only the lightweight graph encoder and latent bridge (91M parameters), allowing the entire pipeline to be trained efficiently. Our pipeline significantly improves performance on relational Question Answering, with the largest gains in demanding multi-table settings, offering an efficient, principled way to connect relational deep learning with LLMs.
