---
title: "Explorable Proofs: Making Written Proofs Explorable by Grounding Them in Formal Representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2604.02598"
tags: ["Explorable Proofs", "Lean", "证明理解"]
---

# Explorable Proofs: Making Written Proofs Explorable by Grounding Them in Formal Representations

提出explorable theorems，用LLM将定理与证明翻译为Lean并链接原文，支持逐步追踪与反例测试，用户研究显示理解更佳。

[阅读原文](https://arxiv.org/abs/2604.02598)

## 内容

arXiv:2604.02598v3 Announce Type: replace-cross
Abstract: LLM-generated explanations can make technical content more accessible, but there is a ceiling on what they can support interactively. Because LLM outputs are static text, they cannot be executed or stepped through. We argue that grounding explanations in a formalized representation enables interactive affordances beyond what static text supports. We instantiate this idea for mathematical proof comprehension with explorable theorems, a system that uses LLMs to translate a theorem and its written proof into Lean, a programming language for machine-checked proofs, and links the written proof with the Lean code. Readers can work through the proof at a step-level granularity, test custom examples or counterexamples, and trace the logical dependencies bridging each step. Each worked-out step is produced by executing the Lean proof on that example and extracting its intermediate state. A user study ($n = 16$) shows potential advantages of this approach: in a proof-reading task, participants who had access to the provided explorability features gave better, more correct, and more detailed answers to comprehension questions, demonstrating a stronger overall understanding of the underlying mathematics.
