---
title: "PQR: A Framework to Generate Diverse and Realistic User Queries that Elicit QA Agent Failures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2605.16551"
tags: ["PQR", "智能体评测", "查询生成"]
---

# PQR: A Framework to Generate Diverse and Realistic User Queries that Elicit QA Agent Failures

提出PQR框架生成多样真实用户查询触发QA智能体失败，多发现23%-78%无效回答。

[阅读原文](https://arxiv.org/abs/2605.16551)

## 内容

arXiv:2605.16551v3 Announce Type: replace
Abstract: Evaluating LLM-based agents remains challenging because identifying meaningful failure cases often requires substantial human effort to design realistic test scenarios. Prior works primarily focus on automatically discovering agent failures induced by adversarial users, while overlooking queries with real user intents that also trigger agent failures. We introduce PQR, a framework that not only surfaces agent failures with respect to specific objectives (e.g., helpfulness, safety, etc.) but also resembles real users' intents. PQR operates through an iterative interaction between two complementary modules. The query refinement module performs rewrites to explore diverse query variations, while the prompt refinement module uses prior feedback to derive new objective-violating strategies and realism policies for refining prompts, which in turn generate failure-triggering yet realistic queries. We evaluate PQR on detecting an e-commerce QA agent's unhelpful responses. Our method uncovers 23% - 78% more unhelpful responses, and our generated queries are more diverse and realistic compared to previous methods.
