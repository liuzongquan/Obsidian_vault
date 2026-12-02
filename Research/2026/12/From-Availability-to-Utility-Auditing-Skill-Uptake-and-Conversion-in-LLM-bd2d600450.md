---
title: "From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01715"
tags: ["技能复用", "智能体评估", "技能转化率"]
---

# From Availability to Utility: Auditing Skill Uptake and Conversion in LLM Agents

审计87个任务上LLM智能体的技能使用，可用技能使通过率从32.2%升至42.0%，但仅44.5%会检查资源。

[阅读原文](https://arxiv.org/abs/2612.01715)

## 内容

arXiv:2612.01715v1 Announce Type: cross
Abstract: Reusable skills extend large language model agents with procedural instructions, code, and task-specific knowledge. Yet availability does not ensure utility. In realistic agent harnesses, an agent must discover a skill, interpret it, and translate its guidance into verifier-compliant actions. Many benchmarks directly provide task-matched skills and leave this uptake process unobserved. We present a controlled audit of clean skill availability across 87 tasks and four model families. Using 348 paired no-skill (NS) and with-skill (WS) model--task outcomes aggregated from 2,088 primary runs, together with 1,044 diagnostic runs, we measure performance, trajectory-level engagement, failure mechanisms, and execution cost.
Making skills available raises the pass rate from 32.2% to 42.0%, with 57 failure-to-pass transitions and 23 regressions, although 77.0% of pairs remain unchanged. Effects vary across models, with gains ranging from 3.4 to 21.8 percentage points and only Claude showing a statistically detectable model-specific improvement. Discovery and conversion both limit utility. Only 44.5% of WS cells inspect the resources, 43.4% read SKILL.md, and 9.2% execute or import provided code. Controls show that neither the hint nor the package helps alone, while an instruction to read the skill adds 18.4 percentage points over the package alone. Among the 39 recoveries after skill reading, documentation-only engagement accounts for 84.6% and shows the strongest observed benefit-to-harm profile. Post-read failures, including 12 regressions, are dominated by semantic errors, incomplete artifacts, and output-contract violations rather than infrastructure failures. Efficiency trade-offs remain model-dependent. Skill availability is therefore not a complete measure of skill utility. Evaluation should trace the path from resource discovery to verifier-accepted execution and report its cost.
