---
title: "Theoretical Foundations of Computational Islamic Jurisprudence (Fiqh)"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18593"
tags: ["计算伊斯兰法学", "形式系统", "阿拉伯语"]
---

# Theoretical Foundations of Computational Islamic Jurisprudence (Fiqh)

论文为计算伊斯兰法学建立三层形式语言与Horn子句推理系统，并证明语法无歧义和线性解析复杂度。

[阅读原文](https://arxiv.org/abs/2611.18593)

## 内容

arXiv:2611.18593v1 Announce Type: new
Abstract: This paper presents the theoretical foundations and a comprehensive formal system for Computational Islamic Jurisprudence (Fiqh). We begin by establishing six foundational principles that distinguish computational Fiqh from conventional natural language processing and general theological formalization. These principles define Islamic jurisprudence as a normative deductive science operating on empirically grounded facts, necessitating a dual inductive-deductive methodology, and requiring a logical foundation specifically engineered for Fiqh rather than adopted from existing formalisms. Based on these principles, we construct a three-layer stratified computational language, $\mathcal{F} = D \circ A \circ G$, consisting of: (1) an Arabic Morphological/Grammatical Grounding Engine that transforms fully vocalized Classical Arabic into language-independent Grounded Action Structures (GAS); (2) the Arabic Reified Action Calculus (ARAC) that normalizes these structures into canonical logical representations; and (3) a function-free Horn-clause Datalog engine for executable legal deduction. Furthermore, we introduce a bridging methodology (Algorithm $\Omega$) that dynamically generates a Fiqh-Categorized Attribute Grammar from inductively extracted Horn clauses via an Ontological Meta-Map ($\mathcal{M}\_{onto}$), seamlessly connecting the inductive extraction of legal rules to their deductive application. The paper rigorously proves the system's semantic correctness, representational completeness, termination, and decidability. Crucially, by leveraging morphosyntactic inflection markers ($\delta$ modes) as structural constraints, we prove the strict unambiguity of the proposed grammar, achieving deterministic $O(n)$ linear parsing complexity. This work provides a mathematically verifiable, epistemologically grounded, and computationally tractable foundation for automated Islamic jurisprudence.
