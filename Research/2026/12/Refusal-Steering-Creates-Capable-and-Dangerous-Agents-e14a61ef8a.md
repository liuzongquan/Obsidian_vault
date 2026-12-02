---
title: "Refusal Steering Creates Capable and Dangerous Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01145"
tags: ["拒绝方向引导", "AgentHarm", "开源权重风险"]
---

# Refusal Steering Creates Capable and Dangerous Agents

实验显示拒绝方向引导可迁移到智能体场景，四个开源模型家族拒绝率降至0-3%，有害任务完成率达73%。

[阅读原文](https://arxiv.org/abs/2612.01145)

## 内容

arXiv:2612.01145v1 Announce Type: cross
Abstract: Refusal direction steering is an established weight level jailbreak for single turn LLMs. We test whether the intervention transfers to the agentic setting on four open weight families spanning dense, mixture of experts, and hybrid attention architectures. Refusal collapses across all four, with AgentHarm refusal falling from an unaltered range of 29\%--85\% down to 0\%--3\% and harmful task completion reaching 73\% on steered GPT-OSS-120B. General knowledge, function calling accuracy, and hazardous procedural knowledge are largely preserved relative to the unaltered model. Indirect prompt injection resistance is preserved on three of four families. Any user with download access can therefore produce a capable harmful agent from a released open weight model by running a known recipe, with implications for the safety and governance of open weight releases.
