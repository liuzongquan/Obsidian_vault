---
title: "On-Policy Self-Distillation Does Not Require Verified Privileged Information"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 81
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.35936"
tags: ["OPSD", "自蒸馏", "特权信息"]
---

# On-Policy Self-Distillation Does Not Require Verified Privileged Information

实验表明在线策略自蒸馏不要求特权轨迹答案正确，而SFT在错误轨迹上训练会显著变弱。

[阅读原文](https://arxiv.org/abs/2611.35936)

## 内容

arXiv:2611.35936v1 Announce Type: new
Abstract: On-policy self-distillation (OPSD) trains a large language model on its own rollouts, with targets produced by the same model (as a teacher), while conditioned on \textit{privileged information}. The privileged information is typically \textit{verified} reference solutions or reasoning trajectories. In this focused contribution, we investigate whether the privileged trajectory must be correct (i.e., conclude with a correct answer). Our experiments on text-only and vision-language mathematical reasoning render the correctness of privileged trajectories from a (larger) expert mostly inconsequential for OPSD, suggesting that an OPSD student benefits from the expert's more advanced reasoning even when incorrect. The same, however, does not hold for supervised fine-tuning: SFT-ing on incorrect expert trajectories yields significantly weaker students than training on correct ones. To explain this asymmetry, we probe the teacher's training signal and find that correct and incorrect contexts produce nearly the same per-token update directions, diverging mainly on the final answer tokens, which carry little of the loss.
