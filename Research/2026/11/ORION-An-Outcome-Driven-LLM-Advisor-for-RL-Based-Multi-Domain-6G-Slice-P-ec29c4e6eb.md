---
title: "ORION: An Outcome-Driven LLM Advisor for RL-Based Multi-Domain 6G Slice Placement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.41563"
tags: ["6G切片", "多智能体RL", "LLM编排"]
---

# ORION: An Outcome-Driven LLM Advisor for RL-Based Multi-Domain 6G Slice Placement

提出ORION分层编排器，两个LLM Agent生成放置方案并加入部署可行性情景记忆，接纳率提升4.6至11.5个百分点。

[阅读原文](https://arxiv.org/abs/2610.41563)

## 内容

arXiv:2610.41563v1 Announce Type: cross
Abstract: Deploying 6G network slices across administrative domains requires an online decision for each arriving request: which domain hosts each virtual network function, how traffic crosses domain boundaries, and whether the slice is admitted. This joint decision problem is NP-hard under continuous arrivals. Experiments on a parametrized family of multi-domain topologies show that no fixed planning strategy dominates across all regimes: the performance ranking reverses between topology classes, and feasible placements exist for most rejected requests but remain undiscovered. These findings identify the plan layer as the decisive performance lever. We introduce ORION, a hierarchical orchestrator in which two LLM agents translate service intents into structured requests and generate abstract placement plans. A cooperative multi-agent RL coordinator selects the cross-domain partition, treating the plan as a persistent soft prior, while per-domain agents place the functions. ORION main contribution lies at the plan layer: an outcome-driven episodic memory that records, for each completed attempt, the network-condition profile, the proposed plan, and its verified feasibility outcome. The memory feeds verified successes and labelled failures back to the planner, thereby closing the adaptation loop using deployment feasibility rather than a scalar reward assigned to the planner's own proposals. To isolate the effect of the plan quality, we evaluate the planner on held-out topology families while keeping the downstream selection and execution mechanisms fixed. Under this controlled setting, the proposed memory improves admission by $4.6$--$11.5$ percentage points over the same planner without memory, while importance-based retention accounts for most of the improvement over a first-in-first-out store.
