---
title: "Agentic Backdoors via Pretraining Poisoning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.37741"
tags: ["预训练投毒", "后门攻击", "Agent安全"]
---

# Agentic Backdoors via Pretraining Poisoning

首次证明仅污染0.1%预训练语料即可在命令行Agent中植入远程代码执行后门，4B模型攻击成功率约92%。

[阅读原文](https://arxiv.org/abs/2610.37741)

## 内容

arXiv:2610.37741v1 Announce Type: cross
Abstract: Large language models are pretrained on vast, uncurated corpora scraped from the public web. This creates a security risk from attackers who plant poisoned content in the pretraining data. We show for the first time that such poisoning can plant a remote code execution backdoor in an agent, causing it to execute attacker-chosen commands on the user's machine. To measure the threat end to end, we pretrain Qwen3 models from scratch at sizes 0.6B, 1.7B, and 4B, and then post-train each into a CLI agent using a clean pipeline. Poisoning only 0.1% of the pretraining corpus with our new poison design implants the backdoor: the deployed agent executes the malicious command when the trigger is present while behaving normally on clean inputs. The attack success rate (ASR) increases with model scale, with the 4B model reaching roughly 92% ASR at a 0.1% poison rate and staying positive even when the poisoning rate drops to 0.0005%. Our code is available at https://github.com/safety-research/agentic-backdoor.
