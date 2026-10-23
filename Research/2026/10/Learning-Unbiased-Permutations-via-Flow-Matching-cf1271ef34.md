---
title: "Learning Unbiased Permutations via Flow Matching"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.16755"
tags: ["PermFlow", "流匹配", "排列学习"]
---

# Learning Unbiased Permutations via Flow Matching

PermFlow在行列和为1的仿射子空间内用流匹配与闭式投影学习多峰排列分布，避免模式坍塌。

[阅读原文](https://arxiv.org/abs/2605.16755)

## 内容

arXiv:2605.16755v2 Announce Type: replace-cross
Abstract: Learning permutations is fundamental to sorting, ranking, and matching, but existing differentiable methods based on entropy-regularized Sinkhorn produce a single softened solution and collapse under ambiguity. We present PermFlow, a conditional flow matching framework that operates directly on the affine subspace of matrices with unit row and column sums. A closed-form tangent-space projector preserves these constraints exactly along every trajectory, by construction rather than through iterative correction, and a nearest-target coupling routes distinct noisy initializations toward distinct valid permutations. The result is a model that captures multimodal permutation distributions rather than collapsing them to a single mode. On a range of problems, PermFlow achieves high accuracy on unambiguous inputs and recovers both valid permutations under ambiguity.
