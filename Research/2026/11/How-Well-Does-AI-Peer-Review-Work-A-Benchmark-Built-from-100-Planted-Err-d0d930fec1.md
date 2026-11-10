---
title: "How Well Does AI Peer Review Work? A Benchmark Built from 100 Planted Errors"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12820"
tags: ["AI同行评审", "植入错误", "基准"]
---

# How Well Does AI Peer Review Work? A Benchmark Built from 100 Planted Errors

论文在10篇论文中植入100个已知错误评估AI评审系统，最佳单系统发现71个，全部系统合并发现93个，遗漏类错误无法被发现。

[阅读原文](https://arxiv.org/abs/2611.12820)

## 内容

arXiv:2611.12820v1 Announce Type: new
Abstract: One hundred known errors were planted into 10 open-access psychology papers, and the modified papers were then run through frontier models and two commercial AI review tools. The best single system caught 71 of the 100 errors, while the worst caught 30. Pooling every system's output caught 93. Models are only partly correlated in the errors they find, which makes ensembling a big lever for finding issues in papers. Seven errors could not be caught by any system, and all seven were omissions: information deleted from a paper rather than mistakes inserted into it. Refine.ink contributes more unique catches than any other single system, though it is expensive on a per-error basis. False positives were not measured, and how this error distribution compares to the distribution of errors in real papers remains unknown. The papers, errors, model outputs, and full experiment log are public, so that others can build on this toward a comprehensive evaluation benchmark across disciplines.
