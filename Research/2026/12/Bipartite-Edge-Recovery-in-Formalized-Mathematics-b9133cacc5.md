---
title: "Bipartite Edge Recovery in Formalized Mathematics"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02458"
tags: ["形式化数学", "链接预测", "Lean"]
---

# Bipartite Edge Recovery in Formalized Mathematics

论文将自然语言与 Lean 形式化库的对应关系建模为二分图链接预测，精度与 F1 优于纯 LLM 基线且成本更低。

[阅读原文](https://arxiv.org/abs/2612.02458)

## 内容

arXiv:2612.02458v2 Announce Type: replace-cross
Abstract: Several major recent breakthroughs in mathematics were enabled by machine-driven, large-scale autoformalization of mathematics, with the translation of whole papers and textbooks into machine-checked libraries. However, there remains an open problem of verifying that the two representations, a natural-language (NL) source and a formal-language (FL) library, are equivalent. We model the pairing as a bipartite knowledge graph (KG) whose cross-edges, labeled \emph{formalizes}, link NL statement(s) to the corresponding FL declaration(s). We study the recovery and generation of these cross-edges as a link-prediction problem. Recovery predicts human-labeled cross-edges between existing NL-FL corpora; generation is autoformalization of NL that produces these cross-edges together with the formal declarations. These problems are particularly challenging as they may be sparse and many-to-many: a statement may be split into several declarations, a declaration may serve several statements, and many vertices may have no counterpart. We leverage community-developed projects with labeled \LaTeX{} (NL) and Lean (FL) cross-edges to train a model combining gradient-boosted edge scores, a global assignment that may leave a statement unmatched, and deferral of uncertain edges to an LLM. Across six projects, our pipeline improves edge precision and $F\_1$ over an LLM-only baseline at less than half of its API cost, and it transfers to improved formalization of research mathematics.
