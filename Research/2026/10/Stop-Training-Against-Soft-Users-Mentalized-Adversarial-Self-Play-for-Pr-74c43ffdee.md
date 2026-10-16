---
title: "Stop Training Against Soft Users: Mentalized Adversarial Self-Play for Proactive Dialogue"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-16T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.21156"
tags: ["MASP", "对抗自博弈", "主动对话"]
---

# Stop Training Against Soft Users: Mentalized Adversarial Self-Play for Proactive Dialogue

提出MASP心理化对抗自博弈框架，以BDI隐状态建模理性抵抗用户，提升主动对话成功率并减少平均轮次。

[阅读原文](https://arxiv.org/abs/2610.21156)

## 内容

arXiv:2610.21156v1 Announce Type: new
Abstract: Proactive dialogue agents must guide multi-turn interactions toward task goals while adapting to users whose intentions and attitudes evolve. Existing planners improve system side action selection through search, learned policies, or user aware planning, but are often trained and evaluated against fixed or overly compliant simulators; as a result, high simulated success can reflect soft user bias rather than robust dialogue ability. We introduce MASP, a Mentalized Adversarial Self Play framework that treats proactive dialogue as a partially observable game between a system and a rationally resisting user. MASP represents the user's evolving mental state with a BDI based latent state, separates reward side teacher mentalization from policy side student mentalization, and alternates self play updates for the system and user policies. This turns robustness to rational resistance into a training objective rather than only an evaluation condition. Across diverse proactive dialogue benchmarks, compared with the widely used SFT and Planner-only approaches, MASP substantially improves success rate (SR) and rationality constrained success (RCSR), reduces average turns (AT), and performs better against hard users who make the task goal more difficult to achieve.
