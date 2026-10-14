---
title: "Reset Early, Reset Often, Eliminate Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18204"
tags: ["SATResetCoP", "连接表证明", "TPTP"]
---

# Reset Early, Reset Often, Eliminate Models

提出SATResetCoP，放弃对无产出的tableau回溯而开新表以更快积累地面子句，在TPTP上比基线提升54%，MPTP2078上求解616题。

[阅读原文](https://arxiv.org/abs/2610.18204)

## 内容

arXiv:2610.18204v1 Announce Type: cross
Abstract: Connection-tableau provers typically construct closed tableaux by backtracking search. This gives lightweight proof procedures, but their low-memory search state leaves little derived information to reuse after a failed attempt. SATCoP addresses this by retaining grounded tableau clauses in an incremental SAT solver, allowing the prover to refute the problem once the accumulated ground clauses become propositionally unsatisfiable. We introduce SATResetCoP, which relies more directly on this persistent SAT state by not backtracking on unproductive tableaux and instead starting new ones to generate further ground clauses for the SAT solver. On TPTP, SATResetCoP improves over our leanCoP-style baseline by 54% and our SATCoP-style baseline by 18%. On the bushy MPTP2078 benchmark, it solves 616 problems, a 49% improvement over our leanCoP-style baseline and a 12% improvement over our SATCoP-style baseline. These results suggest that changing tableau guidance to accumulate useful ground clauses faster improves the performance of the prover.
