---
title: "Researcher-in-the-Loop Evolutionary Discovery of Entanglement-Assisted Quantum Code Families"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41183"
tags: ["量子纠错码", "程序进化", "Lean验证"]
---

# Researcher-in-the-Loop Evolutionary Discovery of Entanglement-Assisted Quantum Code Families

研究者闭环的LLM程序进化发现纠缠辅助量子码族，Lean验证代数证书并填补归档表54个空缺。

[阅读原文](https://arxiv.org/abs/2610.41183)

## 内容

arXiv:2610.41183v1 Announce Type: new
Abstract: LLM-guided program evolution can produce mathematical constructions, but validity, generality, and reproducibility require distinct evidence. We develop a researcher-in-the-loop discovery pipeline that combines program evolution, exact evaluation, mathematical generalization, certified nonexistence checks, and formal proof checking. We apply it to entanglement-assisted quantum error-correcting codes (EAQECCs). Starting from tasks that did not specify a family formula, evolved programs produced finite qubit constructions whose structure researchers generalized to the family $[[n,1,n-1;n-q-1]]\_q$ for prime powers $q\ge3$ at $n\ge2q+1$ and for $q=2$ at odd $n\ge5$. Lean checks the algebraic certificate underlying this family. Together with entanglement lifting, the family closes 54 gaps in archived EAQECC tables. The released evidence includes 115 verified code records, ten nonexistence results with checked DRAT proofs, family implementations, and preserved search programs for exact checks and seeded replay. In a controlled cohort of eight paired generation blocks, validation-selected iterative programs achieve success in 46.1% and 31.6% of held-out executions at unseen lengths $n=13,15$, compared with 19.5% and 3.1% for independently generated programs. In this setting, program evolution and researcher analysis turn finite computational discoveries into a proved family with independently checkable evidence.
