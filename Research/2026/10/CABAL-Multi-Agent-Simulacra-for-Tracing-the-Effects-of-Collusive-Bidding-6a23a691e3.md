---
title: "CABAL: Multi-Agent Simulacra for Tracing the Effects of Collusive Bidding in Peer Review"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2609.05227"
tags: ["CABAL", "评审合谋", "多Agent仿真"]
---

# CABAL: Multi-Agent Simulacra for Tracing the Effects of Collusive Bidding in Peer Review

用LLM Agent仿真会议评审流程，发现合谋投标使目标论文被捕获概率翻倍以上，现有检测器证据有限。

[阅读原文](https://arxiv.org/abs/2609.05227)

## 内容

arXiv:2609.05227v2 Announce Type: replace
Abstract: Recent reports during the AAAI-27 review cycle highlight the risk of reviewers coordinating bids for reciprocal assignment advantage. Prior work treats bidding, reviewer assignment, and review manipulation as separate stages, leaving the lifecycle effects of collusive bidding unclear. Real-world analysis is further constrained by typically unobservable collusive intent and the lack of counterfactuals for the same conference. Motivated by this gap, we introduce \alg, an end-to-end multi-agent simulacra framework for studying reviewer assignment integrity by holding the conference environment fixed and configuring LLM-driven reviewer agents with honest or collusive policies. We further develop an affinity-guided collusive bidding strategy that uses mutual reviewer-paper affinities to construct collusion rings and select target papers, producing expertise-consistent rather than arbitrarily targeted attacks. Controlled experiments show that collusive bidding more than doubles target-paper capture and that assigned colluders score target papers about two points higher than honest co-reviewers, while conference-wide effects remain comparatively modest. Evaluated bid-phase detectors provide only limited evidence of collusion: in a fixed-triplet detector stress test, native positive-bid graphs are confounded by benign affinity, while a Very-High-only diagnostic view enables precise but low-coverage local recovery.
