---
title: "Selective-Rerouter: A Rerouting Strategy for Hypothetical Post-Disaster Urban Scenarios with a Thin-Boundary Co-Simulator"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 70
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.18056"
tags: ["Selective-Rerouter", "路径改道", "DTN仿真"]
---

# Selective-Rerouter: A Rerouting Strategy for Hypothetical Post-Disaster Urban Scenarios with a Thin-Boundary Co-Simulator

提出灾后分区城市场景的延迟绑定改道策略，结合占用与车速检测瓶颈，并用SUMO联合仿真验证行程时间收益。

[阅读原文](https://arxiv.org/abs/2608.18056)

## 内容

arXiv:2608.18056v2 Announce Type: replace
Abstract: Hypothetical post-disaster urban environments may be partitioned into disjoint delay-tolerant-network (DTN) subregions under a thin-boundary information-isolation constraint, which severely limits cross-zone message delivery and makes centralized rerouting impractical. To address this, we propose Selective-Rerouter, a delayed-binding anonymous rerouting strategy for such partitioned environments. The scheme jointly exploits road occupancy and traffic speed for bottleneck detection, adaptively enlarges its upstream intervention window with congestion severity to include vehicles imminently approaching bottlenecks, and evaluates paths via horizon-aware fusion of live measurements and short-term forecasts, where only the prediction head of LSTAN-GERPE is fine-tuned with a path-ranking loss to preserve travel-time ordering, while a driver-aware scaling factor adjusts forecasts without altering live observations. Vehicles reroute only upon bottleneck encounters and keep K candidate routes. To assess performance under information isolation, we build a SUMO-based co-simulator coupling Selective-Rerouter on the intact side with a fixed DTN-UAV Forwarder inside each damaged corner. The forwarder consumes only scalar cost-announcements, performs no path-cost computation, and resolves civilian identities solely after bundles reach gateway buffers, thus acting as a testbed component rather than a novel DTN routing algorithm. Evaluations include standalone validation over undamaged districts, corner-level verification of cost-announcement-compliant bundle handoff, and four-corner tests that replace only the intact-side rerouting policy. Results show that hybrid live-forecast costing yields dominant travel-time gains. All experiments use discrete SUMO runs based on real-world urban road topology with artificially injected network partition damage, with no physical prototype.
