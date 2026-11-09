---
title: "RL-ATTACK: A Generalized Black-Box Adversarial Attack on Language Models via Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.08711"
tags: ["RL-ATTACK", "黑盒攻击", "强化学习"]
---

# RL-ATTACK: A Generalized Black-Box Adversarial Attack on Language Models via Reinforcement Learning

提出强化学习黑盒对抗攻击框架，从目标模型学习定制变换，在NLI上20次查询将攻击后准确率降至2%。

[阅读原文](https://arxiv.org/abs/2611.08711)

## 内容

arXiv:2611.08711v1 Announce Type: new
Abstract: Large language models (LLMs) exhibit vulnerabilities to adversarial perturbations that can induce unintended responses. These vulnerabilities can be identified via intentional attacks and subsequently used to improve model safety. In black-box settings where gradients are inaccessible, existing methods tend to guess adversarial transformations using external knowledge, ignoring the information provided by the target model. To mitigate this, we propose a trainable black-box framework based on reinforcement learning, which learns from the target model to generate tailored adversarial transformations. We demonstrate that our approach achieves lower post-attack accuracy, greater query efficiency and better semantic preservation on both natural language inference and generative Q&A tasks. On natural language inference, it drives post-attack accuracy to 2% within 20 queries. Against generative language models, our trained attacker consistently achieves lower post-attack accuracy than the untrained attacker and wins in 4 out of 6 settings when compared to a strong optimization-based baseline. We further experiment with multiple reward designs and training settings, and we find that no design or setting is consistently dominant. Our code is available at https://github.com/taikunudel/RL-ATTACK.
