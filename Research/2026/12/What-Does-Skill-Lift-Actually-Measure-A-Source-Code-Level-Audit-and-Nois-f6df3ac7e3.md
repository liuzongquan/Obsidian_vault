---
title: "What Does Skill Lift Actually Measure? A Source-Code-Level Audit and Noise-Aware Reanalysis of SkillsBench"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33943"
tags: ["SkillsBench", "技能增益", "审计"]
---

# What Does Skill Lift Actually Measure? A Source-Code-Level Audit and Noise-Aware Reanalysis of SkillsBench

源码级审计SkillsBench，剔除评分依赖问题后技能平均增益从17.6降至15.3个百分点。

[阅读原文](https://arxiv.org/abs/2611.33943)

## 内容

arXiv:2611.33943v2 Announce Type: replace
Abstract: Agent skills are directories of instructions, reference materials, and scripts loaded on demand by coding agents. SkillsBench reports that human-curated skills raise pass rates by 16.6 percentage points (pp) on average while lowering scores on some tasks, prompting recent work to gate or retire skills using per-task gains. We audit SkillsBench at the source-code level and reanalyze 8,769 public trials across 1,531 paired "(configuration, task)" cells, scoring unscored timeout trials as failures (0). Two controlled-verified grader dependencies and one source-identified operational-definition gap account for 17% of the summed lift, averaging 68.4 pp; excluding them reduces the mean lift from 17.6 to 15.3 pp. Four tasks also retain placeholder skill directories, and OpenHands injects 48 built-in skills in 155 of 184 audited with-skill trajectories. Across the 83 observable tasks, overall gains are genuine (30 tasks are significantly positive at 10% FDR) and no task shows a significant loss. Although apparent-loss cells remain negative on held-out trials (-6.9 pp, 95% CI [-12.9, -0.7]) -- indicating that real negative effects exist -- 60% of cells have zero baseline where loss is impossible, and at most three trials per condition only detect per-task losses beyond roughly 24-30 pp, so raw loss counts cannot identify harmed tasks. Finally, baseline-conditioned gates appear to gain 1.7-2.8 pp in offline replay, yet still gain 3.5-6.1 pp after permuting condition labels, and yield no significant improvement on held-out trials (all upper bounds < 1 pp). We release our audit ledger, normalized tables, prompt patches, and reanalysis scripts.
