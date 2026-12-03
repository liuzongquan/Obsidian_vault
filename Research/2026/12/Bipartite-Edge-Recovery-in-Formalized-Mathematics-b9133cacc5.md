---
title: "Bipartite Edge Recovery in Formalized Mathematics"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02458"
tags: ["形式化数学", "Lean", "链接预测"]
---

# Bipartite Edge Recovery in Formalized Mathematics

将自然语言与Lean形式化库配对建模为二分图链接预测，六个项目上精度与F1优于纯LLM基线且成本减半。

[阅读原文](https://arxiv.org/abs/2612.02458)

## 内容

arXiv:2612.02458v1 Announce Type: cross
Abstract: Several major recent breakthroughs in mathematics were enabled by machine-driven, large-scale autoformalization of mathematics, with the translation of whole papers and textbooks into machine-checked libraries. However, there remains an open problem of verifying that the two representations, a natural-language (NL) source and a formal-language (FL) library, are equivalent. We model the pairing as a bipartite knowledge graph (KG) whose cross-edges, labeled \emph{formalizes}, link NL statement(s) to the corresponding FL declaration(s). We study the recovery and generation of these cross-edges as a link-prediction problem. Recovery predicts human-labeled cross-edges between existing NL-FL corpora; generation is autoformalization of NL that produces these cross-edges together with the formal declarations. These problems are particularly challenging as they may be sparse and many-to-many: a statement may be split into several declarations, a declaration may serve several statements, and many vertices may have no counterpart. We leverage community-developed projects with labeled \LaTeX{} (NL) and Lean (FL) cross-edges to train a model combining gradient-boosted edge scores, a global assignment that may leave a statement unmatched, and deferral of uncertain edges to an LLM. Across six projects, our pipeline improves edge precision and $F\_1$ over an LLM-only baseline at less than half of its API cost, and it transfers to improved formalization of research mathematics.
