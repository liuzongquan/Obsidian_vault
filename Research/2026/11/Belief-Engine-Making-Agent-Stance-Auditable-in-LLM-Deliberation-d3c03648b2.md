---
title: "Belief Engine: Making Agent Stance Auditable in LLM Deliberation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.15343"
tags: ["Belief Engine", "立场审计", "贝叶斯更新"]
---

# Belief Engine: Making Agent Stance Auditable in LLM Deliberation

提出Belief Engine，以贝叶斯式证据状态和可调证据吸收与先验锚定参数，使LLM智能体立场变化可审计。

[阅读原文](https://arxiv.org/abs/2605.15343)

## 内容

arXiv:2605.15343v2 Announce Type: replace
Abstract: LLM-based AI agents are increasingly used to simulate deliberative social interactions, including negotiation, conflict resolution, and multi-turn opinion exchanges. Simulating human-like opinion change calls for agents that balance existing beliefs with openness to new evidence, while making their responses to that evidence traceable. Current systems often make this difficult: agents may drift from assigned roles, echo an interaction partner, keep a stance despite contrary evidence, or appear to change because the prompt or retrieved context has changed. We introduce the Belief Engine (BE), a framework that uses "belief" in a Bayesian modelling sense, as a maintained evidential state over a proposition that is exposed as a scalar stance. BE extracts structured evidence, stores argument records, and updates the belief state through a Bayesian-inspired stance update in log-odds space with two interpretable controls: evidence uptake u and prior anchoring a. Across multiple LLM models, sweeps of u and a demonstrate stable control over stance dynamics. Higher uptake makes agents more responsive to new evidence, while stronger anchoring preserves the initial stance. On DEBATE, a human deliberation dataset with pre/post opinions, BE is most accurate when participants move in the direction of extracted evidence, showing its strength in evidence-following deliberative contexts. When all participants are evaluated together, gains are more modest because many people remain stable or move for reasons not captured by the extracted evidence stream. BE provides a configurable and auditable belief-update layer for evidence-grounded deliberation, in which LLM agents can be configured as open-minded, anchored, or evidence-sensitive, while their stance trajectories and memory can be audited, compared, and calibrated against human opinion change.
