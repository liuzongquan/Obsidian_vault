---
title: "CoPlay: Learning When to Speak and What to Say as Game Companions"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37162"
tags: ["CoPlay", "游戏陪玩", "主动干预"]
---

# CoPlay: Learning When to Speak and What to Say as Game Companions

把游戏陪玩建模为被动回答与主动干预两种模式并构建CoPlayBench，CoPlayer给出贴切建议的比例34.3%，远高于八个前沿模型最好的14.5%。

[阅读原文](https://arxiv.org/abs/2611.37162)

## 内容

arXiv:2611.37162v1 Announce Type: new
Abstract: A game companion watches the player's screen and must decide both what to say and whether to speak at all. A warning about an incoming threat is useful only while the player can still act on it, and for most of a session silence is the right response. Question-driven video benchmarks score answers to questions that accompany a clip or a stream. They evaluate the answer rather than the decision to intervene, and a posed question marks when a reply is expected. We formulate game companionship as two complementary modes, reactive answering and proactive intervention, and build CoPlayBench: 818 first-person videos from nine games with 5,153 event-level annotations of speaking windows, success criteria and reference replies, plus a disjoint 1,635-video Train split. Evaluation covers grounded advice, situated support, response timeliness and intervention judgment in both modes. CoPlayer, trained with shared supervised fine-tuning and separate track-specific reinforcement learning, gives correct advice with fitting support on 34.3% of advice questions, against 14.5% for the best of eight frontier models. Its unprompted lines also land inside annotated speaking windows more often than a frequency-matched random speaker. GitHub link: https://github.com/openraiser/CoPlayer.
