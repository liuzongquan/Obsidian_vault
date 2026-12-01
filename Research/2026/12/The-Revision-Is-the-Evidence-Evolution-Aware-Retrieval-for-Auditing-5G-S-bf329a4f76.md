---
title: "The Revision Is the Evidence: Evolution-Aware Retrieval for Auditing 5G Security Standards"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39386"
tags: ["3GPP", "检索审计", "5G安全"]
---

# The Revision Is the Evidence: Evolution-Aware Retrieval for Auditing 5G Security Standards

将3GPP变更请求组织为双时相演化图，提出SpecGuard按查询日期快照检索审计，结构精确匹配从0.672升至0.752。

[阅读原文](https://arxiv.org/abs/2611.39386)

## 内容

arXiv:2611.39386v1 Announce Type: cross
Abstract: Standards are versioned corpora: every change to a 3GPP specification is a public Change Request stating what changed, why, and which clauses it touches. An audit asks which clause version holds at a date, what a revision touched, and which text supports each claim; document retrieval cannot tell superseded from current versions. We treat the revision history as the evidence. 3GPP-EvoCorp organizes 198,553 parsed Change Requests, 26,932 of them security-relevant, into an audited bitemporal Protocol Evolutionary Graph with 351K nodes and 1.04M typed edges, with three expert-checked benchmarks. SpecGuard retrieves, classifies and traverses the graph under a snapshot frozen at the query date and writes audits in which every claim cites a Change Request or clause version and rules stated as in force are checked against the version current then. Across 39 configurations and four backbones under chronological splits, it lifts structural exact match from 0.672 to 0.752 and cuts unsupported claims from 9.4 to 6.2 percent against the strongest baseline, and most of this gain transfers to other retrievers through the revision-chain organisation. In a retrospective, anchor-consistent check on CREEK's public sets it recovers 12 and explains 11 of 14 weaknesses confirmed in commercial networks.
