---
title: "Cancerous Backdoor Attack: Gradual Activation via Invisible Tokens and A Stage Controller"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.12644"
tags: ["后门攻击", "隐形token", "推理腐蚀"]
---

# Cancerous Backdoor Attack: Gradual Activation via Invisible Tokens and A Stage Controller

提出Cancerous后门攻击，用隐形token与阶段控制器使LLM推理逐步被腐蚀，仅看答案准确率难以检测。

[阅读原文](https://arxiv.org/abs/2610.12644)

## 内容

arXiv:2610.12644v1 Announce Type: cross
Abstract: Backdoor Attacks on Large Language Models (LLMs) typically follow a trigger-response pattern, where satisfying a trigger condition activates a single terminal behavior. However, this single-point backdoor activation does not explore attacks in which malicious behavior develops gradually through multiple intermediate stages before reaching the terminal activation stage. We present Cancerous Backdoor Attack, that gradually corrupts an LLM's reasoning over a sequence of interactions by leveraging invisible tokens and a stage controller. Specifically, invisible tokens provide hidden stages to the model without appearing in the user's visible request and the stage controller tracks the attack's progression during inference to realize gradual activation. We evaluate Cancerous Backdoor Attack across several reasoning datasets. The attack consistently produces gradual reasoning corruption across models and tasks. We compare Cancerous Backdoor Attack with prior backdoor attack baselines to demonstrate our proposed attack outperforms the baselines. Our results indicate that reasoning corruption can develop gradually before it becomes visible, making answer accuracy alone insufficient for detecting backdoor attacks.
