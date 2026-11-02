---
title: "SERIAL-7: Deriving, Realizing, and Preserving Machine-Verifiable Outputs Across Representations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41308"
tags: ["SERIAL-7", "结构化输出", "可验证生成"]
---

# SERIAL-7: Deriving, Realizing, and Preserving Machine-Verifiable Outputs Across Representations

发布韩英双语SERIAL-7基准，用可执行校验评估七种表示下的结构化输出，十个模型全合规率差异显著。

[阅读原文](https://arxiv.org/abs/2610.41308)

## 内容

arXiv:2610.41308v1 Announce Type: new
Abstract: Large language models increasingly generate structured outputs consumed by programs and downstream systems, where semantic correctness alone does not guarantee reliable execution. We introduce SERIAL-7, a Korean-English benchmark built around an executable verification framework for machine-verifiable generation across seven representations. Using 177 validated canonical artifacts, SERIAL-7 separates semantic derivation (Derive), constrained artifact generation (Realize), and cross-representation preservation (Preserve). Its 43 atomic representation constraints are paired with executable checks over format, structure, and task-specific semantics, enabling progressively stricter verification from representation compliance to full artifact validity. Across ten models, REALIZE-L3 HSR ranges from 42.0% to 93.9%, while Full Compliance exposes additional artifact-level failures beyond correct final answers and valid representations. These results show that reliable structured generation requires explicit, executable verification of how artifacts are realized and preserved across representations.
