---
title: "When Does Tool Use Increase the Expressive Power of Finite-Precision Recurrent Models?"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2607.06155"
tags: ["工具使用", "表达能力", "图灵完备"]
---

# When Does Tool Use Increase the Expressive Power of Finite-Precision Recurrent Models?

理论分析有限精度循环模型的外部工具调用，证明单条无界纸带可带来图灵完备性并给出状态位数界。

[阅读原文](https://arxiv.org/abs/2607.06155)

## 内容

arXiv:2607.06155v2 Announce Type: replace-cross
Abstract: Modern sequence models are increasingly deployed as agents that interleave token generation with calls to external tools. We study when such tool access increases computational expressivity. We model any fixed finite-precision recurrent sequence model, including finite-precision state-space models (SSMs) with $B$ bits of internal state, as a deterministic finite-state controller interacting with an oracle through a finite command/observation interface, and establish a separation between the two regimes analyzed. First, every finite-state bounded-interface tool with memory set $M$ can be internalized at a cost of at most $\lceil\log\_2|M|\rceil+O(1)$ recurrent bits, so the combined system remains finite-state. Second, a single unbounded tape with only local $\mathtt{read}$/$\mathtt{write}$/$\mathtt{move}$ commands suffices for Turing completeness: every single-tape Turing machine with state set $Q$ and tape alphabet $\Gamma$ is simulated by a controller with $O(\log|Q|+\log|\Gamma|)$ recurrent bits, and $\mathrm{EQ}\_n$ requires $2^n$ states without tools but one constant-size controller with the tape. Third, this construction is realized exactly by a one-layer finite-precision \emph{selective} affine SSM with binary one-hot states, $\{0,1\}$ transition matrices, and zero biases. Under explicitly stated resource conventions, $O(\log B)$ recurrent bits suffice for tape-assisted simulation of any $B$-state Turing machine, whereas directly realizing an arbitrary $B$-state transition map in one exact affine update without external memory requires total recurrent dimension exactly $B-1$. Fixed description size, occupied tape cells, and interaction cost are reported separately from recurrent memory. Our results concern exact expressivity under deterministic semantics, not learnability or empirical performance.
