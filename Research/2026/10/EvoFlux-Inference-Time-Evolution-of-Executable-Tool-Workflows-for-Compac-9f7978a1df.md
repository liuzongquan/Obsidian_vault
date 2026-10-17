---
title: "EvoFlux: Inference-Time Evolution of Executable Tool Workflows for Compact Agents"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2606.12674"
tags: ["EvoFlux", "工具调用", "MCP-Bench"]
---

# EvoFlux: Inference-Time Evolution of Executable Tool Workflows for Compact Agents

EvoFlux在推理时用执行错误进化修复小型模型的工具调用计划，MCP-Bench成功率从约3%升至17-24%。

[阅读原文](https://arxiv.org/abs/2606.12674)

## 内容

arXiv:2606.12674v2 Announce Type: replace
Abstract: Small language models (1.5B-4B parameters) offer low-cost, low-latency tool use but often produce plausible plans that fail during execution due to unavailable tools, missing arguments, or broken dependencies. We introduce EvoFlux, an inference-time search method that repairs tool plans through an evolutionary loop over structured graphs of tool calls and dependencies. EvoFlux executes candidate plans against live tool servers and uses execution errors to guide targeted edits, including replacing tools, correcting parameters, inserting missing steps, and removing redundant ones. On held-out MCP-Bench tasks spanning 28 live servers and 250 tools, EvoFlux improves execution success from roughly 3% to 17-24% across four small planners. SFT and SFT+DPO trained on the same 177 demonstrations and 624 preference pairs match or underperform the zero-shot baseline, while ReAct reaches higher peaks on stronger planners at 4-20x greater planner-token cost per solved task. Execution-guided inference-time repair reliably improves small tool-using agents when supervision is limited.
