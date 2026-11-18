---
title: "Towards Reliable Local Security Agents: Verifiable Post-Training for Linux Privilege Escalation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.17673"
tags: ["PrivEsc-LLM", "Linux提权", "本地安全Agent"]
---

# Towards Reliable Local Security Agents: Verifiable Post-Training for Linux Privilege Escalation

提出两阶段后训练把4B小模型变为本地Linux提权Agent，20轮预算下成功率达93.3%。

[阅读原文](https://arxiv.org/abs/2603.17673)

## 内容

arXiv:2603.17673v3 Announce Type: replace-cross
Abstract: LLM agents are increasingly important in security, yet leading systems are typically closed-source and cloud-hosted, limiting reproducibility and their use with sensitive data. This creates a need for small, local models that can perform security tasks under strict resource constraints, though effective methods for developing them remain underexplored. In this paper, we address this gap by proposing a two-stage post-training recipe that turns a small local language model into a security agent. To this end, we focus on Linux privilege escalation as a representative setting to systematically study the training of local models, as the task is automatically verifiable and requires multi-step interactive reasoning. Using an experimental setup that mitigates benchmark leakage, we post-train a small 4B model in two stages: supervised fine-tuning on traces from procedural privilege-escalation environments, followed by reinforcement learning with verifiable rewards. On a held-out benchmark of 12 Linux privilege-escalation scenarios, supervised fine-tuning nearly doubles the baseline success rate under a tight budget of 20 interaction rounds, and subsequent reinforcement learning improves our model, PrivEsc-LLM 4B, to 93.3% success, ahead of all other evaluated models that fit a single consumer GPU. At the same time, its expected inference cost per successful escalation is more than 80x lower than that of Claude Opus 4.7. Our findings show that small local models can be adapted to complex security tasks. We document the challenges involved and offer guidance for transferring this recipe to other settings.
