---
title: "CHAIR2: Learning Which of a Model's Answers to Trust from Designed Questions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02088"
tags: ["CHAIR2", "答案选择", "隐藏状态"]
---

# CHAIR2: Learning Which of a Model's Answers to Trust from Designed Questions

论文提出CHAIR2，用设计问题自动生成标签、按多层隐状态打分筛选模型自身采样答案，比多数投票提升2.13个点。

[阅读原文](https://arxiv.org/abs/2612.02088)

## 内容

arXiv:2612.02088v2 Announce Type: replace
Abstract: Our earlier method, CHAIR, chooses among the candidate answers a benchmark provides: it reads each candidate's score at every layer of a frozen language model and fits a small classifier on a few labelled questions of that benchmark. CHAIR2 carries this idea to a small model that reasons on a new task, where the candidates are the model's own sampled solutions and no labels exist. Two things have to change. First, CHAIR's readout does not suffice: while the model reasons, the readout moves towards the answer the model is about to give, right or wrong. CHAIR2 therefore fits its classifier on the hidden states of several layers to score how likely a finished solution is correct. Second, the labels come from designed questions whose answers a program computes: the frozen model answers 1,200 of them and every solution is graded automatically. On a new task the scores weight each of eight sampled solutions and the answer with the largest total weight is returned; decoding is unchanged and no target-task label is used. Across four small models and 23 model-task settings, this improves accuracy over majority voting by 2.13 percentage points (95% interval 1.6 to 2.7), about two thirds of the 3.25 points obtained with target-task labels; restricted to output probabilities, the same procedure gains 0.36. The gain comes from questions that require derivation, not recall, and grows with their number more than with their selection. It is largest on arithmetic and logic and no better than a shuffled-label control on knowledge-dependent tasks; on three settings added later it is clear only on coin flipping, which one type of designed question mirrors. We evaluate the scores by the answers they select, not as calibrated probabilities.
