---
title: "Nice read from Salesforce AI Research and colleagues.\n\nThere is a lot of interest in self-improving ..."
source: "elvis(@omarsar0)"
category: "学术研究"
score: 82
published: "2026-11-13T08:20:02+08:00"
link: "https://x.com/omarsar0/status/2121035321211318565"
tags: ["JoMoHa", "Harness优化", "ALFWorld"]
---

# Nice read from Salesforce AI Research and colleagues.

There is a lot of interest in self-improving ...

解读 Salesforce 的 JoMoHa：用强化学习同时训练 harness 编写与任务求解两个策略，在 ALFWorld、WebShop、DBBench 平均 70.3%，ALFWorld 达 97.0%。

[阅读原文](https://x.com/omarsar0/status/2121035321211318565)

## 内容

Nice read from Salesforce AI Research and colleagues.  
  
There is a lot of interest in self-improving harnesses, but the harness editor is usually a fixed frontier model.  
  
JoMoHa trains two policies with RL from the same task outcomes. One writes the executable harness, and the other solves the task inside it.  
  
Updating the model and the harness in turns caused trouble. Performance rose and then fell as the two became incompatible. Keeping separate histories and value estimates for each policy fixed that.  
  
JoMoHa beat weight-only and harness-only training on ALFWorld, WebShop, and DBBench, averaging 70.3% and reaching 97.0% on ALFWorld. Training the harness writer also beat freezing it.  
  
[arxiv.org/abs/2611.11499](https://arxiv.org/abs/2611.11499)  
  
Chat with Paper: [academy.dair.ai/papers/jomoha-…](https://academy.dair.ai/papers/jomoha-joint-model-harness-optimization-with-reinforcement-learning-2611.11499)

![Tweet Image](https://pbs.twimg.com/media/HW9uYjGa0AAUL2j.jpg)

💬0🔄0❤️1👀559
