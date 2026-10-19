---
title: "Same-Number Citation Swaps: Stress-Testing Jev as a Financial Evidence Judge"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.08675"
tags: ["Jev", "引用校验", "金融证据"]
---

# Same-Number Citation Swaps: Stress-Testing Jev as a Financial Evidence Judge

以Jev作为GPT-4.1-mini财报计算链的证据校验器，通过同数换位实验揭示数值正确但引用财务角色错误的盲区。

[阅读原文](https://arxiv.org/abs/2610.08675)

## 内容

arXiv:2610.08675v2 Announce Type: replace
Abstract: Financial reports repeat values across periods, metrics and accounting lines, allowing an LLM-generated calculation to be numerically correct while citing the wrong financial role. We evaluate what probabilistic evidence verification adds beyond number matching using Jev as a source-support verifier for GPT-4.1-mini calculation traces. A signed-number-at-pointer baseline explains most recovery over exact quotation checks. To isolate the remaining role-recognition problem, we hold operands and arithmetic fixed, move citations between same-number cells, and retain controls that express equivalent facts. These contrasts reveal both wrong-role citations that pass and valid alternative citations that are withheld. Explicit column labels improve selected wrong-role decisions while also lowering support for some equivalent evidence. A constructed follow-up on 36 new source pages, labeled by a non-author reviewer, extends this evaluation and exposes the same tradeoff between detecting role errors and retaining valid citations. The contribution is a controlled evaluation that identifies what a probabilistic financial verifier distinguishes when numerical matching is held fixed. For LLM-based financial assistants, it makes numerical correctness, cited-role support and acceptance outcomes separately assessable.
