---
title: "Patching the Protocol: A Taxonomy of Pre-Registration Repairs in LLM-Proposer Experiments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 68
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.04338"
tags: ["预注册", "协议修补", "LLM实验"]
---

# Patching the Protocol: A Taxonomy of Pre-Registration Repairs in LLM-Proposer Experiments

三案例研究LLM提议实验中的预注册协议修补，提出缺陷类型×时机分类法。

[阅读原文](https://arxiv.org/abs/2611.04338)

## 内容

arXiv:2611.04338v1 Announce Type: new
Abstract: Pre-registration is increasingly proposed as a trust mechanism for machine-learning research involving LLM-generated content, but its canonical form assumes a frozen protocol can be executed unchanged. Software-intensive studies violate this assumption: the protocol is partly implemented, and implementations carry defects. We report a three-case study of protocol repairs ("patches") from a program where an LLM proposes executable rules that a programmatic verifier gates, across production scheduling, incentive design, and task assignment. Each protocol required exactly one defect-repair patch: three events in total. None modified a numbered judgment criterion, its threshold, or the scoring rule, and none altered already collected data; two changed pre-registered design parameters before any data were collected, each with a recorded rationale. We propose a two-axis taxonomy of patches (defect class: environmental / feasibility / correctness, x timing: pre-data / post-data), introduce a verifiable non-impact claim for post-data repairs, and distill a nine-item checklist; all nine items were exercised by at least one patch event -- an observation of use, not a validation of sufficiency. The credibility of verifier-bound, LLM-proposer studies depends less on whether patches occur than on whether they are auditable.
