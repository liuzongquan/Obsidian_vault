---
title: "Deeper Backpropagation or More Updates? Training Looped Language Models Across Budgets"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38422"
tags: ["循环层LM", "反传窗口", "训练预算"]
---

# Deeper Backpropagation or More Updates? Training Looped Language Models Across Budgets

研究循环层语言模型的反向传播窗口选择，发现训练预算增大后短窗口优势明显缩小。

[阅读原文](https://arxiv.org/abs/2610.38422)

## 内容

arXiv:2610.38422v1 Announce Type: new
Abstract: Repeating transformer layers can improve language model performance without adding parameters. However, the added computational depth increases both forward and backward computation costs during training. Training such models requires choosing a backward window that controls how many final layer repetitions retain gradients during backpropagation. Longer windows improve per-token learning efficiency but increase per-update cost, while shorter windows reduce per-update cost but sacrifice per-token efficiency. Understanding which window performs better requires examining different training budgets. Prior work compares backward windows across computational budgets. When training budgets increase, it remains unclear whether the same window continues to perform best. We measure how the relative performance of two windows shifts as training budgets grow. Our method isolates per-token efficiency by training both windows on identical data, and compares complete training recipes at approximately equal training time at each budget. Results show that shorter windows lose much of their advantage as budgets grow. Controlled experiments show that both benefits decrease at larger budgets, with a greater decline in the benefit of extended training. Backward window comparisons depend on the available budget, and the preferred window among the tested candidates can change as the budget grows.
