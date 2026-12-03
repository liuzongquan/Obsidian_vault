---
title: "Layer duplication and redundancy in Bielik models on Polish benchmarks: 4.5B, 7B and 11B"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 69
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02900"
tags: ["Bielik", "层复制", "波兰语"]
---

# Layer duplication and redundancy in Bielik models on Polish benchmarks: 4.5B, 7B and 11B

研究Bielik波兰语模型层复制与剪枝，4.5B复制52-54层提升5.63分，11B出现冗余层。

[阅读原文](https://arxiv.org/abs/2612.02900)

## 内容

arXiv:2612.02900v1 Announce Type: new
Abstract: We study how two weight-free depth edits, repeating a block of layers and removing a block of layers, affect three Polish language models of the Bielik family: Bielik-4.5B, Bielik-Minitron-7B and Bielik-11B. Every block of one to four consecutive layers is duplicated in turn, the best blocks are selected on one sample and measured on a disjoint one, and the angular-distance pruning criterion of Gromov et al. is applied on top. Sensitivity to depth editing falls as the model grows. Repeating layers 52-54 of Bielik-4.5B raises accuracy on nine zero-shot Polish benchmarks by +5.63 (+2.45 without CBD, a cyberbullying-detection task that responds unusually strongly), and all three selection samples choose this block. In Bielik-Minitron-7B the best blocks, between layers 22 and 32, add +1.2 to +1.4p.p., about two standard errors. In Bielik-11B the gain stays below 1p.p., within noise, and the selection samples disagree on where to duplicate. Pruning shows the mirror image: no layer of the 4.5B or 7B model can be removed without loss, whereas layers 20-23 of Bielik-11B can be removed for -0.07 overall (-1.86 without CBD). Smaller models benefit from added depth, while the largest one starts to show redundant layers.
