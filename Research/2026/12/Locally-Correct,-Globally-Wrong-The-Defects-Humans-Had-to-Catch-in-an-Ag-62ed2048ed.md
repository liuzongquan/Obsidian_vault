---
title: "Locally Correct, Globally Wrong: The Defects Humans Had to Catch in an Agent-Built System"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04234"
tags: ["编码代理", "缺陷分类", "人机修正"]
---

# Locally Correct, Globally Wrong: The Defects Humans Had to Catch in an Agent-Built System

分析代理编写代码经人工修正发现的95个缺陷，指出自动测试覆盖不足。

[阅读原文](https://arxiv.org/abs/2612.04234)

## 内容

arXiv:2612.04234v1 Announce Type: cross
Abstract: AI coding agents can produce code that passes tests but still contains defects found during human testing. We examine these defects in a deployed software system by tracing agent written code to subsequent human directed corrections through a blame linkage procedure. We identify 95 defects across 57 agent commits and compare them with Tambon et al.'s taxonomy of function level error. Interestingly, many defects fell outside the taxonomy, particularly those involving inconsistent sources of truth and incomplete change propagation. Only a minority of defects were caught by automated tests. These findings highlight gaps in existing approaches to assessing agent written code. This paper provides an initial dataset for benchmarking defect detection using human directed corrections as reference.
