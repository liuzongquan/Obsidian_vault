---
title: "Evolutional Math: symbolic regression for exact closed forms, with graded verification and reproducible discovery records"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.28381"
tags: ["EvoMath", "符号回归", "闭式解"]
---

# Evolutional Math: symbolic regression for exact closed forms, with graded verification and reproducible discovery records

提出EvoMath符号回归系统，在216个基准定律中精确恢复179个，优于PySR的125个。

[阅读原文](https://arxiv.org/abs/2606.28381)

## 内容

arXiv:2606.28381v2 Announce Type: replace-cross
Abstract: Evolutional Math (EvoMath) is a symbolic-regression system for one narrow task: recovering exact closed forms of mathematical and physical quantities from numerical tables, and recording how each was checked. It combines island-model genetic programming with exact-identification seeds and deterministic searches that propose closed forms before evolution starts: least-squares over libraries of special-function features (link functions, Laurent polynomials, complete elliptic integrals, Gauss hypergeometric and Clausen functions), null-space fits of implicit polynomial laws, and integer-relation searches over families of constants. Results are graded by the strength of the evidence: numerical agreement on held-out points, symbolic identity after constant snapping, and derivations checked step by step. A validity audit tests parameter domains, branch cuts, singularities, limits, and dimensions, and a discovery protocol concludes with a sealed record of the starting point, data, search configuration, random seeds, candidates, verification scripts, and proof status. On 216 benchmark laws, with the same rows, budget (four threads, 300 s per law) and symbolic judge, EvoMath recovered 179 laws exactly (147 in a first run, before two rounds of changes prompted by its misses on these laws), against 125 for PySR, 60 for Operon and 27 for gplearn; it fitted 206 laws, PySR and Operon 194 and 193, and its median time was 8 s per law. Twenty-one constants given to 60 to 300 digits were all classified correctly: 18 identified and 3 controls refused. We also report the limits: the closed forms behind five companion papers were derived first and only re-found by EvoMath, mostly with derived quantities supplied as inputs or with seeds added after a miss. This version replaces the illustrative results of version 1 with measurements. The code is at https://gitlab.com/evomath-group/evomath.
