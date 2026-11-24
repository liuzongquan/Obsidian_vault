---
title: "When Generative Models Act as Simulators"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.12847"
tags: ["可编辑性", "生成模型模拟器", "因果态"]
---

# When Generative Models Act as Simulators

研究生成模型能否作为可编辑模拟器，发现探针与逆映射的成功依赖环境结构。

[阅读原文](https://arxiv.org/abs/2610.12847)

## 内容

arXiv:2610.12847v2 Announce Type: replace-cross
Abstract: A simulator summarizes an environment in a state that users can read and change. Generative models learn representations of the world without explicit specification, but offer no built-in way to edit that world's state. We investigate the conditions under which a generative model acts as a simulator through $\textit{editability}$: whether changing a model's latent representation produces the next-step outputs we get by editing a simulator's state. We test two kinds of state mappings, both fit from latent states paired with simulator states. In one, we train probes to decode the simulator state from the model, then steer along them. In the other, we learn the simulator-to-latent mapping directly with an inverse map, which can succeed even when steering fails. We study both in two contrasting environments: the discrete board game Othello, and Rayworld, our own continuous world of moving discs seen through partial renderings, closer to physical scenes and video. We find that which mapping succeeds depends strongly on the environment, in ways decodability does not predict. In Othello, each simplification of the rules lowers editability. In Rayworld, probes fail to steer along the simulator's continuous state, yet an inverse map sets the model from that state anyway. Editability across layers suggests that the Othello model compresses its history into a board partway through the network, while the Rayworld model shifts its recent frames and then refines a rendering of the next frame. The inverse map succeeds by approximating this partial rendering. We relate both outcomes to the causal state of computational mechanics, the minimal summary of its history a model must keep to predict optimally, which may not align with the simulator. Guided by this view, we change how the Rayworld model is trained and make its state more simulator-like.
