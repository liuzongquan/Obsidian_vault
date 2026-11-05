---
title: "ServerBench: How can your coding agents design specialized LLM serving systems?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-11-05T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.06841"
tags: ["ServerBench", "编码智能体", "LLM服务系统"]
---

# ServerBench: How can your coding agents design specialized LLM serving systems?

提出ServerBench，评测编码智能体自行设计LLM服务系统，以每美元时延合格token价值为指标。

[阅读原文](https://arxiv.org/abs/2611.06841)

## 内容

arXiv:2611.06841v1 Announce Type: new
Abstract: Large language model (LLM) coding agents develop software through experimentation, offering an opportunity to design the serving systems supporting their own operation. Effective serving requires coordinating implementation and operating decisions under session dependencies, latency constraints, and correctness requirements. We introduce ServerBench, a benchmark for agentic design of complete, specialized LLM serving systems. Agents experiment against a common objective, dollars per dollar: latency-qualified token value per dollar of GPU cost. Stateful replay preserves session dependencies, and independent verification checks the submitted system. Across 11 coding-agent models and three deployments, Claude Sonnet 5.5 achieves 2.97 dollars per dollar on Gemma E4B, $4.87\times$ the vLLM reference; 22 of 33 runs yield verified systems, and 13 exceed the strongest baseline. Our analysis identifies three findings: high-value designs coordinate capacity improvements with load selection; agents interpret performance feedback through workload-relevant experiments; and reliable delivery requires verification of the execution paths introduced by optimization. Overall, ServerBench supports systematic study of how agents translate service objectives and feedback into effective, verified serving systems for given task specifications.
