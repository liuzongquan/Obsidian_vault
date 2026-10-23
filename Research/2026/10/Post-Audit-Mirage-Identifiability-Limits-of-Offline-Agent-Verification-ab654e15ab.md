---
title: "Post-Audit Mirage: Identifiability Limits of Offline Agent Verification"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31130"
tags: ["离线审计", "智能体验证", "可识别性"]
---

# Post-Audit Mirage: Identifiability Limits of Offline Agent Verification

提出“审计后幻象”，证明离线验证器可见证据相同的安全与有害生命周期无法区分。

[阅读原文](https://arxiv.org/abs/2610.31130)

## 内容

arXiv:2610.31130v1 Announce Type: new
Abstract: Offline tests can fail to reveal whether an agent update will remain safe after deployment. We operationalize this post-audit mirage using matched safe and harmful lifecycles that expose identical verifier-visible evidence while an isolated scorer records opposite deployment truth. Our theorem applies standard observational-equivalence and indistinguishability ideas to this executable audit boundary and states the resulting error-abstention tradeoff. The Post-Audit Mirage benchmark makes that boundary executable across authorization, scheduling, and shared-capacity environments. IdentifiedRangeMonitor uses fresh group-labelled harm outcomes to return deploy, hold, cannot determine, or unsupported. Experiments show that monitoring can recover the missing distinction in favorable settings but may remain undecided for rare groups, small effects, or missing observations. Verifier-agent evaluation must therefore test both calculation validity and whether the available evidence supports the deployment decision.
