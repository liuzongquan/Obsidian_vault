---
title: "ModularReactor: Text-Free Whole-Body Human Reaction Generation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40088"
tags: ["全身反应生成", "Inter-X", "无文本驱动"]
---

# ModularReactor: Text-Free Whole-Body Human Reaction Generation

提出ModularReactor，无文本条件下按放置、身体、手脸层级生成全身反应，Inter-X指标领先。

[阅读原文](https://arxiv.org/abs/2611.40088)

## 内容

arXiv:2611.40088v1 Announce Type: new
Abstract: Generating a coherent reaction to another person's motion requires deciding where to move, how to articulate the body and hands, and, during conversation, how to coordinate facial behavior with motion and speech. Existing approaches address these requirements separately: caption-conditioned methods rely on an explicit interaction description, while text-free reaction models generate only a subset of these components. We propose ModularReactor, an offline framework that addresses both physical and conversational reactions without captions or action labels at inference. Its conditional hierarchy, P --> B --> H,F, generates placement, then body motion, followed by hands and face, according to the available dataset modalities. Each flow-matching module infers its own intent embedding from observed signals, using semantic supervision only during training. On Inter-X, our model achieves competitive FID on the whole test set (0.054 versus 0.061) and lower MPJPE on 400 test clips (27.2 versus 42.2 cm) than the strongest caption-conditioned baseline. It obtains the lowest mean FID among the compared methods on InterHuman (1.66) and generates body, hand, and facial reactions on Seamless Interaction. Ablations demonstrate the benefit of modular generation, while caption-conditioned baselines retain stronger text--motion alignment.
