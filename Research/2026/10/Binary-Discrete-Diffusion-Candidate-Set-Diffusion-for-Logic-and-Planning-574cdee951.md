---
title: "Binary Discrete Diffusion: Candidate-Set Diffusion for Logic and Planning Tasks"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28543"
tags: ["二元离散扩散", "候选集", "逻辑推理"]
---

# Binary Discrete Diffusion: Candidate-Set Diffusion for Logic and Planning Tasks

提出二元离散扩散，以每个位置的候选token集合作为噪声状态并支持增删，在Sudoku-Extreme、Boxoban与图着色上稳定优于掩码与均匀扩散基线，语言建模保持竞争力。

[阅读原文](https://arxiv.org/abs/2610.28543)

## 内容

arXiv:2610.28543v1 Announce Type: cross
Abstract: Discrete diffusion models iteratively denoise a noisy sequence of categorical data such as text, enabling any-order generation with self-correction and in-filling capabilities. This makes them promising candidates for reasoning, planning, and constrained-generation tasks like coding and math. Yet masked and uniform diffusion erase a token's identity in a single corruption event, so their noisy states cannot explicitly represent partially resolved uncertainty in which several alternatives remain plausible. We close this gap with Binary Discrete Diffusion, a family of continuous-time discrete-diffusion processes whose noisy state is a set of candidate tokens per position, represented as a binary membership vector. Binary diffusion changes candidate sets through additions and removals, allowing information to be lost and recovered gradually while the diffusion state itself represents partial uncertainty. On Sudoku-Extreme, Boxoban, and graph coloring, the symmetric formulation of binary diffusion consistently outperforms strong, well-tuned masked and uniform baselines under matched architectures and controlled training, sampling, and tuning budgets, with its largest gains on the hardest instances, while remaining competitive on language modeling (Text8, TinyStories, OpenWebText). These results support candidate sets as an effective intermediate representation for iterative reasoning and show that the corruption kernel can materially change the computation learned by the reverse model.
