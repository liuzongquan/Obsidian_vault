---
title: "Remembering a Number Without Revealing It: Why Chat and Voice Assistants Cannot Host Bulls-and-Cows and a Commit-Score-Reveal Fix"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36717"
tags: ["语音助手", "状态保持", "哈希承诺"]
---

# Remembering a Number Without Revealing It: Why Chat and Voice Assistants Cannot Host Bulls-and-Cows and a Commit-Score-Reveal Fix

分析聊天与语音助手无法稳定保存秘密数字，提出提交-评分-揭示协议。

[阅读原文](https://arxiv.org/abs/2611.36717)

## 内容

arXiv:2611.36717v1 Announce Type: cross
Abstract: Asked to "come up with a five-digit number" and score guesses in Bulls-and-Cows (Mastermind-style feedback such as +2 -1), conversational assistants fail at a task that is trivial for a person. In five games in ChatGPT Voice, the assistant claimed to have chosen a number every time, contradicted its own answers in all five (first at turns 4-7), rejected a guess that was the only number still consistent with everything it had said, and at the end either named a number that contradicted most of its answers or said it had forgotten it. We argue that this is a structural property of today's deployment stack, not a reasoning slip: in a standard chat the only per-conversation state a model writes to is the transcript the user sees, the GPU key-value cache is a deterministic function of the model's input, and hidden reasoning is often discarded between turns. We formalise the game and compute exactly, over all 27,216 secrets, how fast hosts without a secret contradict themselves: one that ignores the history does so in 79% of games by turn 5, and one that respects it on 95% of turns still does in 12%. A host that never contradicts itself is still not committed: it cannot be told apart from an honest one by outcomes, yet can stretch games by 41%. We propose Commit-Score-Reveal: a sealed per-game secret outside the transcript, scoring in code, and a hash commitment the user verifies at the end, all implementable with today's function-calling APIs.
