---
title: "Directing to Diversify: Multi-Directional Search for Automatic Heuristic Design"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31048"
tags: ["PRS", "启发式设计", "组合优化"]
---

# Directing to Diversify: Multi-Directional Search for Automatic Heuristic Design

提出多方向扰动-重写搜索PRS，从扩展、压缩、精修三个方向自动设计启发式算法。

[阅读原文](https://arxiv.org/abs/2610.31048)

## 内容

arXiv:2610.31048v1 Announce Type: new
Abstract: Large language models (LLMs) have demonstrated strong potential to automate heuristic design for NP-hard combinatorial optimization (CO) tasks without human intervention. Recent methods predominantly rely on evolutionary computation (EC) frameworks, where heuristic diversification is mainly induced through EC-like operators or downstream selection, while the direction of heuristic transformation remains largely unharnessed. In this paper, we propose a multi-directional Perturbation-Rewrite Search (PRS) framework for automatic heuristic design that factorizes heuristic transformation through directional search primitives at the generation level. Specifically, PRS operates on heuristic ideas through three complementary directions: expansion toward richer and more expressive designs, compression toward simpler and less specialized designs, and steering for fine-grained refinement, together enabling broader and more sustained exploration of diverse regions in the heuristic design space. PRS further organizes candidate exploration within a breadth-first search-based process with adaptive operator control, which ensures thorough candidate utilization and sustained exploration, and maintains strong search dynamics while preventing premature convergence. Extensive empirical results across diverse CO tasks show that PRS consistently discovers high-quality heuristics, demonstrating the effectiveness and generality of explicitly directional exploration design.
