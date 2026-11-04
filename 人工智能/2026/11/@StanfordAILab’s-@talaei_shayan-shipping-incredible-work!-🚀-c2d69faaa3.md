---
title: "@StanfordAILab’s @talaei_shayan shipping incredible work! 🚀"
source: "Stanford AI Lab(@StanfordAILab)"
category: "人工智能"
score: 78
published: "2026-11-05T05:10:04+08:00"
link: "https://x.com/StanfordAILab/status/2118088411563372564"
tags: ["Ripple-65B", "稠密模型", "Agentic Coding"]
---

# @StanfordAILab’s @talaei_shayan shipping incredible work! 🚀

Ricursive以5人团队从零训练Ripple-65B Preview，称在Terminal-Bench 2.1上创美国开放权重SOTA。

[阅读原文](https://x.com/StanfordAILab/status/2118088411563372564)

## 内容

[@StanfordAILab](https://x.com/StanfordAILab)’s [@talaei\_shayan](https://x.com/talaei_shayan) shipping incredible work! 🚀

![Shayan Talaei](https://pbs.twimg.com/profile_images/2098659305532858368/Xy-b_xW5_normal.jpg)

Shayan Talaei@talaei\_shayan

Really happy to finally share Ripple-65B Preview! We trained it from scratch with a core team of five researchers, and it sets a new U.S. open-weight SOTA on Terminal-Bench 2.1 for agentic coding.  
  
Three choices that shaped how we built it, and a few things I learned along the way.  
  
1. We deliberately chose a dense model.  
  
Many leading open-weight models are MoEs. For our use case, we wanted strong reasoning and low latency for agents going through long sequences of model and tool calls. Going dense also gave us a simpler training and serving stack and avoided expert-routing communication. That combination mattered a lot to us.  
  
2. We bought no posttraining data.  
  
A lot of the work went into building our own data generation and filtering pipelines, and making sure we covered the tasks we cared about. We built on open-source training and inference stacks throughout. I’m particularly happy about how much we were able to do as a small team by building on the community’s work.  
  
3. We worked on the RL system and curriculum together.  
  
Mixed RL meant dealing with very different rollout lengths, tool-call patterns and shares of the batch across domains. We tuned oversampling per domain and per problem to keep batch latency down, while managing policy staleness and trainer-inference mismatch. Score centering worked best among the corrections we tried; we used it alongside truncated importance sampling.  
  
We also kept adjusting task selection and introducing harder problems as the model improved. Getting batches ready faster and keeping updates stable had to go hand in hand with giving the model useful problems to learn from.  
  
Loved building this with [@DZhang50](https://x.com/DZhang50), [@esonghori2](https://x.com/esonghori2), [@ethanboneh](https://x.com/ethanboneh) and [@amiwilliamhuang](https://x.com/amiwilliamhuang). Huge thanks to our cofounders [@annadgoldie](https://x.com/annadgoldie) and [@Azaliamirh](https://x.com/Azaliamirh), and the whole [@RicursiveAI](https://x.com/RicursiveAI) family for making it possible. Really proud of what we built together.

[🔗 View Quoted Tweet](https://x.com/talaei_shayan/status/2118058679736193304)

💬3🔄0❤️9👀1384📊3
