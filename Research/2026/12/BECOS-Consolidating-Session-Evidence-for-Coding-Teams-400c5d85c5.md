---
title: "BECOS: Consolidating Session Evidence for Coding Teams"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40983"
tags: ["BECOS", "编码智能体", "会话记忆"]
---

# BECOS: Consolidating Session Evidence for Coding Teams

提出BECOS会话证据整合方法，在多个基准上以更少token提升编码智能体记忆与任务通过率。

[阅读原文](https://arxiv.org/abs/2611.40983)

## 内容

arXiv:2611.40983v1 Announce Type: new
Abstract: Developers inherit each other's code, but not the reasons behind it, which stay in past coding-agent sessions. BECOS (Bidirectional Episodic Consolidated Over Sessions) turns those sessions into claims, such as decisions, requirements and findings, each kept with who stated it, whether it was proposed, adopted or tested, and its source session, and gives a later task a small packet of that evidence. We evaluated BECOS on five benchmarks. Team questions: on a real team's questions whose answers existed only in past sessions, an agent with BECOS was correct in 8 of 9 runs, against none without memory. Where the answer took a long investigation, it used 82% fewer tokens at 70% lower cost. Mobility: over ten sequential coding tasks, the final code passed about 18 of 21 hidden tests with BECOS, against 14 without. RAG in a Trenchcoat: BECOS scored highest of the memory systems compared on all four stated-rule tests, following a rule buried in 24 sessions in 67% of answers against 30%. LoCoMo: with a tenth of the text or less, BECOS beat the whole conversation by 7 to 11 points with one answer model and matched it with another. BEAM: with about 2% of the tokens, BECOS led on all ten abilities under the same prompt, and in 13 of 20 conversations under BEAM's own setup. Keeping each claim's source and status lets a small packet stand in for a long history, most of all where no note, commit or code holds the answer.
