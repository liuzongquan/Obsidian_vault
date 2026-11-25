---
title: "Bathys: Advancing Deep Search Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 86
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32660"
tags: ["Bathys", "深度搜索", "BrowseComp"]
---

# Bathys: Advancing Deep Search Agents

提出Bathys 9B/27B深度搜索智能体，结合SFT、KTO与CM-GSPO，BrowseComp分别达66.51%和80.49%。

[阅读原文](https://arxiv.org/abs/2611.32660)

## 内容

arXiv:2611.32660v1 Announce Type: cross
Abstract: Deep search is a critical capability for agents tackling complex, open-ended tasks, where solving a problem requires iterative information gathering, query reformulation, and evidence-based verification rather than a single retrieval step. To address these requirements, we present Bathys 9B and 27B deep search agents built around a training framework that spans verifiable question synthesis, post-training, and online reinforcement learning (RL) under context compression. Our high-quality data construction ensures both search depth and reliability: each clue is reformulated as an indirect reference requiring independent retrieval, and retained evidence chains enable verification that the clues jointly determine a unique answer. Curated trajectories underpin a pipeline of supervised fine-tuning (SFT), Kahneman-Tversky Optimization (KTO), and Compaction-Managed Group Sequence Policy Optimization (CM-GSPO): SFT provides a stable foundation for tool use over long horizons and query reformulation; KTO uses binary feedback on trajectories to improve the selection of answers grounded in evidence; CM-GSPO optimizes execution sub-trajectories with length-normalized likelihood ratios on the recorded rollout contexts and reweights sub-trajectory advantages to correct the extra weighting introduced by independently averaging sub-trajectory losses. Bathys 9B and 27B attain 66.51% and 80.49% on BrowseComp, respectively, under an evaluation protocol with trajectory self-verification and conditional retries.
