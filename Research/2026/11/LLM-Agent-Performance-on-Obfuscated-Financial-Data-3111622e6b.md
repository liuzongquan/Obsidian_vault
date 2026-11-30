---
title: "LLM Agent Performance on Obfuscated Financial Data"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 75
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37177"
tags: ["金融智能体", "Opus 5.5", "回测"]
---

# LLM Agent Performance on Obfuscated Financial Data

在脱敏对冲基金期货数据上评测LLM智能体建模与资金管理，发现Opus 5.5平均收益20.2%高于GPT-5.6 Sol的2.2%，但均未跑赢平台基准。

[阅读原文](https://arxiv.org/abs/2611.37177)

## 内容

arXiv:2611.37177v1 Announce Type: new
Abstract: Evaluating LLM agents in their ability to make prediction models for financial markets and manage capital is challenging. There are three reasons for that: it's hard to obtain hedge fund quality financial data, agents show substantial variability in their response on the same prompt, and prediction accuracy and capital allocation are separate factors that both affect the outcome. We analyse the agent performance on obfuscated hedge fund quality futures data in three ways: 1. in a simple data-only environment where the agents receive a fixed prompt; 2. on our own hackathon platform, where they stake virtual money on their models in four private test rounds; 3. through the transcripts of 91 agents run by human participants at our hackathon events. In 7 out of 10 prompts the choice of the LLM explained less than half of the variation between runs. During the controlled experiments and the New York hackathon none of the agents could beat the benchmark model of the platform. Opus 5.5 agents achieved a mean return of 20.2% versus a 2.2% return of GPT-5.6 Sol agents, mostly because of superior prediction accuracy. Some of the agents selected the validation days randomly instead of using a later period separated with an embargo, leading to an overestimated validation score. We conclude that one run provides limited information on the average performance of an agent and that the agent's self-reported performance is not always reliable.
