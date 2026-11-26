---
title: "Frozen Factor or Spectral Band? In LoRA, the Factor Matters More at Low Rank"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.06621"
tags: ["LoRA", "冻结因子", "低秩"]
---

# Frozen Factor or Spectral Band? In LoRA, the Factor Matters More at Low Rank

2x2设计交叉因子与频段，发现在低秩小步数下LoRA冻结输入因子优于冻结输出因子。

[阅读原文](https://arxiv.org/abs/2610.06621)

## 内容

arXiv:2610.06621v2 Announce Type: replace-cross
Abstract: On two main task-model pairs, at ranks 1 to 8 with few optimiser steps, the factor a LoRA variant freezes matters more than its band of singular directions. MiCA and PiCa are compared by band, minor against dominant, yet MiCA freezes the output factor B and PiCa, in our notation, the input factor A. We cross factor and band in a 2 x 2 design on models from 1B to 8B parameters. Freezing A beats freezing B on both bands, by +12 to +20 points at rank 2 on a format task, our primary evidence, and still by about +7 points at rank 8 on OpenBookQA. A Holm correction over 258 primary tests, added post hoc, keeps this advantage in 15 of 16 tests and the lead of factor over band at ranks 1, 2 and 4, rank 1 of the format task being itself post hoc. At rank 8 that lead passes its own test but not the correction. The advantage repeats at rank 2 with two 7B models, by +11 to +13 points. Outside the correction, it repeats on GSM8K with a 1B model and, in a post hoc experiment, with an 8B model at ranks 8 and 16. It holds when B frozen gets as many parameters or more, with a random frozen A, and with sixteen times the format-task budget. It narrows above rank 8 on most pairs, at rank 8 with the 8B model on the two main tasks, on ARC and in a task mixture, and it closes at the last step of longer training on OpenBookQA. At MiCA's and PiCa's own settings, it is smaller or not detected.
