---
title: "When Opposite Premises Translate Identically: A Source-Conditioned Diagnostic for Multilingual Commonsense Items"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 68
published: "2026-10-21T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24428"
tags: ["多语言基准", "翻译诊断", "常识推理"]
---

# When Opposite Premises Translate Identically: A Source-Conditioned Diagnostic for Multilingual Commonsense Items

论文提出源条件对比诊断，通过反转英文极性并独立翻译检测多语言常识题目的翻译塌陷，发现斯瓦希里语存在大量完全相同的译文。

[阅读原文](https://arxiv.org/abs/2610.24428)

## 内容

arXiv:2610.24428v1 Announce Type: new
Abstract: Multilingual reasoning comparisons depend on translated premises preserving the relations in their English sources. Automatic translation scores can rank source-target pairs, but an acceptance decision alone cannot certify a counterfactual benchmark field. We test a source-contrast diagnostic for ACCORD premises: reverse the English polarity, translate both arms independently, count identical target outputs, and score each arm against its own source. Across 71 matched question identities at two containing-item depths, five target languages, and three translation checkpoints, Swahili has 63, 113, and 67 exact collisions among 710 pairs per checkpoint. At a human-reference-calibrated threshold, round-trip NLI passes both arms of 3 of the 113 NLLB-3.3B collisions, while LaBSE passes 78. Each collision proves at least one unfaithful translation, but does not identify its arm. These controlled measurements do not establish screening accuracy on spontaneous translation errors or a language-by-hop reasoning effect; the study has no native equivalence labels or answer-model evaluation.
