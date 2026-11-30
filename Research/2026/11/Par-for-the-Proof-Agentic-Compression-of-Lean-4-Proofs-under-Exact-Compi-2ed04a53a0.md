---
title: "Par for the Proof: Agentic Compression of Lean 4 Proofs under Exact Compiler Feedback"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36985"
tags: ["Lean 4", "证明压缩", "gpt-6.1-sol"]
---

# Par for the Proof: Agentic Compression of Lean 4 Proofs under Exact Compiler Feedback

用前沿模型配合Lean元程序以编译器精确代价搜索证明重写，60题基准长度降80.2%、心跳数降83.4%，平均每题花费2.83美元。

[阅读原文](https://arxiv.org/abs/2611.36985)

## 内容

arXiv:2611.36985v1 Announce Type: new
Abstract: We describe our closed-track entry to the Lean Refactor Arena, where Lean 4 proofs must be rewritten to be shorter (fewer tokens) and cheaper to check (fewer heartbeats) while still compiling on every listed toolchain, for at most \$3 of API spend per problem. We treat the task as a search against an exact, compiler-defined cost. A frontier model (gpt-6.1-sol) proposes proofs. A Lean metaprogram inserted into the target file measures each candidate as the competition does, at the cost of elaborating one declaration, and the best candidate so far is replaced only by one with a strictly higher three-axis score. A deterministic Lean optimizer then polishes the winner with verified local rewrites, and a reproduction of the competition scorer judges it. On the 60-problem final benchmark, our submission scores a combined 87.88 on the arena (length -80.2%, heartbeats -83.4%, all 67 cross-toolchain checks passed), at \$2.83 per problem on average and \$2.97 at most. The score tracked the number of verified evaluations the budget bought: a cheaper model per turn, a session policy that spends the whole allowance, and half-price Flex tokens each raised it, while more information, more structure, or forced diversity did not.
