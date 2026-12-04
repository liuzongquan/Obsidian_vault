---
title: "Flip Graphs in Higher Dimensions: Searching for One-Step Multiplication Algorithms"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03901"
tags: ["张量乘法", "翻转图", "算法搜索"]
---

# Flip Graphs in Higher Dimensions: Searching for One-Step Multiplication Algorithms

将翻转图搜索扩展到多输入张量一步乘法，用GPU搜出43个乘积的最优已知算法。

[阅读原文](https://arxiv.org/abs/2612.03901)

## 内容

arXiv:2612.03901v2 Announce Type: replace-cross
Abstract: Random walks on flip graphs have found several of the best known algorithms for matrix multiplication, but only for products of two inputs. To our knowledge, we are the first to take flip graphs to products of several inputs computed in one step, such as abc, which are tensors of any order. We cast the search for such algorithms as graph search: a state is a correct algorithm, a move rewrites two multiplications without changing the result, and the goal is an algorithm with few multiplications, reached in few moves. We give the exact condition for every move at any order and prove that the moves connect all algorithms for every concise tensor in which three positions have dimension at least 2. Walks run by a GPU engine for tensors of order up to 8 give the best known one-step algorithms over GF(2) for 43 products. Six of them use fewer multiplications than the best algorithms that multiply two inputs at a time, for example 14 instead of 16 for abc mod x 4. Four are proven optimal, and fourteen hold over Z.
