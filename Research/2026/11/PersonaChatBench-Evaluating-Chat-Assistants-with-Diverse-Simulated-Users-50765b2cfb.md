---
title: "PersonaChatBench: Evaluating Chat Assistants with Diverse Simulated Users"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.42060"
tags: ["PersonaChat", "人格化用户", "聊天助手"]
---

# PersonaChatBench: Evaluating Chat Assistants with Diverse Simulated Users

提出PersonaChatBench，用同一任务配多个人格化模拟用户评测20个模型，发现任务表现与需求满足随人格和领域变化。

[阅读原文](https://arxiv.org/abs/2610.42060)

## 内容

arXiv:2610.42060v1 Announce Type: new
Abstract: Conversational assistants are expected to help people with diverse backgrounds, preferences, and communication styles. Yet evaluations centered on a single cooperative user provide limited insight into how reliably an assistant serves users with different personas. We introduce PersonaChatBench, a framework for evaluating task competence and responsiveness to diverse user needs. PersonaChatBench pairs the same underlying task with multiple simulated users, each guided by a private persona card that specifies distinct needs, preferences, and interaction behaviors. By holding the task fixed while varying the user, the framework examines how assistant performance changes across user conditions. We evaluate 20 language models across six domains, separately assessing native task outcomes, fulfillment of expressed persona needs, and simulator fidelity. Our results show that task performance and need fulfillment vary across personas and domains. Strong task performance does not necessarily translate into satisfying individual needs, and models' relative strengths in meeting those needs are not consistent across domains. PersonaChatBench makes these differences measurable, revealing gaps obscured by aggregate scores and helping identify which users an assistant serves well and where adaptation is needed. It provides a basis for evaluating consistency across users and guiding the development of assistants that better accommodate diverse needs in everyday applications.
