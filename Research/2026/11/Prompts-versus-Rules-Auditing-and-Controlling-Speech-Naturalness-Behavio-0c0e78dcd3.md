---
title: "Prompts versus Rules: Auditing and Controlling Speech Naturalness Behaviors in Voice User Simulators"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-20T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.11015"
tags: ["语音用户模拟器", "不流畅", "规则注入"]
---

# Prompts versus Rules: Auditing and Controlling Speech Naturalness Behaviors in Voice User Simulators

审计LLM提示生成的口语自然度行为，发现提示不可靠，而无模型规则注入更可控且更接近自然语音分布。

[阅读原文](https://arxiv.org/abs/2610.11015)

## 内容

arXiv:2610.11015v2 Announce Type: replace
Abstract: As voice agents gain more popularity commercially, the user simulators used to evaluate the deployed agents are also being developed to include more realistic, variable, and diverse speech naturalness behaviors -- disfluency, interruption and backchanneling. The quality of the user simulator directly affects the validity of agent evaluation results. However, we find that most studies so far have not examined in detail whether the intended configuration for these behaviors is realized in the simulation. In this study, we audit the realized naturalness behaviors of tau-Voice, our own LLM-based prompting approach across three models, and our rule-based injection algorithm for disfluency, interruption, and backchanneling. We find that prompting for these behaviors is unreliable and produces speech inconsistent with the instructions, placed and distributed less naturally than the instruction implies. In contrast, our rule-based, model-free algorithm produces controllable and diverse naturalness behaviors more aligned with natural speech. Our results suggest that LLMs not purpose-trained for user simulation are not sufficient on their own to represent authentic user behavior, and that linguistically informed deterministic approaches or specialized models are needed to close the gap; auditing and reporting realized naturalness behaviors, rather than configured settings, is what makes that gap visible.
