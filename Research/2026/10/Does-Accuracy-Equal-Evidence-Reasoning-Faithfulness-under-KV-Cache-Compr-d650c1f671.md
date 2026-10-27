---
title: "Does Accuracy Equal Evidence? Reasoning Faithfulness under KV Cache Compression"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2608.01631"
tags: ["KV缓存压缩", "答案-证据差", "推理忠实性"]
---

# Does Accuracy Equal Evidence? Reasoning Faithfulness under KV Cache Compression

发现token淘汰式KV压缩可保持答案准确率却显著削弱推理链支撑，量化方法受影响明显更小。

[阅读原文](https://arxiv.org/abs/2608.01631)

## 内容

arXiv:2608.01631v2 Announce Type: replace
Abstract: KV cache compression is commonly evaluated by final-answer accuracy, implicitly assuming that preserving the answer also preserves the reasoning that supports it. We test this assumption for large reasoning models and show that it can fail: under compression, correct answers and the validity of their visible supporting rationales can be preserved at different rates. We study this failure with a controlled fixed-trace replay protocol, which holds reasoning content fixed and isolates whether compression preserves usable information from an already available trace. We evaluate ten token-eviction KV compression methods and one quantization method on three models across mathematical reasoning, scientific QA, clinical calculation, and long-context retrieval. We measure final accuracy, answer-chain consistency, and perturbation faithfulness. Across tasks, token-eviction methods can preserve competitive final-answer accuracy while substantially degrading chain support or perturbation faithfulness. We call this the answer-evidence gap. A coverage-preserving quantization control is substantially less affected, suggesting that the failure is tied less to KV memory reduction itself than to losing access to parts of the reasoning trace. Code is available at https://github.com/famous-blue-raincoat/Safe\_KV\_Compress.
