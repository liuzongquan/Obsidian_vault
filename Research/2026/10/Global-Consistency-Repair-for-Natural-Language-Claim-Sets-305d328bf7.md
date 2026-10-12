---
title: "Global Consistency Repair for Natural-Language Claim Sets"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.13600"
tags: ["QXR", "全局一致性修复", "声明集"]
---

# Global Consistency Repair for Natural-Language Claim Sets

提出QXR框架，将不一致自然语言声明集的修复形式化为集合级冲突定位与最小删减问题。

[阅读原文](https://arxiv.org/abs/2601.13600)

## 内容

arXiv:2601.13600v2 Announce Type: replace
Abstract: NLP systems increasingly aggregate claims from retrieved passages, documents, and generated reasoning steps. Yet current factuality methods mostly verify claims individually or compare pairs of claims, leaving open the question of whether the entire aggregated claim set can be retained coherently. This misses a fundamental failure mode: claims may be locally plausible and pairwise compatible while still being jointly inconsistent. We formalize global consistency repair: given an inconsistent natural-language claim set, preserve the largest coherent subset while localizing the compact sources of inconsistency. We introduce QXR, an adaptive diagnosis-and-repair framework that treats an LLM as a noisy set-level consistency judge, localizes minimal conflicting subsets, and repairs the claim set by deleting a small hitting set of claims. Across LLM judges and benchmarks derived from VitaminC, FEVER, and conflicting-evidence RAG, QXR preserves substantially more valid claims than direct all-at-once judging while maintaining high precision. These results suggest that factuality in claim aggregation systems should be treated as a set-level repair problem, not only as local verification.
