---
title: "Learning What to Keep: Transfer-Aware Personal Skill Learning from User Feedback"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 77
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.19380"
tags: ["SkillGrain", "个性化技能", "反馈选择性迁移"]
---

# Learning What to Keep: Transfer-Aware Personal Skill Learning from User Feedback

提出SkillGrain框架，将用户反馈分解为独立可执行规则、预测其可迁移性并只保留适用未来请求的规则，通过强化学习联合优化技能归纳与生成，在五个个性化写作任务上取得最佳平均表现。

[阅读原文](https://arxiv.org/abs/2610.19380)

## 内容

arXiv:2610.19380v1 Announce Type: new
Abstract: User feedback enables LLMs to refine reusable personalized skills, but often mixes persistent preferences with request-specific corrections. Indiscriminately retaining both risks negative transfer, motivating selective retention at the level of individual requirements. We frame this challenge as selective transfer over atomic rules and propose SkillGrain, a framework for learning reusable personalized skills from user feedback. SkillGrain decomposes feedback into independently actionable rules, predicts their transferability, and retains only those suitable for future requests. To learn these decisions, we combine rubric-guided skill rewards with fine-grained credit assignment that separately evaluates rule content and retention decisions. We further jointly optimize skill induction and skill-conditioned generation through reinforcement learning, ensuring that learned skills support downstream personalization. We construct a benchmark spanning five personalized writing tasks to evaluate cross-request generalization. Experiments across three base models in both in-domain and out-of-domain settings show that SkillGrain achieves the best overall average performance among competing methods.
