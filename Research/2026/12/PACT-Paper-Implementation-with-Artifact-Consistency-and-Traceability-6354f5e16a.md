---
title: "PACT: Paper Implementation with Artifact Consistency and Traceability"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39686"
tags: ["PACT", "论文复现", "多Agent"]
---

# PACT: Paper Implementation with Artifact Consistency and Traceability

提出多智能体框架PACT，用实现溯源图与图引导审查保证论文复现的一致性。

[阅读原文](https://arxiv.org/abs/2611.39686)

## 内容

arXiv:2611.39686v1 Announce Type: new
Abstract: Agentic systems increasingly automate stages of AI research, from literature review and idea generation to experiment design and manuscript writing. A critical step in this workflow is paper implementation, which turns a research design produced by earlier stages into a deployable, experimentally grounded code repository. However, this long-horizon step receives little immediate feedback: experimental outcomes arrive late and often without reference values, allowing silent drift from the paper's requirements to accumulate undetected. We introduce PACT, a multi-agent framework for traceable and consistent long-horizon paper implementation. Specifically, an Implementation Traceability Graph links paper specifications, stage artifacts, code, runs, and result claims into a unified graph, while Graph-Guided Review reviews each stage's artifacts and checks their consistency with adjacent stages to intercept defects where they arise. Experiments across open-weight backbones show that PACT generally outperforms both published multi-agent systems and same-backbone single-agent baselines while turning silent deviations into checkable, routable defects.
