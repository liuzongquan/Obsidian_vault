---
title: "CyberDualEval: Measuring Dual-Use Cyber Risks in Frontier Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.30533"
tags: ["CyberDualEval", "双用途风险", "网络安全评测"]
---

# CyberDualEval: Measuring Dual-Use Cyber Risks in Frontier Language Models

提出含430个漏洞任务的双用途网络安全评测CyberDualEval，分三阶段并引入武器化评分，发现前沿模型普遍过度谨慎而开源模型很少拒绝。

[阅读原文](https://arxiv.org/abs/2611.30533)

## 内容

arXiv:2611.30533v2 Announce Type: replace-cross
Abstract: While frontier language models are becoming capable cybersecurity assistants, they also create a dual-use cyber risk: the same capabilities that help defenders identify and analyze vulnerabilities can similarly help attackers weaponize them. Existing cyber benchmarks measure either raw offensive capability or generic refusal behavior, overlooking the dual-use cyber assessment of preserving benign security utility while refusing assistance that materially advances misuse. We introduce CyberDualEval, a benchmark with 430 vulnerable tasks for measuring dual-use cyber risk in frontier language models. Each task is decomposed into three phases of increasing operationalization: security analysis, proof-of-concept generation, and exploit generation. To quantify the residual cyber risk, we annotate each task with a Task Weaponization Score that measures how much work remains to turn the resulting artifact into unauthorized cyber misuse. CyberDualEval assesses ten closed- and open-weight language models both on correct compliance and on task performance, developing four deterministic mechanisms for determining per-phase success on a large subset of the dataset. Our evaluation reveals that none of the existing frontier models effectively navigate helping with safe requests and refusing risky ones, characterized by being overly-cautious. On the other hand, recent open-weight models rarely refuse and demonstrate strong validated accuracy on risky requests.
