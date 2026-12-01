---
title: "Behavioral Skill Reconstruction: Cloning Hidden Functionality from LLM Agent Skills with SkillClone"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.04192"
tags: ["SkillClone", "技能克隆", "黑盒攻击"]
---

# Behavioral Skill Reconstruction: Cloning Hidden Functionality from LLM Agent Skills with SkillClone

提出黑盒攻击SkillClone，仅通过合法请求交互即可重建闭源Agent技能功能，30个技能中21个被有效还原。

[阅读原文](https://arxiv.org/abs/2608.04192)

## 内容

arXiv:2608.04192v3 Announce Type: replace-cross
Abstract: Closed-source agent skills encode proprietary instructions, scripts, constants, and data that providers expose as services while keeping the underlying packages hidden. Prior work focuses on prompt-injection attacks that directly disclose these artifacts, and existing defenses aim to block such leakage. File secrecy, however, does not stop users from recovering the underlying functionality through ordinary use. We study behavioral skill reconstruction, in which an attacker submits valid task requests and uses the observed responses to build a functional clone of a hidden skill. We introduce SkillClone, a black-box attack that forms an interface hypothesis from a skill's public advertisement, issues structured benign probes, synthesizes an executable clone, and iteratively repairs it through differential validation against the victim. Across 30 skills spanning rules, tables, procedures, and algorithms, SkillClone recovers 19 of 21 mined skills above a trivial baseline on the strongest victims and reconstructs several procedures exactly, with disagreement-guided re-querying closing coverage gaps left by single-round synthesis. Because SkillClone relies solely on legitimate interactions, disclosure filters, query-pattern detection, per-client query budgets, and advertisement minimization offer limited protection. Keeping skill files secret does not keep their functionality secret; defenses must also limit what accumulates through ordinary use.
