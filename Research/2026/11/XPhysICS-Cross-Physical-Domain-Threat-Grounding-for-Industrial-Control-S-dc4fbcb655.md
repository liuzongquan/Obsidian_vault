---
title: "XPhysICS: Cross-Physical-Domain Threat Grounding for Industrial Control Systems Security"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.30805"
tags: ["ICS安全", "威胁建模", "跨域迁移"]
---

# XPhysICS: Cross-Physical-Domain Threat Grounding for Industrial Control Systems Security

提出XPhysICS方法，将已记录的工控网络物理威胁抽象为带溯源的结构化表示并映射到目标系统，研究83个威胁抽象的跨域适用性。

[阅读原文](https://arxiv.org/abs/2609.30805)

## 内容

arXiv:2609.30805v3 Announce Type: replace-cross
Abstract: Industrial control system (ICS) attacks are often documented in plant-specific terms, although their underlying physical effects may transfer across systems. Determining such transferability requires more than matching component names or semantic roles.
We present XPhysICS, a methodology for grounding documented cyber--physical threats onto target systems. XPhysICS transforms source evidence into provenance-linked threat abstractions capturing manipulated roles, physical consequences, and expected observations. Given fixed abstractions and machine-readable target contracts, deterministic checks assess grounding eligibility and produce validation slices for downstream evaluation.
We study 83 threat abstractions across continuous-process and manufacturing sources. The continuous-process evaluation examines 78 abstractions against water-treatment, water-distribution, hydropower, and chemical-process targets. Candidate coverage is compared with literal-name and role-only baselines on a pinned snapshot, while a bounded assignment audit examines agreement across three judgment streams. Selected cases undergo controlled simulator-signal perturbations, and downstream compatibility is evaluated using multiple analysis styles, including upstream GeCo. A bounded realizability study further examines three objectives on one target using a paper-derived search reproduction.
The results highlight the importance of explicit target constraints and traceable evidence when assessing cross-domain threat grounding, while distinguishing candidate coverage, grounding acceptance, and downstream validation.
