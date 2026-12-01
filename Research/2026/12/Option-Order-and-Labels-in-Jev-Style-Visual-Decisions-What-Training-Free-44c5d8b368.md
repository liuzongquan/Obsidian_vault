---
title: "Option Order and Labels in Jev-Style Visual Decisions: What Training-Free Debiasing Transfers from Text to Vision"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 73
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37999"
tags: ["选项顺序偏差", "标签偏差", "VLM去偏"]
---

# Option Order and Labels in Jev-Style Visual Decisions: What Training-Free Debiasing Transfers from Text to Vision

检验文本免训练去偏能否迁移到视觉决策，发现位置偏差显著，循环轮换可降低翻转但准确率增益依模型家族而异。

[阅读原文](https://arxiv.org/abs/2611.37999)

## 内容

arXiv:2611.37999v1 Announce Type: new
Abstract: Jev-style decision models (typed system-1 interfaces) read a choice from one prefill and require no generation, parsing or training. On text, two training-free corrections are standard: average over cyclic rotations of the option list (L0) and divide out a label prior. We ask whether they transfer to vision-language models. We evaluate seven VLMs from four families; we measure listing-order sensitivity, label bias, sorting, and pointwise scoring. Position bias is large: reversing the list changes 3.5--36% of answers on the non-MMMU datasets and 30--45% on MMMU. Overall, L0 reduces the reversal flip in every full cell; accuracy gains are family-dependent. Pointwise scoring usually loses accuracy, which is different from the results on text, while the reduced cells agree on flips. Debiasing transfers when the bias is identifiable, not by default. Our code and data are publicly available at https://github.com/Youzhi333/Option\_Order\_Label\_Visual\_Jev.
