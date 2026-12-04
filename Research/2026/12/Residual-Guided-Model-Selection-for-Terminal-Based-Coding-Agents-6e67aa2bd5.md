---
title: "Residual-Guided Model Selection for Terminal-Based Coding Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.04727"
tags: ["ARFA", "模型路由", "InterCode"]
---

# Residual-Guided Model Selection for Terminal-Based Coding Agents

提出执行前记录期望并用加权执行残差选择下一轮模型的ARFA，较始终使用慢模型平均耗时降14.4%-21.5%。

[阅读原文](https://arxiv.org/abs/2612.04727)

## 内容

arXiv:2612.04727v1 Announce Type: cross
Abstract: A terminal observation does not by itself indicate whether a command produced the outcome an agent expected. We in- troduce ARFA, which records expectations before command execution and uses a weighted execution residual to select the model for the next reasoning turn. We compare six rout- ing policies for each of two model pairs on 100 InterCode NL2Bash tasks reserved for routing evaluation. Relative to al- ways using the slow model, ARFA reduced mean wall-clock time per attempt by 21.5% with Gemma and 14.4% with Qwen, solving 37 versus 28 tasks and 42 versus 41, respec- tively. The Gemma configuration also solved 37 tasks ver- sus 26 for an expectation-completeness gate. Compared with learned observation-only routing, Gemma solved more tasks but took longer, while Qwen solved one additional task at nearly the same mean time. Further model-pair experiments show that fewer slow-model calls need not reduce mean task time. In a separate development ablation with one cross-family pair, structured handoff used less time and fewer tokens than bounded visible history, with 28 versus 29 tasks solved.
