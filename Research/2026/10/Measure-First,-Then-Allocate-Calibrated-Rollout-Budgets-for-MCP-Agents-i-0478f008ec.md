---
title: "Measure First, Then Allocate: Calibrated Rollout Budgets for MCP Agents in Reinforcement Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-22T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.28785"
tags: ["BRACE", "MCP智能体", "Rollout分配"]
---

# Measure First, Then Allocate: Calibrated Rollout Budgets for MCP Agents in Reinforcement Learning

提出Discord与BRACE，用奖励分歧评估MCP工具智能体并预测混合奖励组以分配rollout预算。

[阅读原文](https://arxiv.org/abs/2610.28785)

## 内容

arXiv:2610.28785v1 Announce Type: cross
Abstract: Training tool-using language models requires costly interaction, yet identical rewards within a rollout group provide no group-relative learning signal. We use reward disagreement to guide harness evaluation and the allocation of rollouts for policy training in Model Context Protocol (MCP) environments. We first introduce Discord, which tests harness edits using exact paired inference and decision-preserving early stopping: only disagreeing paired outcomes favor one harness over another. This insight motivates prospective allocation in BRACE (Bank-calibrated Rollout Allocation under Correlated Episodes). BRACE combines historical task evidence, uncertainty in task success rates, and a correlated reward model to forecast mixed-reward groups before allocating generation budget. Controlled harness experiments favor Discord, while live MCP experiments expose a retention-cost trade-off. At three Qwen3-VL model scales, BRACE exceeds the strongest plotted baseline peaks with fewer new training rollouts; historical-bank collection is counted separately. It also leads the compared methods on BFCL and NESTFUL without further training. Ablations probe the bank, estimator, and allocation score; prospective evaluation checks forecast calibration. These results support forecasting reward contrast before generation.
