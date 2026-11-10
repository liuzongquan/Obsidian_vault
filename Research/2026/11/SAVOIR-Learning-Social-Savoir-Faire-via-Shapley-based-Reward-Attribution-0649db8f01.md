---
title: "SAVOIR: Learning Social Savoir-Faire via Shapley-based Reward Attribution"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.18982"
tags: ["SAVOIR", "Shapley", "SOTOPIA"]
---

# SAVOIR: Learning Social Savoir-Faire via Shapley-based Reward Attribution

提出SAVOIR，用期望效用与Shapley值做多轮对话信用分配，7B模型在SOTOPIA上匹配或超过GPT-4o与Claude-3.5-Sonnet。

[阅读原文](https://arxiv.org/abs/2604.18982)

## 内容

arXiv:2604.18982v2 Announce Type: replace
Abstract: Social intelligence, the ability to navigate complex interpersonal interactions, presents a fundamental challenge for language agents. Training such agents via reinforcement learning requires solving the credit assignment problem: determining how individual utterances contribute to multi-turn dialogue outcomes. Existing approaches directly employ language models to distribute episode-level rewards, yielding attributions that are retrospective and lack theoretical grounding. We propose SAVOIR (ShApley Value fOr SocIal RL), a novel principled framework grounded in cooperative game theory. Our approach combines two complementary principles: expected utility shifts evaluation from retrospective attribution to prospective valuation, capturing an utterance's strategic potential for enabling favorable future trajectories; Shapley values ensure fair credit distribution with axiomatic guarantees of efficiency, symmetry, and marginality. Experiments on the SOTOPIA benchmark demonstrate that SAVOIR achieves new state-of-the-art performance across all evaluation settings, with our 7B model matching or exceeding proprietary models including GPT-4o and Claude-3.5-Sonnet. Notably, even large reasoning models consistently underperform, suggesting social intelligence requires qualitatively different capabilities than analytical reasoning.
