---
title: "Auditing Tool Traces in Agentic LLMs: Source Localization and Counterfactual Dependence Testing"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.25540"
tags: ["工具轨迹审计", "标签捷径", "TCR-pMHC"]
---

# Auditing Tool Traces in Agentic LLMs: Source Localization and Counterfactual Dependence Testing

提出两阶段审计定位工具结果中的标签捷径，脱敏后TCR-pMHC性能降至随机。

[阅读原文](https://arxiv.org/abs/2610.25540)

## 内容

arXiv:2610.25540v1 Announce Type: cross
Abstract: Agentic LLMs increasingly support scientific prediction by grounding decisions in external evidence. In biology, they promise accurate, interpretable predictions for important problems by integrating complex experimental and computational evidence. However, serialized tool results can contain hidden label shortcuts, such as dataset identifiers or template artifacts, that create apparent success without biological reasoning. To address this risk, we introduce a two-stage audit. Stage 1, Per-Tool TF-IDF Decomposition (PT2D), localizes label-predictive patterns to individual tool results while avoiding signal dilution in the concatenated tool trace. Stage 2, Token-Class Redaction, counterfactually tests whether the frozen LLM depends on the localized shortcut. We apply this audit to TCR-pMHC binding, where tool augmentation substantially outperforms a no-evidence baseline. At face value, this suggests that the LLM has learned to use scientific evidence. The audit overturns this interpretation: PT2D localizes the strongest signal to identifiers in one tool result, and redacting them reduces performance to chance. These findings show how hidden label shortcuts can masquerade as scientific reasoning or discovery, motivating source-level audits before benchmark gains are trusted.
