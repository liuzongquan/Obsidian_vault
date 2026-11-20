---
title: "Best-of-Depth: Learning Exploratory Dynamics in Looped Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04663"
tags: ["Best-of-Depth", "循环Transformer", "N皇后"]
---

# Best-of-Depth: Learning Exploratory Dynamics in Looped Transformers

提出跨深度候选集训练，N皇后覆盖率由45.75%升至91.03%，并可超训练深度发现解。

[阅读原文](https://arxiv.org/abs/2611.04663)

## 内容

arXiv:2611.04663v2 Announce Type: replace-cross
Abstract: Looped Transformers extend inference-time computation through repeated latent-state updates, but final-depth training does not directly encourage useful intermediate alternatives. We introduce Best-of-Depth (BoD), which trains a recurrent trajectory as a candidate set by minimizing prediction loss across depths. Different valid targets can be matched at different depths without architectural changes or depth-specific labels. An exact-match analysis connects this objective to solution coverage. On N-Queens completion and graph coloring, BoD improves coverage over final-depth and intermediate-supervision objectives. N-Queens coverage reaches 91.03%, versus 45.75% for final-depth training. Further experiments show discovery beyond the training depth and recovery of solutions withheld from teacher pools on familiar inputs. Fine-tuning a pretrained looped language model with BoD yields higher pooled code-generation success than final-depth training when programs are generated separately at evaluated fixed depths. These results support training recurrent computation for solution discovery along its trajectory.
