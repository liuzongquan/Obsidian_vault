---
title: "FundingClaw: Automated Grant Proposal Writing Agents System"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.19157"
tags: ["FundingClaw", "基金申请", "多智能体"]
---

# FundingClaw: Automated Grant Proposal Writing Agents System

提出多智能体框架FundingClaw，按资助机构模板自动生成合规基金申请书并支持多源核验。

[阅读原文](https://arxiv.org/abs/2611.19157)

## 内容

arXiv:2611.19157v1 Announce Type: new
Abstract: Grant proposal writing remains a manual, labor-intensive bottleneck: proposals must satisfy rigid, agency-specific templates, and the same intellectual content must be repeatedly re-encoded into incompatible formats across funding organizations. We introduce FundingClaw, a multi-agent framework built on template-driven skill selection, where a Template Parser ingests any agency's specification and selects the appropriate writing skills for each stage, so that one research brief can produce compliant proposals for NSFC, NSF, KAKENHI, or ERC without modifying generation logic. A blueprint-skeleton strategy drafts a structured outline before any prose is written, mitigating the semantic drift that plagues long-form generation. Three sequential stages produce the rationale, research content, and research foundation sections, with multi-source verification of the PI's record and optional PDF-grounded extraction of representative works. Optional human feedback checkpoints and a closed-loop self-review complete the pipeline. Evaluated on ten research topics with an eight-dimension rubric, FundingClaw outperforms the baseline, narrowing the gap with human level for laborious funding proposal. The code will be released upon acceptance.
