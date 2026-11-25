---
title: "SecondChance: Benchmarking Reliable Error Recovery in AI Agents"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 84
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31586"
tags: ["SecondChance", "错误恢复", "Agent基准"]
---

# SecondChance: Benchmarking Reliable Error Recovery in AI Agents

发布SecondChance智能体错误恢复基准，最佳模型无辅助恢复率仅16%。

[阅读原文](https://arxiv.org/abs/2611.31586)

## 内容

arXiv:2611.31586v1 Announce Type: new
Abstract: AI agents make errors while they act, and their reliability depends on what they do afterwards. Existing recovery benchmarks mostly inject faults, involve no user and score whether the task is eventually completed, so they cannot show whether an agent undid its own silent error, told the user, or faced an error that could not be fixed. We introduce SecondChance, an error checkpoint dataset and evaluation harness that profiles and measures error-recovery behaviour of AI agents. The errors are natural: they come from agents' own task attempts in $\tau^2$-bench, BFCL and AppWorld. Different agents then resume from the same checkpoints under one of four conditions: no assistance, an error notice, the error location, or repair guidance. We measure error correction, task success, policy compliance, preservation of environment state, repair durability and cost. We evaluate 12 models under all four conditions in 5,760 continuations. Recovery is rare: across its environments, the best model completes only 16% of recoveries unaided and 27% with repair guidance. Correcting is not recovering: with repair guidance, Llama-3.3-70B corrects 26% of $\tau^2$ errors but completes none, and 40 of 84 successful AppWorld continuations leave the error in place. SecondChance exposes these differences that task success alone cannot capture.
