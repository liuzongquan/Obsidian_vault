---
title: "ARC-2: Continuous Compliance Through Delta Management"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 66
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.21811"
tags: ["Delta管理", "持续合规", "EU AI Act"]
---

# ARC-2: Continuous Compliance Through Delta Management

提出Delta管理框架，以区域化基线与分层触发实现自治系统部署后的持续合规监测。

[阅读原文](https://arxiv.org/abs/2611.21811)

## 内容

arXiv:2611.21811v1 Announce Type: cross
Abstract: ARC 1 introduced a three-layer governance architecture for autonomous systems comprising model safety validation, cognitive certification (CRAB), and operational authorization (LEA). However, it did not address how compliance should be maintained after deployment.
This paper introduces Delta Management, a continuous governance framework that measures deviations between a system's current operational state and its certified baseline, defined as a region rather than a fixed point. Compliance is assessed through continuous monitoring instead of static certification.
Four extensions are proposed. First, CRAB evaluation incorporates the worst verified behavioral deviations, with isolated outliers quarantined pending confirmation to prevent unjustified restrictions. Second, a layered trigger taxonomy distinguishes hard safety violations, critical single-dimension failures, correlated multi-system degradation, and risk-weighted composite indicators, each triggering proportionate responses. Third, a graduated safe transition protocol separates withdrawal of operational authorization from physical shutdown, consistent with established safety standards and EU AI Act requirements. Fourth, environmental delta is introduced as a distinct baseline validity condition: environmental drift beyond the certified Operational Design Domain (ODD) triggers recertification or ODD revision rather than automatic authority contraction.
Together, these extensions transform ARC from a deployment-time certification architecture into a continuous framework for monitoring, evaluating, and enforcing compliance throughout the operational lifecycle of autonomous systems. The framework addresses the continuous compliance obligations established by EU AI Act Article 72(2).
