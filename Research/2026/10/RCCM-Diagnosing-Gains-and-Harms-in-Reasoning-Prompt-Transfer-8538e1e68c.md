---
title: "RCCM: Diagnosing Gains and Harms in Reasoning-Prompt Transfer"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 78
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19872"
tags: ["RCCM", "推理提示迁移"]
---

# RCCM: Diagnosing Gains and Harms in Reasoning-Prompt Transfer

提出RCCM诊断框架，通过记录生成结束方式分析推理提示在不同模型部署上的增益与损害反转。

[阅读原文](https://arxiv.org/abs/2610.19872)

## 内容

arXiv:2610.19872v1 Announce Type: new
Abstract: A reasoning prompt can improve one deployment and degrade another. RCCM (Reasoning-Control Capability Mismatch) examines these reversals by pairing answers to the same questions with records of how generation ends. Across five open-weight deployments and nine strategies, aggregate accuracy hides substantial question-level gains and harms; a common-budget MATH500 evaluation examines transfer on a separate sample. On 60 additional questions, concise reasoning improves Phi's automatic answer matching at a 2,048-token cap across three collections, but sharply reduces Qwen's. Author-reviewed final-answer commitments give a smaller, statistically unresolved Phi gain. Reserving an answer stage also improves matching, with additional input and call costs. These results show why a prompt benefit must be interpreted alongside its execution and evaluation: matching a reference answer need not mean delivering it, and an apparent compression benefit may admit another explanation. RCCM records this evidence for reproducible transfer comparisons.
