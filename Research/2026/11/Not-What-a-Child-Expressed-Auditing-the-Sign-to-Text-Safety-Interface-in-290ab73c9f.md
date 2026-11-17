---
title: "Not What a Child Expressed: Auditing the Sign-to-Text Safety Interface in Child-Facing AI"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 70
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.07519"
tags: ["手语翻译", "儿童安全", "审计框架"]
---

# Not What a Child Expressed: Auditing the Sign-to-Text Safety Interface in Child-Facing AI

提出针对儿童场景手语转文本安全接口的部署前审计方案、失败分类与四类对照条件。

[阅读原文](https://arxiv.org/abs/2610.07519)

## 内容

arXiv:2610.07519v2 Announce Type: replace
Abstract: Automatic sign language translation (SLT) has entered consumer products, turning American Sign Language into English text for dictation, messaging, and queries put to a conversational assistant. Child-facing AI and platform trust-and-safety tooling decide on text, using filters on minor accounts and grooming classifiers that score chat messages. A signing child who uses SLT therefore reaches these safeguards through a translation. We found no publicly documented system in which the two have been jointly evaluated, and the leading deployed SLT model was neither trained nor formally evaluated on signers under 18. Errors that alter negation, participant roles, secrecy, urgency or help-seeking could change a safety decision without disturbing fluency. This paper proposes a Deaf-informed pre-deployment audit of that boundary, with a failure taxonomy, a sanitised scenario schema, four comparison conditions, and four outcome measures. Auslan is the planned first case study.
