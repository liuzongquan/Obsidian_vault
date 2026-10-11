---
title: "Imperative Interference: Social Register Shapes Instruction Topology in Large Language Models"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 80
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.25015"
tags: ["指令拓扑", "社会语域", "多语言提示"]
---

# Imperative Interference: Social Register Shapes Instruction Topology in Large Language Models

研究系统提示社会语域，发现祈使语气跨语言导致指令拓扑反转，陈述式改写降低81%方差。

[阅读原文](https://arxiv.org/abs/2603.25015)

## 内容

arXiv:2603.25015v2 Announce Type: replace-cross
Abstract: System prompt instructions that cooperate in English compete in Spanish, with the same semantic content, but opposite interaction topology. We present instruction-level ablation experiments across four languages and four models showing that this topology inversion is mediated by social register: the imperative mood carries different obligatory force across speech communities, and models trained on multilingual data have learned these conventions. Declarative rewriting of a single instruction block reduces cross-linguistic variance by 81% (p = 0.029, permutation test). Rewriting three of eleven imperative blocks shifts Spanish instruction topology from competitive to cooperative, with spillover effects on unrewritten blocks. These findings suggest that models process instructions as social acts, not technical specifications: "NEVER do X" is an exercise of authority whose force is language-dependent, while "X: disabled" is a factual description that transfers across languages. If register mediates instruction-following at inference time, it plausibly does so during training. We state this as a testable prediction: constitutional AI principles authored in imperative mood may create language-dependent alignment. Corpus: 22 hand-authored probes against a production system prompt decomposed into 56 blocks.
