---
title: "Learning User Simulators with Turing Rewards"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2606.19336"
tags: ["Turing-RL", "用户模拟器", "图灵奖励"]
---

# Learning User Simulators with Turing Rewards

Turing-RL用LLM判别器给出图灵奖励训练用户模拟器，目标是生成与真实用户不可区分的回复，在聊天与Reddit场景优于基线。

[阅读原文](https://arxiv.org/abs/2606.19336)

## 内容

arXiv:2606.19336v3 Announce Type: replace
Abstract: Learning to simulate human users in interactive settings could advance the training of agent assistants, evaluation of personalization systems, research in the social sciences, and more. Existing approaches generally do so by training a large language model (LLM) to match a single ground truth response, either by maximizing the log probability or by using a similarity reward. We instead propose Turing-RL: a Turing-Test-based reinforcement learning approach for training user simulator models. Turing-RL uses a discriminative Turing reward with an LLM judge to score how indistinguishable a generated response is from the real user's given the user's history, and the user simulator LLM learns to produce responses indistinguishable from what the user could have said with such rewards. Across two different domains--conversational chat and Reddit forum discussion--we find that Turing-RL consistently outperforms baseline methods on both LLM and human evaluation metrics. Our study suggests that optimizing for indistinguishability, rather than response matching, is effective for learning user simulators.
