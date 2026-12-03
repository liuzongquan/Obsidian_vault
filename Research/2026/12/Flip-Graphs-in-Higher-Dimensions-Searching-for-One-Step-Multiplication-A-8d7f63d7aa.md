---
title: "Flip Graphs in Higher Dimensions: Searching for One-Step Multiplication Algorithms"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03901"
tags: ["Flip Graphs", "矩阵乘法", "算法搜索"]
---

# Flip Graphs in Higher Dimensions: Searching for One-Step Multiplication Algorithms

将flip graph推广到高阶张量，搜索一步乘法算法并在GF(2)上取得改进。

[阅读原文](https://arxiv.org/abs/2612.03901)

## 内容

arXiv:2612.03901v1 Announce Type: cross
Abstract: Flip graphs search for algorithms that multiply with few multiplications, and they hold several records for matrix multiplication, but only for products of two inputs. To our knowledge, we are the first to take flip graphs to products of several inputs computed in one step, such as abc, that is, to tensors of any order. We formulate the flip graph as a graphsearch problem: a state is a correct algorithm, its cost is the number of multiplications, and a move rewrites two multiplications without changing the result. We give the exact condition for every move at any order and prove that the moves connect all algorithms for every concise tensor. Walks run by a GPU engine for tensors of order up to 8 give the best known one-step algorithms over GF(2) for 43 products. Six of our schemes use fewer multiplications, in a single round, than the best algorithms that multiply two inputs at a time, for example 14 instead of 16 for abc mod x4. Four schemes are proven optimal, and fourteen hold over Z.
