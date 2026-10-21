---
title: "Hierarchical Token Merging with Recursive Autoencoders for Unsupervised Grammar Induction"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26695"
tags: ["层次token合并", "文法归纳", "递归自编码"]
---

# Hierarchical Token Merging with Recursive Autoencoders for Unsupervised Grammar Induction

提出层次token合并自编码器，通过压缩目标学习句法层级，在合成歧义文法上达到93%解析有效性与完全重构。

[阅读原文](https://arxiv.org/abs/2610.26695)

## 内容

arXiv:2610.26695v1 Announce Type: new
Abstract: Hierarchical abstraction is a fundamental principle across many data modalities, enabling complex sequences to be represented compositionally at multiple levels. Learning such hierarchies directly from data, without explicit structural supervision, remains a central challenge in representation learning. We investigate whether meaningful hierarchical structure can emerge from compression alone. While autoencoders learn compressed representations through reconstruction, this objective does not necessarily favour meaningful compositional structure. We study this challenge through unsupervised grammar induction, where the underlying hierarchy can be evaluated explicitly. We introduce a hierarchical token-merging autoencoder that recursively combines adjacent tokens into increasingly abstract representations, compressing entire sequences through a variational information bottleneck. The model jointly learns representations and hierarchical structure by marginalising over possible binary trees using dynamic programming. To address training instability, we combine independently trained models through unsupervised consensus and distillation. Experiments on a synthetic, ambiguous grammar demonstrate the emergence of meaningful hierarchical structure without structural supervision. The resulting model achieves 93% grammatical parse-validity and 93% exact reconstruction on held-out sequences, compared with 42% parse-validity for the strongest trivial baseline. These findings establish a proof of concept for hierarchical token merging as a mechanism for unsupervised structure discovery and abstraction learning.
