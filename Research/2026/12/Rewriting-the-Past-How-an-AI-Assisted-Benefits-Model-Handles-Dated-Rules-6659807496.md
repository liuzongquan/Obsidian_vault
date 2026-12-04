---
title: "Rewriting the Past: How an AI-Assisted Benefits Model Handles Dated Rules"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04685"
tags: ["PolicyEngine", "SNAP规则", "AI共著提交"]
---

# Rewriting the Past: How an AI-Assisted Benefits Model Handles Dated Rules

追踪PolicyEngine-US中SNAP规则的历史期更新，发现修订过去是常态，错误多来自迟录与绕过日期记录而非智能体改写。

[阅读原文](https://arxiv.org/abs/2612.04685)

## 内容

arXiv:2612.04685v1 Announce Type: cross
Abstract: Benefit rules change on set dates, but hearings, corrections and reviews concern earlier months, so software encoding the rules must still answer correctly for the past. We studied how one open-source policy model, PolicyEngine-US, handled its dated rules for the Supplemental Nutrition Assistance Program (SNAP) during 2026, a year in which 89 of the 101 commits that touched a dated value named an AI tool as co-author. Comparing every dated entry before and after each commit, we find that revising the past is routine. Seventy-two commits changed a period already in effect, new periods were entered a median of 157 days after they took effect, and 29 of 33 fixes repaired entries written earlier the same year. Two commits altered correct entries: one by accident, one by trusting a faulty official table. In a controlled test, an AI coding agent put ten real changes back into PolicyEngine-US from short notices. Across 20 runs it damaged no result or entry for earlier months and made both required corrections to the past. Its three errors concerned fit with the existing code; two were caught only by the maintainers' tests. One formula reads the rules at a fixed date and bypasses the dated record, denying an exemption to adults aged 51 to 54 in months when the law granted it. Wrong answers about the past came from late entries, repeated corrections and code that bypasses the record, not from an agent overwriting history. The study covers one codebase, one program and one year.
