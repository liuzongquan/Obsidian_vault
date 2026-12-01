---
title: "Access Control for Agentic AI: From Permissions to Effects"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40914"
tags: ["智能体访问控制", "AGAC", "授权"]
---

# Access Control for Agentic AI: From Permissions to Effects

提出面向智能体AI的AGAC访问控制模型，以任务范围的效果授权替代工具权限列表。

[阅读原文](https://arxiv.org/abs/2611.40914)

## 内容

arXiv:2611.40914v1 Announce Type: new
Abstract: AI agents do not merely request access; they choose what to request. An agent's plan, not its user, determines the accesses, disclosures, and external effects for which authority is needed, and that plan is revised as the task unfolds. Sixty years of access-control design, from access matrices to RBAC, ABAC, usage control, and zero trust, presupposes that the set of protected requests is fixed by code the principal trusts. Agentic AI breaks this presupposition. We reconstruct the lineage of the field and identify seven fractures along which agents break the grammar of authorization: self-authored execution paths, effectful delegation, context that informs decisions without carrying authority, translation loss across system boundaries, stateful and revocable authority, and a substrate that no longer serves humans alone: the web is being standardized for human-agent-robot use, from browser-level tools and inter-agent protocols to robots whose requests resolve to physical effects. We then propose AGAC, an agentic access-control model built around five control planes--grant, plan, delegation, flow, and state--in which authority is a task-scoped set of effects rather than a list of tool permissions. We state five results: delegation only attenuates, data cannot widen authority, mediation over effect contracts is sound, atomic reservations preserve shared limits under concurrency, and label-preserving composition loses no restriction across enforcement points. We map more than forty recent systems onto the model, derive ten design principles, present a reference architecture spanning on-device agents and inter-agent protocols, and define metrics and a benchmark design. The central claim is that authorization, not model alignment, is the control plane for agentic AI: it is the layer that can hold generated behavior inside human and organizational authority.
