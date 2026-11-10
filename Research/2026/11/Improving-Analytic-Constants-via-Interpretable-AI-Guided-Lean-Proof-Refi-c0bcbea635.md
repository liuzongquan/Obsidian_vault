---
title: "Improving Analytic Constants via Interpretable AI-Guided Lean Proof Refinement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10961"
tags: ["Lean证明", "Grothendieck常数", "AI数学发现"]
---

# Improving Analytic Constants via Interpretable AI-Guided Lean Proof Refinement

提出可解释Lean蓝图框架，AI智能体迭代改进局部引理，将Grothendieck常数上界再改进10^-17量级。

[阅读原文](https://arxiv.org/abs/2611.10961)

## 内容

arXiv:2611.10961v1 Announce Type: new
Abstract: AI agents are increasingly capable of discovering new mathematical results, yet their reasoning and generated proofs can be difficult to understand and verify. We introduce an interpretable framework for AI-guided mathematical discovery, focused on improving quantitative bounds on analytic constants. Our key insight is that existing proofs often contain slack in intermediate lemmas, which can be tightened without reconstructing the entire argument. To exploit this structure, we represent proofs as partially-formalized Lean blueprints: human-interpretable dependency graphs of definitions, lemmas, and theorems. An AI agent then iteratively refines the Lean code while preserving the blueprint's dependency structure, allowing local improvements to automatically propagate to a verified final bound. This interpretable structure allows humans to inspect the agent's refinements and understand how local improvements propagate to the final theorem. For Grothendieck's constant ($\mathcal{K}\_G$), we obtain $$
\mathcal{K}\_G \leq
\frac{\pi}{2\log(1+\sqrt{2})} - 10^{-17}, $$ an explicit numerical improvement over Krivine's 1977 bound. For Korenblum's constant ($\mathcal{K}\_K$), we obtain $$
\mathcal{K}\_K \geq 0.356565, $$ improving Wang's 2025 bound of $0.3554$. Our experiments demonstrate the potential of both partial formalization and iterative agentic refinement for interpretable mathematical discovery.
