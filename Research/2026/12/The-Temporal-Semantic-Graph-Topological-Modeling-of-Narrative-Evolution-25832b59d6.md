---
title: "The Temporal-Semantic Graph: Topological Modeling of Narrative Evolution in Political Discourse"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01877"
tags: ["政治话语", "时序语义图", "拓扑分析"]
---

# The Temporal-Semantic Graph: Topological Modeling of Narrative Evolution in Political Discourse

提出时序语义图框架，用Mapper算法建模政治话语演化，并从参议院推文恢复党派结构。

[阅读原文](https://arxiv.org/abs/2612.01877)

## 内容

arXiv:2612.01877v1 Announce Type: new
Abstract: We introduce the Temporal-Semantic Graph (TSG) framework for modeling political discourse as a topological structure over time. Given a corpus of timestamped messages, the TSG uses the Mapper algorithm from topological data analysis to construct a graph whose nodes are clusters of semantically similar messages within overlapping time intervals and whose edges connect clusters that share messages across adjacent intervals. The resulting graph organizes discourse into connected components that correspond to temporally coherent episodes, supports the induction of a user similarity graph from co-occurrence in semantic space rather than from interaction metadata, and enables cross-corpus event discovery through component matching. We apply the framework to U.S. Senate tweets from the 115th-117th Congresses, enriched with Narrative Policy Framework annotations (setting, characters, moral foundations) produced via a crowdsourcing-grounded LLM pipeline. The induced user communities recover the Senate's partisan structure without any voting or co-sponsorship data. A case study on the Tax Cuts and Jobs Act demonstrates the full analytical reach of the framework: cross-corpus matching identifies the event without manual annotation, the topological structure isolates it as a coherent discourse episode, community decomposition partitions its participants, and narrative annotations reveal how the same legislative event produces divergent moral framings across partisan lines.
