---
title: "LeanExplore Bench: A Benchmark for Lean 4 Declaration Search"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00494"
tags: ["LeanExplore", "Lean 4", "声明检索"]
---

# LeanExplore Bench: A Benchmark for Lean 4 Declaration Search

发布LeanExplore Bench，含3200条Lean 4声明检索查询并评测多个引擎。

[阅读原文](https://arxiv.org/abs/2612.00494)

## 内容

arXiv:2612.00494v1 Announce Type: cross
Abstract: We present LeanExplore Bench, a benchmark for search engines that index Lean 4 declarations. It consists of 3,200 queries about Mathlib, split evenly across four types of query: names and keywords; natural language; formal statements and proof states; and questions derived from Lean Zulip threads. Every query is paired with one or more Mathlib declarations that answer it. We report scores for four hosted engines, a BM25 baseline, and Lumen, the development version of LeanExplore. Among the hosted engines, Lean Finder leads with an MRR@10 of 83.4, ahead of LeanSearch at 73.6, Octo Search at 67.0, and LeanExplore at 48.4. Lumen, which we designed on the benchmark's development split and which searches the descriptions that the query writer saw, scores 92.5. A query often has correct answers beyond the declaration it was written for, and counting them raises the scores of the hosted engines by 8 to 12 points. The dataset and the code are public.
