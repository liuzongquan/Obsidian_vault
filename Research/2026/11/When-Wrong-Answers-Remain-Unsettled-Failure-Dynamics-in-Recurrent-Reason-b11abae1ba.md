---
title: "When Wrong Answers Remain Unsettled: Failure Dynamics in Recurrent Reasoners"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28971"
tags: ["HRM", "循环推理", "失败动态"]
---

# When Wrong Answers Remain Unsettled: Failure Dynamics in Recurrent Reasoners

论文研究HRM在Sudoku-Extreme上的失败动态，发现正确答案稳定保持而多数错误答案无法稳定收敛。

[阅读原文](https://arxiv.org/abs/2611.28971)

## 内容

arXiv:2611.28971v1 Announce Type: new
Abstract: When a recurrent reasoner returns a wrong answer, is its computation finished or merely stopped? We test this on a trained Hierarchical Reasoning Model (HRM; 27M parameters, Sudoku-Extreme) by running the recurrence for one more inference budget and comparing with an unperturbed control. Solved answers persist (0.95 of 512 endpoints). Wrong answers mostly do not: 0.42 of near-miss answers (n=170) and 0.18 of all 512 wrong endpoints keep their answer. Perturbations from 0.05x to 20x the terminal-update scale barely change these rates, so the measurement reflects continued recurrence, not noise sensitivity. The solved-above-wrong ordering also holds in five further settings (a second seed, TRM, Maze, GRAM-guided TRM, N-Queens), but a fixed 1/2 persistence threshold does not, and neither do HRM's endpoint-spectrum and fast-versus-slow predictability patterns, which are not universal diagnostics. Perturb-and-reselect (known from prior work) is consistent with this: frozen noise gains 4.8 accuracy points (197 gained, 2 lost), but compute-matched extended depth gains 5.6 and Sudoku symmetry augmentation 34.6, so noise is not the best use of the budget. Conclusions are limited to finite horizons and one primary HRM checkpoint; they do not exclude asymptotic attractors.
