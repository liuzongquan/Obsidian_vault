---
title: "Provenance-Aware Belief Updating in Human-AI Feedback Loops"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.13008"
tags: ["LQET", "信念更新", "溯源"]
---

# Provenance-Aware Belief Updating in Human-AI Feedback Loops

提出潜商证据训练LQET，让模型依据报告来源谱系而非报告数量更新信念，在受控基准上将新证据更新RMSE降低41%至44%，八轮转述后log-odds漂移减少89%至91%。

[阅读原文](https://arxiv.org/abs/2610.13008)

## 内容

arXiv:2610.13008v1 Announce Type: new
Abstract: In repeated human-AI interaction, a single observation can be quoted, summarized, and returned to a model as multiple reports, making repetition look like independent corroboration. We study whether language models can use supplied report lineage to update according to evidence provenance rather than report count. We introduce Latent Quotient Evidence Training (LQET), a relational objective that combines sparse Bayesian supervision with constraints that encourage stable predictions when reports add no new evidence and consistent updates to the same new evidence across relay histories. On a controlled binary benchmark, LQET reduces new-evidence update RMSE by 41-44% and log-odds drift after eight relay steps by 89-91% relative to task-only training across Qwen3-4B and Phi-4-mini, with three paired training seeds per backbone. The gains extend to a closed-loop simulation in which model confidence controls how many relayed reports re-enter the model's context in later rounds. By grounding belief updates in supplied provenance, LQET offers a route toward dynamic human-AI systems in which influence follows new evidence, not the number of times the same evidence returns.
