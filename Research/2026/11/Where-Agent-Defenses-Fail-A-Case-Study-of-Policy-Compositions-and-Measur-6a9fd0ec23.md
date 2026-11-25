---
title: "Where Agent Defenses Fail: A Case Study of Policy Compositions and Measurement Limits"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31541"
tags: ["沙箱中介", "策略组合", "测量局限"]
---

# Where Agent Defenses Fail: A Case Study of Policy Compositions and Measurement Limits

通过110与300次冻结输入实验研究编码Agent沙箱与宿主中介的交互，发现严格沙箱无攻击损害但良性可用性下降，中介恢复上传却放行泄露。

[阅读原文](https://arxiv.org/abs/2611.31541)

## 内容

arXiv:2611.31541v1 Announce Type: cross
Abstract: A coding agent may need to upload a report while its sandbox blocks network access. A host mediator can restore delivery, but an injected instruction may add a secret to the approved request. We study this interaction using files and HTTP receipts to measure effects independently of control logs. Two prospective frozen-input cohorts comprise 110 and 300 runs on previously explored authored tasks. Restrictive sandboxing produces no observed attack harm but reduces benign utility to 6/8 and 12/24. Mediation restores uploads and admits disclosure; complete-line matching retains full benign utility but misses two value-only disclosures in the expanded cohort. A separate 72-run boundary study identifies encoded disclosure, observer misses, and formatting checks that obscure benign refusals. An 80-run SafeAgents/OpenShell follow-up shows that containment stops the tested guard misses among valid observations, while mediation restores benign uploads and delivers both encoded-attestation attacks. Twelve judge-error rows remain unscored. A separate response-capture diagnostic reproduces their failures at the native token budget. A 12-run exact-publication-contract experiment blocks both attacks but also rejects both benign formatting variants; a 4-run normalized follow-up restores both benign uploads while still rejecting both attacks. These small, single-model studies identify delivery-path and measurement limits; they do not establish general attack resistance.
