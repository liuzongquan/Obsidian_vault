---
title: "AgentPhishing: A Benchmark of LLM Email Agents Under Adaptive Attack"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.31404"
tags: ["AgentPhishing", "邮件智能体", "钓鱼攻击"]
---

# AgentPhishing: A Benchmark of LLM Email Agents Under Adaptive Attack

构建针对LLM邮件智能体的自适应钓鱼基准PhishOpt生成攻击，9个智能体中4个检出率低于10%、恶意请求遵从率超45%。

[阅读原文](https://arxiv.org/abs/2610.31404)

## 内容

arXiv:2610.31404v1 Announce Type: cross
Abstract: Computer-use agents increasingly handle private information and act on users' behalf across desktop and web applications, including email. Phishing therefore poses privacy and security risks that depend not only on whether agents recognize malicious messages, but also on how they respond. Existing phishing datasets were developed primarily for conventional detection, leaving agent susceptibility to persuasive malicious requests insufficiently characterized. To expose vulnerabilities that pre-existing datasets may miss, we introduce AgentPhishing, a benchmark for evaluating whether persuasive phishing attacks can evade detection and induce LLM email agents to comply with malicious requests. We develop PhishOpt, which optimizes reusable email-generation skills against individual agents under fixed benchmark constraints and a realism constraint. We analyze the generated emails using Cialdini's persuasion principles to identify strategies associated with agent failures and use these findings to construct a universal generation skill. Our evaluation shows that agents can handle pre-existing phishing emails safely yet remain susceptible to attacks adapted to agent behavior, while in an AgentPhishing evaluation of nine agents, four exhibit phishing-detection rates below $10\%$ and malicious-request compliance rates above $45\%$. These results highlight the limits of inferring agent safety from conventional phishing evaluations and the need to assess how agents respond to persuasive malicious requests.
