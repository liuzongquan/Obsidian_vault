---
title: "AVCORP: Identifying and Resisting Deception via Communication Theory and Theory of Mind"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10176"
tags: ["AVCORP", "欺骗检测", "心智理论"]
---

# AVCORP: Identifying and Resisting Deception via Communication Theory and Theory of Mind

AVCORP用Avalon游戏语料训练Qwen3-8B，提升智能体欺骗检测。

[阅读原文](https://arxiv.org/abs/2611.10176)

## 内容

arXiv:2611.10176v1 Announce Type: new
Abstract: Today's LLM-based agents are vulnerable to deception by users and other agents. Defending against deception requires Theory of Mind (ToM) reasoning to infer the beliefs and goals of others as well as modeling tactics based on communication theory. To enable training models to detect deception, we adopt the well-known deception game, Avalon. We present a corpus, AVCORP, of 5,000 annotated utterances from 250 games of Avalon. AVCORP includes (1) 37 tactics mapped to a 4x4 behavior matrix, and (2) reasoning traces capturing abductive hypotheses, suspicion levels, and nested ToM beliefs. We train Qwen3-8B on AVCORP and evaluate it on 25 held-out games and 20 games played by humans. On held-out games, our best trained detector outperforms its untrained baseline and frontier models (GPT-5.6 Sol, Gemini 3.1 Pro, DeepSeek-V4-Pro), matching Claude Opus 5.5. On human games, every trained detector exceeds the untrained model in F1 score across all rounds.
