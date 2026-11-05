---
title: "Lattice Deduction Transformers"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.08605"
tags: ["LDT", "数独", "逻辑演绎"]
---

# Lattice Deduction Transformers

提出Lattice Deduction Transformer，80万参数模型在Sudoku-Extreme上解出99.999%测试题。

[阅读原文](https://arxiv.org/abs/2605.08605)

## 内容

arXiv:2605.08605v2 Announce Type: replace-cross
Abstract: We introduce the Lattice Deduction Transformer (LDT), a recurrent transformer that approximates logically sound deduction by projecting its latent state through a lattice between forward passes. We train on-policy in a process that mirrors deduction in a search-based constraint solver and supervise training via a domain-agnostic approximation of the set of solution candidates based on abstract interpretation. An $800$K-parameter LDT outperforms prior small recurrent reasoners on Sudoku-Extreme with under $2\%$ of their estimated training FLOPs, solving $99.999\%$ of the $422{,}786$ test puzzles. The model is nearly always sound, in that it gives a wrong answer for $4$ of $1.27$M puzzle evaluations, and otherwise returns a correct answer or abstains. A $1.8$M-parameter LDT variant reaches $99.8\%$ accuracy on Maze-Hard. Our code is available at github.com/lcrh/lattice-deduction-transformers.
