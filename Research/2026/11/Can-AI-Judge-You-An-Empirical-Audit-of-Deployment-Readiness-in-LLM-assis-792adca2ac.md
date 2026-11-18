---
title: "Can AI Judge You? An Empirical Audit of Deployment Readiness in LLM-assisted Hiring Systems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20140"
tags: ["LLM招聘", "简历筛选", "审计"]
---

# Can AI Judge You? An Empirical Audit of Deployment Readiness in LLM-assisted Hiring Systems

论文用 210 份简历系统审计 LLM 简历筛选，发现评估接口影响判别效果且决策与理由常不一致。

[阅读原文](https://arxiv.org/abs/2611.20140)

## 内容

arXiv:2611.20140v2 Announce Type: replace-cross
Abstract: Delegating resume screening to large language models (LLMs) requires organizations to establish whether they can distinguish candidates by relevant qualifications while allowing only authorized users to change screening rules or approve exceptions. To this end, we develop a system architecture that separates candidate evidence, evaluation, permission controls, and assessment record, and empirically examine two complementary dimensions of its deployment readiness. First, we assess its operational readiness on four LLMs using a controlled experiment on 210 resumes across 14 job roles and six decision interfaces. Second, we assess its compliance readiness by testing how it handles unauthorized user requests and instructions embedded in resumes. We find that operational performance depends on the choice of evaluation interface: scalar scores generally distinguish qualification changes better than simple pass/fail judgments, while comparative judgments are sensitive to presentation order. Explicit permission rules and separation of resume content from instructions reduce unauthorized compliance, to a varying degree of effectiveness across LLMs and usage contexts. Finally, we find that LLM evaluators often diverge between their decisions and offered justifications. Going beyond simply evaluating LLMs for hiring tasks, our framework supports an audit of a fully configured resume evaluation system to enable its deployment decision.
