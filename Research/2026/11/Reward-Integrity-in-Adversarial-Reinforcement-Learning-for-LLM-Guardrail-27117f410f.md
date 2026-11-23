---
title: "Reward Integrity in Adversarial Reinforcement Learning for LLM Guardrail Red-Teaming"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.26998"
tags: ["奖励完整性", "红队测试", "金融护栏"]
---

# Reward Integrity in Adversarial Reinforcement Learning for LLM Guardrail Red-Teaming

论文研究对抗强化学习红队金融护栏中的奖励保真问题，指出攻击可能未含指定PII或评审模型误判导致虚假获胜。

[阅读原文](https://arxiv.org/abs/2611.26998)

## 内容

arXiv:2611.26998v1 Announce Type: new
Abstract: We study reward fidelity in an adversarial reinforcement-learning loop for red-teaming financial-services language-model guardrails. Apparent wins can arise when an attack omits prescribed personally identifiable information (PII), or when a reward judge credits a response that did not break the targeted policy. On attacker-generated and public benchmark examples, TypeSafe Jev checks whether the prescribed PII is present. For outcome scoring, we compare the decision models TypeSafe Jev, Laya (pretrained and post-trained), and pretrained CLM-8B with logged Opus 4.8 judgements from a replay corpus. Post-training markedly improves Laya's agreement with the judge. A separate author-reviewed off-target set establishes that Opus can award false wins. The findings motivate specialised decision-model judges for checking prescribed PII in attack inputs and scoring target responses against the intended policy.
