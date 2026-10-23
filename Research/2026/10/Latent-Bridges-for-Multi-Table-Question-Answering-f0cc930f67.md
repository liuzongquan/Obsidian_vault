---
title: "Latent Bridges for Multi-Table Question Answering"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.28916"
tags: ["GRAB", "表格问答", "图编码器"]
---

# Latent Bridges for Multi-Table Question Answering

论文提出 GRAB，将关系数据编码为图并经 91M 参数潜变量桥接给冻结 LLM，提升多表问答。

[阅读原文](https://arxiv.org/abs/2606.28916)

## 内容

arXiv:2606.28916v3 Announce Type: replace-cross
Abstract: We introduce GRAB, a constructor-encoder-bridge pipeline for table question answering. Our method lifts relational data into an heterogeneous graph, encodes it via message passing, and transfers the signals to an LLM through a small set of query-conditioned latent tokens. This provides the LLM with a compact, task-relevant structural representation together with the flattened text. Crucially, the LLM remains strictly frozen to preserve its general reasoning capabilities; we train only the lightweight graph encoder and latent bridge (91M parameters), allowing the entire pipeline to be trained efficiently. Our pipeline significantly improves performance on relational Question Answering, with the largest gains in demanding multi-table settings, offering an efficient, principled way to connect relational deep learning with LLMs.
