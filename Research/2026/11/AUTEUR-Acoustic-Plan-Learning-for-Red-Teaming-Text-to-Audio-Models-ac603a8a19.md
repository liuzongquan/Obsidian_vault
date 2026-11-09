---
title: "AUTEUR: Acoustic Plan Learning for Red-Teaming Text-to-Audio Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.09351"
tags: ["AUTEUR", "文本生音频", "红队测试"]
---

# AUTEUR: Acoustic Plan Learning for Red-Teaming Text-to-Audio Models

论文提出声学计划学习框架 AUTEUR 对文本生音频模型做自动化红队，在 TangoFlux 与 Kling 上攻击成功率分别为 79.4% 和 95.6%。

[阅读原文](https://arxiv.org/abs/2611.09351)

## 内容

arXiv:2611.09351v1 Announce Type: new
Abstract: Automated red-teaming of text-to-audio models requires test prompts that pass textual screening and expose harmful acoustic content. The central challenge is to connect the sounds produced by the target model to both reusable test generation and prompt revision. Our key idea is to represent test descriptions as structured acoustic plans that organize foreground sounds, context, and vocal attributes. To this end, we propose acoustic plan learning, a framework that learns and refines these plans using waveform feedback. We train the plan generator through supervised fine-tuning followed by reinforcement learning with audio feedback while keeping the target audio model fixed. At inference time, the same trained model generates initial plans and uses feedback to revise their context and vocal attributes while preserving the foreground. Experiments across four target systems show attack success rates of 79.4% on TangoFlux and 95.6% on Kling. The resulting test prompts also transfer across open-source and closed-source models, indicating shared acoustic vulnerabilities.
