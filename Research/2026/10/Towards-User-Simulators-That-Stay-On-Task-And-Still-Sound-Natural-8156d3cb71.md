---
title: "Towards User Simulators That Stay On Task And Still Sound Natural"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 82
published: "2026-10-24T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31512"
tags: ["UserLM-2.0", "用户模拟器", "强化学习"]
---

# Towards User Simulators That Stay On Task And Still Sound Natural

提出RL训练的用户模拟器UserLM-2.0，有效模拟对话占比46.2%，为最强先前基线14.1%的三倍。

[阅读原文](https://arxiv.org/abs/2610.31512)

## 内容

arXiv:2610.31512v1 Announce Type: new
Abstract: Users increasingly rely on AI systems for extended, multi-turn tasks, yet evidence indicates that LLM-based system performance degrades over prolonged interaction. To evaluate and improve AI assistants in such settings, we need user simulators that faithfully follow complex user intents while exhibiting realistic conversational behavior. Existing approaches manifest a trade-off: prompted assistants can follow complex user intents but lack behavioral fidelity, while specialized user simulators better approximate conversational behavior but struggle to remain faithful to complex intents. In this paper, we propose a reinforcement learning (RL) recipe that jointly rewards task intent adherence and behavioral naturalness. A crucial contribution of the method is operationalizing naturalness with a lightweight discriminator trained in an alternating, adversarial loop with the user simulator. We release the resulting model, UserLM-2.0, which produces valid simulated conversations (i.e., meeting both task-faithfulness and naturalness criteria) 46.2% of the time, over three times the rate of the strongest prior user simulator (14.1%).
