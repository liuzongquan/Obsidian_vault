---
title: "Embedding Information in Policy Randomness: Distribution-Preserving Implicit Communication in MDPs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.15976"
tags: ["策略随机性", "隐式通信", "PRAM"]
---

# Embedding Information in Policy Randomness: Distribution-Preserving Implicit Communication in MDPs

给出后验匹配随机性调制编码方案PRAM，在不改变动作分布的前提下把信息嵌入策略行为，可用于策略水印与轨迹溯源。

[阅读原文](https://arxiv.org/abs/2610.15976)

## 内容

arXiv:2610.15976v2 Announce Type: replace-cross
Abstract: This paper investigates a new role of randomness in stochastic policies--as a medium for embedding and communicating information. Specifically, we consider an agent interacting with an environment according to a prescribed stochastic policy. By carefully modulating the random action realizations of the policy, information can be embedded into the agent's behavior without altering the prescribed action distribution. We cast this problem as a channel coding problem, in which the controlled system implicitly serves as a communication channel. We then propose a coding scheme, termed posterior-matching randomness modulation (PRAM), that selects actions according to the message to be transmitted. With the aid of common randomness independent of the control system, PRAM preserves the prescribed action distribution for every state and every message. We further prove that PRAM is asymptotically reliable: the message can be decoded with arbitrarily small error probability as the observed state trajectory becomes sufficiently long. Experiments demonstrate the effectiveness of the proposed framework in applications including multi-bit policy watermarking and trajectory provenance.
