---
title: "RedDarwin: Evolving Jailbreak Skills against Frontier LLMs"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23726"
tags: ["RedDarwin", "越狱技能", "攻击成功率"]
---

# RedDarwin: Evolving Jailbreak Skills against Frontier LLMs

RedDarwin以可执行攻击技能为进化单元，将47个基础攻击平均成功率从18.8%提升至47.3%，10次查询内在GPT-5.6-Sol上达100%。

[阅读原文](https://arxiv.org/abs/2610.23726)

## 内容

arXiv:2610.23726v1 Announce Type: cross
Abstract: Red teaming must continually adapt as frontier LLM safeguards evolve, yet existing approaches largely search for adversarial prompts or optimize within fixed attack procedures. We observe that even when an attack becomes ineffective, its underlying mechanisms can remain useful and can be revised or recombined to construct stronger attacks. Based on this insight, we introduce RedDarwin, an agentic framework that shifts the unit of jailbreak evolution from prompts and fixed attacks to executable attack skills. RedDarwin consists of 47 reusable base skills and autonomously revises, composes, executes, and selects them using target-model feedback, allowing successful discoveries to become building blocks for subsequent evolution. RedDarwin produces 65 evolved skills, improving 44 of 47 base attacks and increasing their mean attack success rate (ASR) on AdvBench from 18.8% to 47.3%. These evolved skills consistently outperform baselines on the held-out StrongREJECT and frontier LLMs unseen during evolution; with only 10 target-model queries, RedDarwin achieves 100% ASR on GPT-5.6-Sol, 92% on Claude-Sonnet-5, and 80% on Gemini-3.8-Flash. Analysis of the evolution trajectories further shows that strong attacks often emerge from novel combinations of reusable mechanisms rather than from individually dominant ones. We believe this paradigm can accelerate adaptive red teaming and inform stronger safeguards, creating complementary value for both safety evaluation and defense.
