---
title: "Revision-Based Learning from Interactive Experience and Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.26636"
tags: ["RELIEF", "交互反馈", "代码生成"]
---

# Revision-Based Learning from Interactive Experience and Feedback

论文提出 RELIEF，用编码 Agent 依据用户对生成界面的交互反馈修订产物并回填训练监督，基于 200 个网站与 355 段交互记录做微调实验。

[阅读原文](https://arxiv.org/abs/2610.26636)

## 内容

arXiv:2610.26636v2 Announce Type: replace
Abstract: Code generation models are increasingly used to produce interactive artifacts, such as websites and user interfaces. Many properties that determine whether these interfaces are useful only become apparent through realistic interaction, making them difficult to incorporate into model training. In this paper, we introduce RELIEF (REvision-based Learning from Interactive Experience and Feedback), a method for improving code generation models using feedback on their generated interfaces. RELIEF uses a coding agent to revise these interfaces, then incorporates the improvements into their original generation traces to produce supervision for fine-tuning. To evaluate RELIEF, we collected a dataset of 200 synthetically generated websites paired with 355 interaction recordings and accompanying feedback from 24 users. We used critiques derived from code inspection, automated interaction, explicit human feedback, and human interaction recordings to fine-tune variants of two code generation models. Our results show that feedback effectiveness varies with base model capabilities, with critiques inferred from human interaction recordings leading to the largest usability improvements overall under our tested models.
