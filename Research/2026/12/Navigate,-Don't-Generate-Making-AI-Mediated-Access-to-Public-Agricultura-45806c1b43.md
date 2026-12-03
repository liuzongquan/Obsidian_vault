---
title: "Navigate, Don't Generate: Making AI Mediated Access to Public Agricultural Data Citizen-Auditable"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 67
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03395"
tags: ["农业知识图谱", "LLM Agent", "数据溯源"]
---

# Navigate, Don't Generate: Making AI Mediated Access to Public Agricultural Data Citizen-Auditable

以导航而非生成范式让LLM Agent构建印度农业知识图谱，14478实体关系均经来源校验。

[阅读原文](https://arxiv.org/abs/2612.03395)

## 内容

arXiv:2612.03395v1 Announce Type: new
Abstract: Agricultural decisions such as variety selection, fertilizer dosing, and scheme eligibility directly affect farmers' yields and livelihoods. Farmers increasingly turn to LLM-based assistants for these high-stakes decisions. However, these systems are stochastic, prone to hallucinations, and provide no claim-level provenance for their outputs. Retrieval augmentation grounds answers in documents but does not enforce structured constraints on eligibility, location, or source validity. We present India-Agri-KG, a nationwide knowledge-graph construction system based on the Navigate, Don't Generate paradigm. Ontology-guided LLM agents navigate heterogeneous government portals, APIs, and PDFs and propose candidate triples. A deterministic verification layer then checks each candidate for source registration, schema conformance, referential integrity, location anchoring, and provenance before permitting graph mutation. Applying the system across 784 Indian districts, the resulting graph contains 14,478 entities and 38,590 relations spanning 26 agricultural subdomains. An audit of 23,987 factual relations found that all resolve to a registered source; 31.5% carry explicit edge-level source metadata, while 2.6% also include an edge-level access date. The resulting knowledge substrate provides a reusable, source-linked foundation for downstream AI systems, while maintaining an explicit authority boundary in which LLMs propose knowledge but deterministic verification controls what becomes persistent graph state.
