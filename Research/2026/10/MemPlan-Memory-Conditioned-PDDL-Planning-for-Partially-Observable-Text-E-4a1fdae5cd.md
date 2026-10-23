---
title: "MemPlan: Memory-Conditioned PDDL Planning for Partially Observable Text Environments"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.30379"
tags: ["MemPlan", "PDDL", "记忆规划"]
---

# MemPlan: Memory-Conditioned PDDL Planning for Partially Observable Text Environments

提出记忆条件PDDL规划框架，用正负记忆引导候选假设并排除已否证假设，在TextWorld等环境提升完成率并降低token成本。

[阅读原文](https://arxiv.org/abs/2610.30379)

## 内容

arXiv:2610.30379v1 Announce Type: cross
Abstract: LLM agents are flexible in language interaction, but using them as long-horizon planners is costly and prone to hallucinated or invalid actions. This paper targets a different role for LLMs: constrained bridges between language and symbolic planning. We propose MemPlan, a memory-conditioned PDDL planning framework for partially observable interactive text environments. MemPlan keeps the PDDL domain fixed and reconstructs the PDDL problem at each step from parsed observations, candidate hypotheses, and interaction memory. Positive graph memory assigns relevance-based action costs to candidate hypotheses for missing objects, locations, or conditions, guiding the planner toward more plausible checks. Negative memory records execution-refuted assumptions and compiles them into exclusion constraints, preventing repeated attempts at candidates already contradicted by feedback. A unified schema-conditioned language--symbol interface, trained offline with supervised fine-tuning, connects text environments to the planning loop through observation-to-fact parsing and symbolic-action-to-command grounding. Experiments on TextWorld, ALFWorld, and Robotouille show that MemPlan improves task completion and step efficiency over language-only and PDDL-aware baselines, while substantially reducing online token cost compared with LLM-planning baselines such as ReAct. The same fine-tuned interface is also reused across TextWorld task types without task-specific fine-tuning. Our code and data are available at: https://github.com/tewiSong/MemPlan.
