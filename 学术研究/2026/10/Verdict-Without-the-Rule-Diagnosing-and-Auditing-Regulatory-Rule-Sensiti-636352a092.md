---
title: "Verdict Without the Rule: Diagnosing and Auditing Regulatory Rule Sensitivity in LLM Compliance Systems"
source: "arXiv Papers(cs.AI)"
category: "学术研究"
score: 77
published: "2026-10-10T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12313"
tags: ["合规系统", "规则敏感度", "LLM审计"]
---

# Verdict Without the Rule: Diagnosing and Auditing Regulatory Rule Sensitivity in LLM Compliance Systems

审计LLM合规系统发现判定常对监管规则扰动不敏感，专用guard模型规则敏感度与准确率最低。

[阅读原文](https://arxiv.org/abs/2610.12313)

## 内容

arXiv:2610.12313v1 Announce Type: new
Abstract: Large language model compliance systems are deployed on the assumption that a verdict depends on the regulatory rule it is given. We test this directly across five models and 20 regulatory and platform-policy domains: delete, swap, or negate the governing rule while holding the case fixed, and check whether the verdict changes (OCS) or the model's internal representation of compliance shifts at all (ICS-delta). Neither moves much: models' verdicts are often invariant to substantial perturbations of the supplied rule, and the guard model, evaluated here under a custom-rule adaptation of its native taxonomy, is the least rule-sensitive and least accurate of the five, barely above chance (51%, versus 90-92% for general-purpose models). This reflects easy cases more than blanket neglect: on cases where deleting the rule changes a previously correct model prediction, models do track it closely. Neither better prompting nor direct intervention on the model's internal representations closes this gap. Accuracy alone does not establish that a compliance verdict is grounded in the supplied rule.
