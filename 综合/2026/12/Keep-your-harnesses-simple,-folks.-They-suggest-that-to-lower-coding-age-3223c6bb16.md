---
title: "Keep your harnesses simple, folks.\n\nThey suggest that to lower coding-agent bills, it may be worth s..."
source: "elvis(@omarsar0)"
category: "综合"
score: 80
published: "2026-12-04T22:33:02+08:00"
link: "https://x.com/omarsar0/status/2128860130443981000"
tags: ["harness成本", "SWE-bench Lite", "Pi"]
---

# Keep your harnesses simple, folks.

They suggest that to lower coding-agent bills, it may be worth s...

开发者解读论文：固定模型时不同 Agent harness 成功率接近，但成本差异大，Claude Code 达 Pi 的 2.1 倍。

[阅读原文](https://x.com/omarsar0/status/2128860130443981000)

## 内容

Keep your harnesses simple, folks.  
  
They suggest that to lower coding-agent bills, it may be worth switching harnesses while keeping the model.  
  
The team ran eight models in Claude Code, Codex, and Pi on SWE-bench Lite and Terminal-Bench.  
  
For a fixed model, success rates barely moved across harnesses. However, cost moved a lot.  
  
With Claude Fable 5 on Terminal-Bench 4.0, Claude Code cost 2.1x as much as Pi, with no statistically detectable difference in success.  
  
The bulk of that extra cost comes from the system prompt, tool definitions, and context that get re-sent on every call. That includes definitions of tools the model never uses.  
  
Pi has four tools and sat on the cost-success Pareto frontier on every benchmark. Turning on subagents in Codex tripled cost on Terminal-Bench 2.0 with no gain in success.  
  
[arxiv.org/abs/2612.05657](https://arxiv.org/abs/2612.05657)  
  
Chat with Paper: [academy.dair.ai/papers/harness…](https://academy.dair.ai/papers/harnesstax-how-much-does-the-harness-matter-for-coding-agents-2612.05657)

![Tweet Image](https://pbs.twimg.com/media/HYs7AZTb0AAzDFs.jpg)

💬78🔄7❤️76👀5569📊84
