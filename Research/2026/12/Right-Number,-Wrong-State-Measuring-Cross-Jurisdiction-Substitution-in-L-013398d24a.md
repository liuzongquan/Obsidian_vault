---
title: "Right Number, Wrong State? Measuring Cross-Jurisdiction Substitution in LLM Recall of State Policy"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.09458"
tags: ["州政策召回", "跨辖区替换", "LLM评测"]
---

# Right Number, Wrong State? Measuring Cross-Jurisdiction Substitution in LLM Recall of State Policy

用最小集设计测量LLM州政策召回，发现模型会复现其他州的真实数值而非纯幻觉。

[阅读原文](https://arxiv.org/abs/2610.09458)

## 内容

arXiv:2610.09458v3 Announce Type: replace
Abstract: When an LLM answers a state-specific policy question wrongly, it may be hallucinating, or it may be returning a real value that holds in another state. We test this with a minimal-set design: the question wording is fixed and only the jurisdiction varies, across the 50 U.S. states and the District of Columbia (51 jurisdictions) and three exactly defined Medicaid income-eligibility quantities. Gold values come from an official data book and agree with an independent source in 101 of 102 checked cells. Under a pre-registered protocol, Claude Sonnet 5.5 and GPT-5.6 Sol reproducibly give another state's current value, identical across two independent repeats, for 10 and 25 of 153 items. The count depends on the reference set: crediting any wrong answer that equals another state's value yields 3 to 5 times as many reproducible substitutions as checking every number in the asked state's own records, because many of those answers also equal one of the asked state's own values under another convention or from an earlier year. Claims about cross-jurisdiction error need a complete same-state reference set. We will release the protocol, gold table, and all model outputs.
