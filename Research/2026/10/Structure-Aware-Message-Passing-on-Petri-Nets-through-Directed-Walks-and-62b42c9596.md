---
title: "Structure-Aware Message Passing on Petri Nets through Directed Walks and Incidence Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.29725"
tags: ["Petri网", "图神经网络", "流程挖掘"]
---

# Structure-Aware Message Passing on Petri Nets through Directed Walks and Incidence Diffusion

用有向游走位置编码与关联矩阵扩散增强Petri网消息传递，提升过程模型检索与生成因子预测。

[阅读原文](https://arxiv.org/abs/2610.29725)

## 内容

arXiv:2610.29725v1 Announce Type: cross
Abstract: A common application of the process mining discipline is to connect observed event data with Petri nets, which are bipartite, directed graphical process models with rich formal underpinnings. Recent work learns vector representations of Petri nets to retrieve process models and relate them to event logs, but leaves implicit two key aspects hidden within the net's structure: directed cycles (process loops) and invariants recorded by the net's incidence matrix. We expose both of these to message-passing graph neural networks, through a positional encoding built from return probabilities of directed place-transition walks (PNRWPE), and through same-type messages gated by diffusion kernels of the incidence matrix (DA-PNGNN). Our constructions raise macro balanced accuracy in predicting the generation factors of the 96 Process Discovery Contest 2023 models from 0.751 to 0.796 with PNRWPE, which nearly doubles accuracy on process loops, and to 0.830 with DA-PNGNN, which, without retuning, also improves net-to-tree retrieval top-1 accuracy on the self-supervised ProcRosetta benchmark by 4.1 to 5.9 points.
