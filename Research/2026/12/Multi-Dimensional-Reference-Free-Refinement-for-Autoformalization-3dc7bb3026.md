---
title: "Multi-Dimensional Reference-Free Refinement for Autoformalization"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2601.23166"
tags: ["自动形式化", "miniF2F", "定理证明"]
---

# Multi-Dimensional Reference-Free Refinement for Autoformalization

提出无参考多维度迭代精修实现全定理自动形式化，miniF2F得90.27%、ProofNet得52.45%。

[阅读原文](https://arxiv.org/abs/2601.23166)

## 内容

arXiv:2601.23166v3 Announce Type: replace
Abstract: While statement autoformalization has advanced rapidly, full-theorem autoformalization remains largely unexplored. Existing iterative refinement methods for statement autoformalization typically improve isolated aspects of formalization quality, such as syntactic correctness, but struggle to jointly optimize multiple dimensions of quality, a key requirement for full-theorem autoformalization. We introduce a reference-free iterative refinement process for full-theorem autoformalization at inference time that leverages complementary feedback from theorem provers and LLM-based judges, without access to existing formalizations or human intervention. Our approach optimizes a masked composite objective over a hard dimension, formal validity as determined by a theorem prover, and a set of soft dimensions. We introduce an acceptance policy that monotonically improves the estimated composite objective and establish conditional theoretical guarantees characterizing its convergence and behavior under judge uncertainty. We also propose a responsiveness map that characterizes how different LLMs, acting in different roles, preferentially improve these dimensions, enabling principled generator selection. Experiments show that our method improves multiple dimensions of formalization quality, achieving overall scores of 90.27% on miniF2F and 52.45% on ProofNet, with 49.18% and 17.74% of instances having maximum scores across all evaluation dimensions, respectively.
