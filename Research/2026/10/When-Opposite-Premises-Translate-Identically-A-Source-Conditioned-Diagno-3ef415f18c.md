---
title: "When Opposite Premises Translate Identically: A Source-Conditioned Diagnostic for Multilingual Commonsense Items"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.24428"
tags: ["翻译诊断", "反事实前提", "LaBSE"]
---

# When Opposite Premises Translate Identically: A Source-Conditioned Diagnostic for Multilingual Commonsense Items

提出源条件诊断检测多语常识题极性反转后的翻译碰撞，斯瓦希里语每组710对中最多113例完全相同输出。

[阅读原文](https://arxiv.org/abs/2610.24428)

## 内容

arXiv:2610.24428v1 Announce Type: cross
Abstract: Multilingual reasoning comparisons depend on translated premises preserving the relations in their English sources. Automatic translation scores can rank source-target pairs, but an acceptance decision alone cannot certify a counterfactual benchmark field. We test a source-contrast diagnostic for ACCORD premises: reverse the English polarity, translate both arms independently, count identical target outputs, and score each arm against its own source. Across 71 matched question identities at two containing-item depths, five target languages, and three translation checkpoints, Swahili has 63, 113, and 67 exact collisions among 710 pairs per checkpoint. At a human-reference-calibrated threshold, round-trip NLI passes both arms of 3 of the 113 NLLB-3.3B collisions, while LaBSE passes 78. Each collision proves at least one unfaithful translation, but does not identify its arm. These controlled measurements do not establish screening accuracy on spontaneous translation errors or a language-by-hop reasoning effect; the study has no native equivalence labels or answer-model evaluation.
