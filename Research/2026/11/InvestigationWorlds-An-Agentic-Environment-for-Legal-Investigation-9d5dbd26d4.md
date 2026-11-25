---
title: "InvestigationWorlds: An Agentic Environment for Legal Investigation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.04129"
tags: ["InvestigationWorlds", "法律调查", "智能体环境"]
---

# InvestigationWorlds: An Agentic Environment for Legal Investigation

提出基于美国联邦法院简易判决案件的法律调查智能体环境，发现智能体常坚持错误假设。

[阅读原文](https://arxiv.org/abs/2610.04129)

## 内容

arXiv:2610.04129v2 Announce Type: replace
Abstract: We introduce InvestigationWorlds, an agentic environment for legal investigation. We build on an underused artifact of U.S. civil litigation: the summary judgment motion. This motion relies upon a record composed of real evidence exhibits, and results in a court-adopted hypothesis that is treated as ground truth for the purposes of deciding the motion. Each environment is built from a real U.S. Federal Court case retrieved from Public Access to Court Electronic Records (PACER) and augmented by an attorney-validated generation pipeline that synthesizes role-tagged documents around the original record. The resulting corpus admits multiple coherent factual readings, only one of which matches the court-adopted hypothesis. Evaluating on 100 cases, we find agents often commit to incorrect hypotheses despite retrieving relevant evidence, struggling to distinguish the court-adopted hypothesis from alternative hypotheses.
