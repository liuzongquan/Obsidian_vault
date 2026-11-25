---
title: "Verified Proof Refactoring with Codex and Qwen"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31762"
tags: ["Lean 4", "Codex", "证明重构"]
---

# Verified Proof Refactoring with Codex and Qwen

用本地Qwen与Codex CLI重构Lean 4证明，在Lean Refactor Arena开源LLM赛道获第一。

[阅读原文](https://arxiv.org/abs/2611.31762)

## 内容

arXiv:2611.31762v1 Announce Type: new
Abstract: We refactor existing Lean 4 proofs to reduce source length and checking cost while preserving theorem statements and compatibility across Lean versions. A locally served Qwen model uses the open-source Codex CLI to inspect source, retrieve declarations, and test proof replacements. The host keeps a replacement only if it improves the objective and Lean accepts it on every required version. A deterministic CPU pass then refines the verified proofs. On the 60 problems in Lean Refactor Arena, model search achieves a local mean combined score of 82.07, and cleanup raises it to 82.18. The final proofs pass all 127 required proof--version checks. Our system placed first in the open-source LLM track of Lean Refactor Arena at VeriCodeGen.
