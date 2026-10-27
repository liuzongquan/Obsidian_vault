---
title: "Beyond Gain: Measuring Skill Internalization for Agent Skill Retirement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 72
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.32322"
tags: ["技能内化", "技能退役", "SkillsBench"]
---

# Beyond Gain: Measuring Skill Internalization for Agent Skill Retirement

论文指出仅凭增益判断技能是否已内化会导致误退役，提出用无辅助得分并结合跨模型受益的探测方法，并发布 1251 个技能任务。

[阅读原文](https://arxiv.org/abs/2610.32322)

## 内容

arXiv:2610.32322v1 Announce Type: new
Abstract: LLM agents retrieve skills from public hubs that hold up to about 100,000 entries and serve many models. As models improve, a hub must find the skills a given model has internalized, meaning it can do without them, and retire them for that model, yet internalization has not been measured with known reliability. Published rules that compare runs with and without a skill retire on the gain alone. The gain is near zero both for an internalized skill and when neither the model nor the skill delivers the capability, a state we call uncovered. We instead withhold the skill, score the model on a task synthesized from it, and trust a high unaided score only when another model gains from the skill, since nearly half of high scores come from tasks no model benefits from. Under four models, a published gain rule applied with one task per skill removes over half of the uncovered skills. On SkillsBench, 28 of its 31 retirements rest on probes no run passed in full, while retiring on the unaided score costs no detectable reward. Unaided verdicts reproduce across tasks more often than the gain rule's (Cohen's kappa 0.42 against 0.23) but differ across models, so a hub must read them per model. We release 1,251 skills with tasks and item scores under four models.
