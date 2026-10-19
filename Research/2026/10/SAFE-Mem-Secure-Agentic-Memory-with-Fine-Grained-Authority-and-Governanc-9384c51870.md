---
title: "SAFE-Mem: Secure Agentic Memory with Fine-Grained Authority and Governance-Aware Retrieval"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22959"
tags: ["SAFE-Mem", "智能体记忆", "权限治理"]
---

# SAFE-Mem: Secure Agentic Memory with Fine-Grained Authority and Governance-Aware Retrieval

SAFE-Mem为记忆片段标注种类、权限与范围并做治理感知检索，攻击成功率至少比同类防御低77%，答案准确率最高提升15%。

[阅读原文](https://arxiv.org/abs/2610.22959)

## 内容

arXiv:2610.22959v1 Announce Type: cross
Abstract: Large language model (LLM) agents increasingly rely on persistent memory to support long-term reasoning and personalized interactions. However, information collected from external sources can introduce security risks when untrusted claims (i.e., atomic statements) are later treated as authorized preferences, policies, or permissions. Existing defenses typically rely on content-based filtering or coarse-grained provenance tracking, which either fail to prevent unauthorized memory use or block legitimate information, sacrificing memory utility. To address these limitations, we propose SAFE-Mem, a fine-grained memory governance framework that improves security while preserving legitimate memory use. First, SAFE-Mem annotates each claim with three governance labels (i.e., kind, authority, and scope) to capture its provenance and permitted use. Second, governance-aware retrieval matches query requirements with claim permissions to block unauthorized influence while retaining legitimate information. Third, a governance-enabled memory graph connects source sentences, claims, and entities to support provenance tracking and efficient retrieval. Across four LLM backbones on MPBench and LoCoMo, SAFE-Mem attains the lowest attack success among defenses that retain legitimate memory, at least 77% below the strongest of them, and the highest answer accuracy of all evaluated defenses, improving it by up to 15%. The code is available at https://github.com/LVenum/SAFE-Mem.
