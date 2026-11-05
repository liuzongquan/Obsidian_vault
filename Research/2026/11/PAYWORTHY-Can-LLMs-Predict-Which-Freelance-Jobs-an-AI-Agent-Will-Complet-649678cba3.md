---
title: "PAYWORTHY: Can LLMs Predict Which Freelance Jobs an AI Agent Will Complete?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05759"
tags: ["PAYWORTHY", "自由职业", "任务预判"]
---

# PAYWORTHY: Can LLMs Predict Which Freelance Jobs an AI Agent Will Complete?

论文构建1494条真实自由职业岗位基准，测试LLM能否预判智能体能否完成该任务。

[阅读原文](https://arxiv.org/abs/2611.05759)

## 内容

arXiv:2611.05759v1 Announce Type: new
Abstract: Before an AI agent takes on a paid job, someone has to judge whether it is likely to succeed. We test whether frontier language models can make this call before any attempt. We propose PAYWORTHY which contains 1{,}494 real freelance job postings, sampled from 18.8M postings made between 2020 and 2026 on a freelancing platform. An agent attempts each job from the posting alone in a single run, and an LLM judge acting as the client decides whether to accept the work. We ask 18 models to forecast how likely the agent is to succeed and measure how well each model's forecasts rank the accepted jobs above the rejected ones (AUC, where 0.5 is a random ranking). The answer depends on how the agent is described. Told what the agent cannot do, every model ranks the jobs well (AUC 0.66--0.86). Told instead that it is a generic agent with a browser and code execution, the same models rank the same jobs about as well as a random ordering (0.45--0.56). These results hold under judges from four other model families (Claude, GLM, Kimi and Qwen), and the informed forecasts also rank the verdicts of two human raters.
Code is available at https://github.com/upwork/Payworthy
