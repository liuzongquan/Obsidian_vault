---
title: "Banger paper from Meta on using RL to improve industrial retrieval.\n\nThey train an LLM generator aga..."
source: "elvis(@omarsar0)"
category: "人工智能"
score: 78
published: "2026-12-03T23:28:01+08:00"
link: "https://x.com/omarsar0/status/2128511583378866287"
tags: ["RLEF", "强化学习", "广告检索"]
---

# Banger paper from Meta on using RL to improve industrial retrieval.

They train an LLM generator aga...

KOL解读Meta论文RLEF：用生产检索系统反馈做强化学习训练生成器，线上转化率提升0.8%。

[阅读原文](https://x.com/omarsar0/status/2128511583378866287)

## 内容

Banger paper from Meta on using RL to improve industrial retrieval.  
  
They train an LLM generator against a live ad retrieval system, with two production launches.  
  
The generator writes profiles that feed a retrieval index. Generators like this are usually trained with language objectives that ignore where their text ranks.  
  
Reinforcement Learning from Ecosystem Feedback (RLEF) scores each rollout with the frozen production encoder and the serving candidate index. Profiles earn more reward when they rank real conversion and engagement targets ahead of hard negatives.  
  
Offline, recall[@200](https://x.com/200) rises 10.6% over a reward-filtered distillation baseline. Reward-source controls show most of the gain comes from the ecosystem feedback.  
  
In production, the RLEF-trained generator added 2.79% to the App Ads topline metric and 0.8% to conversion rate, on top of an earlier zero-shot launch.  
  
[arxiv.org/abs/2612.03359](https://arxiv.org/abs/2612.03359)  
  
Chat with Paper: [academy.dair.ai/papers/rlef-re…](https://academy.dair.ai/papers/rlef-reinforcement-learning-from-ecosystem-feedback-for-llm-powered-industrial-r-2612.03359)

![Tweet Image](https://pbs.twimg.com/media/HYn-ASgbwAAAoQC.jpg)

💬11🔄3❤️17👀1931📊13
