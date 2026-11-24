---
title: "SocialMemBench: Are AI Memory Systems Ready for Social Group Settings?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.17789"
tags: ["社交记忆", "Mem0", "群体对话"]
---

# SocialMemBench: Are AI Memory Systems Ready for Social Group Settings?

SocialMemBench评测社交群体记忆，Mem0等框架得分0.12-0.18，低于全上下文0.370。

[阅读原文](https://arxiv.org/abs/2605.17789)

## 内容

arXiv:2605.17789v2 Announce Type: replace-cross
Abstract: Memory systems for AI assistants were built for single-user dialogue, a design mismatched to multi-party social group settings. This matters for the social assistants being built today: group-acting agents in chat platforms, and proactive personal assistants whose model of a user must include their social context. Existing memory benchmarks evaluate dyadic or workplace dialogue; none targets social groups, where memory must anchor facts in shared history rather than professional roles, separate group norms from individual exceptions, and attribute correctly even after a member leaves.
We introduce SocialMemBench, a benchmark of human-verified synthetic social group networks across five archetypes and three size tiers (4-30 members), with 430 personas and 1,031 QA pairs across nine question categories. Our evaluation exposes five failure modes, framed as testable hypotheses, and we provide evidence on two through the research probes Subject-Mem and SMG.
Our results support three connected takeaways. First, social-group memory must preserve distinctions that ordinary fact recall misses, such as who dissented from a decision and what one member knows about another. Second, across 43 networks the four evaluated frameworks (Mem0, LangMem, Graphiti, Cognee) score 0.12-0.18, well below uncompressed retrieval (0.346) and full context (0.370) with the same answerer, and changing the answerer or retrieval budget does not close the gap. Third, explicitly representing social information mitigates specific failure modes but leaves others open: Subject-Mem targets single-stream conflation, lifting attribution from 0.25-0.46 to 0.78, and SMG targets norm-individual conflation, lifting group-decision accuracy to 0.70, while the other three modes remain open. We release the dataset, the evaluation pipeline with both research probes, and the audit viewer as a testbed for social-memory research.
