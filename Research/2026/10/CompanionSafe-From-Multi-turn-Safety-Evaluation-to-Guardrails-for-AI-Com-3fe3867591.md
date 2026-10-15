---
title: "CompanionSafe: From Multi-turn Safety Evaluation to Guardrails for AI Companions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.18095"
tags: ["AI伴侣安全", "多轮评估", "护栏"]
---

# CompanionSafe: From Multi-turn Safety Evaluation to Guardrails for AI Companions

提出AI伴侣安全评估到防护框架，发现交互轮次越长安全风险越高，并将暴露失败转为护栏监督。

[阅读原文](https://arxiv.org/abs/2610.18095)

## 内容

arXiv:2610.18095v1 Announce Type: new
Abstract: AI companions provide users with emotional support and ongoing companionship, but their sustained relational interactions also introduce distinct safety risks. Prior work largely targets general harms or specific companion platforms and risk categories, while relying on manually collected conversations, limiting scalable and user-grounded evaluation and mitigation. To address this, we introduce CompanionSafe, a unified evaluation-to-mitigation framework for AI companion safety. Its evaluation component, CompanionEval, provides scalable multi-turn evaluation by constructing 1,300 relationally grounded settings from diverse personas, matched companion characters, and dialogue scenarios across four turn tiers. Its mitigation component, CompanionGuard, converts benchmark-exposed failures into turn-localized supervision for companion-specific risk detection. Our results show that even strong LLMs and existing guard models remain vulnerable to companion-specific relational harms, while both closed- and open-source models exhibit increasing safety risks as interactions become longer. Together, CompanionEval and CompanionGuard form a practical evaluation-to-mitigation loop for AI companion safety, turning relational safety failures exposed during multi-turn interaction into supervision for companion-specific guardrails.
