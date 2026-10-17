---
title: "SkillNEO: Non-Elitist Evolutionary Optimization of Agent Skills"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20926"
tags: ["SkillNEO", "非精英进化", "技能优化"]
---

# SkillNEO: Non-Elitist Evolutionary Optimization of Agent Skills

论文提出 SkillNEO 非精英进化优化 Agent 技能，在 86 项 SkillsBench 任务上把 GPT-5.4 Mini 平均奖励从 49.1% 提至 66.4%。

[阅读原文](https://arxiv.org/abs/2610.20926)

## 内容

arXiv:2610.20926v1 Announce Type: new
Abstract: Agent skills turn procedural knowledge into reusable artifacts, allowing LLM agents to accumulate and refine expertise through experience. Building on this, skill evolution iteratively improves skills using execution feedback. However, improvement may require several interdependent edits, so low-reward versions can still be worth developing. Requiring immediate reward gains can discard useful partial repairs before their benefits emerge. Non-elitist evolution allows new versions to receive further edits despite scoring below earlier ones. For agent skills, this calls for evidence of what to preserve and repair next. We introduce SkillNEO (Non-Elitist Evolutionary Optimization for Agent Skills), which separately selects a version to use and versions to keep improving. Comparing how related versions perform the same task reveals working steps to preserve and remaining failures to fix. It can also revisit and revise earlier versions using later evidence. Across 86 SkillsBench tasks in eight domains, including software engineering and office work, SkillNEO raises GPT-5.4 Mini's average reward from 49.1% to 66.4%, within GPT-5.5 and GPT-5.6 Luna's original-skill range. Mini executes tasks, proposes revisions, and edits skills; final evaluation uses the same task instances. Gains span all eight domains. The same skills improve stronger models without further editing. On the 41 tasks with modified skills, reuse improves Luna by 10.5 percentage points and places GPT-5.5 10.6 points above its published original-skill reference. Execution records show these skills can benefit stronger models even when Mini still fails some task requirements. Search histories also show lower-scoring versions leading to skills ultimately selected for use. Together, these findings show that skill evolution can turn a weaker model's partial progress into reusable procedural knowledge for improving more capable agents.
