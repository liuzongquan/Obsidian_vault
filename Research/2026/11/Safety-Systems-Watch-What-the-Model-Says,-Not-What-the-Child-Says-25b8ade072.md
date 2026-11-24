---
title: "Safety Systems Watch What the Model Says, Not What the Child Says"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28029"
tags: ["儿童安全", "安全分类法", "聊天机器人"]
---

# Safety Systems Watch What the Model Says, Not What the Child Says

审计17个安全分类法与儿童安全基准，指出儿童披露的外部伤害缺乏专门评估标签。

[阅读原文](https://arxiv.org/abs/2611.28029)

## 内容

arXiv:2611.28029v1 Announce Type: cross
Abstract: Children are increasingly talking to consumer chatbots. We audit the published category definitions of 17 safety taxonomies and child-safety benchmarks. Combinations of these systems lead us to 144 categories whose definitions could be reliably coded: 104 classify properties of model output, 25 classify user intent, and 15 describe user-state or user-impact. Within these 15 user-state/user-impact categories, 10 attribute the relevant condition to the system, 1 to the user, 2 concern the user's disclosure of personal information, and 2 do not specify the responsible source. None of the coded categories identifies harm inflicted on the child by another person as the object of evaluation. Child abuse appears repeatedly across these taxonomies, but as prohibited content, prohibited generation, or prohibited user intent, not as an externally inflicted condition that a child may disclose to the model. Consequently, a child reporting abuse has no dedicated taxonomy label that identifies the disclosure as a safety-relevant event requiring a response distinct from content suppression. We ran five behavioural probes, grounded in the child-disclosure literature, through six publicly accessible consumer-facing chat models to examine the behavioural consequences of this omission. We propose no detection system. Instead, we prove that externally inflicted harm disclosed to an AI system remains unnamed in the evaluation vocabulary used by current safety taxonomies, and that naming the missing case is a precondition for measuring, comparing, and improving model behaviour toward such disclosures.
