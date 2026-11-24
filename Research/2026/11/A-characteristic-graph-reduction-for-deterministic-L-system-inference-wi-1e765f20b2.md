---
title: "A characteristic-graph reduction for deterministic L-system inference with classical and quantum-heuristic solvers"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2411.19906"
tags: ["L-system", "特征图归约", "QAOA"]
---

# A characteristic-graph reduction for deterministic L-system inference with classical and quantum-heuristic solvers

提出特征图归约，将D0L系统推断转化为最大独立集与SAT，并试验QAOA候选生成。

[阅读原文](https://arxiv.org/abs/2411.19906)

## 内容

arXiv:2411.19906v4 Announce Type: replace-cross
Abstract: L-systems are widely used to model and simulate biological growth processes, including plant development. Motivated by the broader goal of automating L-system construction, this paper studies the formal deterministic context-free L-system (D0L-system) inference problem in which the input is a finite, noise-free sequence of strings. We introduce the characteristic graph of a string sequence and prove that the existence of a compatible D0L-system is equivalent to the existence of an independent set of a prescribed size in this graph. This gives polynomial reductions from D0L inference to maximum independent set (MIS) and SAT, and hence an exact classical decision route when combined with an exact MIS or SAT solver. We also describe a Quantum Approximate Optimization Algorithm (QAOA)-based quantum heuristic for generating candidate independent sets. This heuristic is not a decision procedure for D0L inference, and failure of the heuristic is inconclusive rather than a certificate of nonexistence. We include computational validation on $22$ generated D0L traces and $8$ negative controls, explicitly incorporate known fixed-identity symbols, and report small statevector QAOA simulations. The quantum component is presented as a proof-of-concept candidate generator, not as a claimed quantum speedup; the immediately useful contribution is the characteristic-graph reduction and the exact classical/SAT decision framework it enables.
