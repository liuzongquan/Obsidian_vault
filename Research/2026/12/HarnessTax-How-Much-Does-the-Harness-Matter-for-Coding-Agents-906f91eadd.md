---
title: "HarnessTax: How Much Does the Harness Matter for Coding Agents?"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 85
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05657"
tags: ["HarnessTax", "Claude Code", "编码智能体成本"]
---

# HarnessTax: How Much Does the Harness Matter for Coding Agents?

系统评测8个模型在Claude Code、Codex、Pi三种harness上的成本与成功率，发现harness对成功率影响小、对成本影响大。

[阅读原文](https://arxiv.org/abs/2612.05657)

## 内容

arXiv:2612.05657v1 Announce Type: new
Abstract: Every coding agent runs a model inside a $\mathit{harness}$, yet we lack a principled understanding of what the harness adds and which of its components matter. We present the first systematic study of how production coding-agent harnesses and their individual components affect cost and success rate, and examine where the harness adds cost and when it changes what a model can solve. We evaluate eight models in three production harnesses (Claude Code, Codex, Pi) on four benchmarks: SWE-bench Lite, Terminal-Bench 2.0 and 4.0, and Terminal-Bench Science 0.1. For a fixed model, the harness has little effect on success rate but a much larger effect on cost, which we call the harness tax. With Claude Fable 5 on Terminal-Bench 4.0, for example, Claude Code costs $2.1\times$ as much as Pi, with no statistically detectable gap in success rate. Pi, with only four tools, is on the cost-success Pareto frontier on every benchmark. Models also perform competitively outside their provider's harness, often at a lower cost. Much of the extra cost comes from the system prompt, tool definitions, and accumulated context that the harness re-sends with every model call, including definitions of tools the model never calls. Success rates rarely differ significantly across harnesses. When they do, part of the gap comes from system-level features such as handling large image inputs. We also modify five components one at a time to isolate the effects of harness design choices. Enabling subagents in Codex, for instance, increases the cost by $3.0\times$ on Terminal-Bench 2.0 without improving the success rate. HarnessTax is a step toward understanding how each harness component affects cost and success rate, and we hope it guides future research on what matters in a coding-agent harness.
