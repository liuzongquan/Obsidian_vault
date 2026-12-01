---
title: "TeleMedBench: Evaluating Clinical Agents in Interactive Online Consultations"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38796"
tags: ["TeleMedBench", "临床Agent", "在线问诊"]
---

# TeleMedBench: Evaluating Clinical Agents in Interactive Online Consultations

提出TeleMedBench多轮工具调用基准，含996个在线问诊案例，最佳多模态配置总通过率仅23.4%。

[阅读原文](https://arxiv.org/abs/2611.38796)

## 内容

arXiv:2611.38796v1 Announce Type: new
Abstract: Online medical consultations require clinical agents to gather evidence, address patient concerns, and coordinate care across multiple turns. We introduce TeleMedBench, a multi-turn, tool-use benchmark evaluating these capabilities across 996 cases: a public split of 579 cases from NEJM and BMJ case reports and MedEdPORTAL teaching materials (to be publicly released), and a private split of 417 de-identified real-world Chinese teleconsultations. Each case includes a structured patient script combining source-grounded clinical facts, a speaker profile, consultation context, supporting materials, and an explicit patient agenda -- extracted from real consultations, adapted from matched private consultations for case-report scenarios, or derived from MedEdPORTAL role-play guidelines. A patient simulator responds and expresses concerns based on this script, while a doctor agent gathers evidence through dialogue and interacts with an environment supporting information retrieval, structured assessment, and persistent management of orders, referrals, and follow-up plans. We benchmark 12 model families on the public split under text-only and multimodal settings, evaluating Clinical Decisions, Consultation Quality, and Tool Use independently, with Overall success requiring all three to pass. Results reveal a wide gap between clinical competence and end-to-end reliability: even the top configuration in our main public-split comparison achieves only a 23.4% Overall pass rate under multimodal input (22.4% text-only), as models strong on Clinical Decisions frequently falter on Tool Use. At the model level, more extensive questioning correlates with both higher Clinical Decisions pass rates and more moderately misleading or potentially harmful statements, showing that reliable clinical agents must jointly achieve sound care planning, accurate communication, and dependable execution.
