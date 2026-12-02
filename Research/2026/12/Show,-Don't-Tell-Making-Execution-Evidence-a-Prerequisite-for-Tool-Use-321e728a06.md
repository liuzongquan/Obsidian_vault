---
title: "Show, Don't Tell: Making Execution Evidence a Prerequisite for Tool Use"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01175"
tags: ["WITNESS", "工具调用安全", "副本执行"]
---

# Show, Don't Tell: Making Execution Evidence a Prerequisite for Tool Use

提出WITNESS在隔离副本上预执行工具调用并仅提交安全动作，在多个智能体基准上消除描述型防御残留危害。

[阅读原文](https://arxiv.org/abs/2612.01175)

## 内容

arXiv:2612.01175v1 Announce Type: cross
Abstract: As language-model agents act in the world, safety depends on facts about the backend that the agent cannot see. Tool protocols supply those facts as prose: whether retries deduplicate, whether a call only previews, or whether a failed batch rolls back. That prose is unverified, and the actions it governs cannot be undone. What can a safeguard do when it is wrong? Any guard reading only the description faces an information limit and cannot tell a safe retry backend from one that double-charges. Handing the agent the true execution outcome as text also fails when harm occurs on the first call. Evidence must gate the commit: WITNESS runs the proposed call on an isolated replica and commits only actions admissible under every surviving backend. Across ten models on AgentDojo, AppWorld, GitLab, and Stripe's test API, eleven description-based defenses each leave at least a third of harm on some property; replica-gated commitment leaves none, at unchanged completion.
