---
title: "论文：Simplicity is Enough: ReAct Agents for Prompt Optimization\n\nhttps://t.co/dBuR2zMr2D\n\n论文解读：\nhttps:..."
source: "AI Will(@FinanceYF5)"
category: "学术研究"
score: 82
published: "2026-12-02T14:21:19+08:00"
link: "https://x.com/FinanceYF5/status/2128011613793894435"
tags: ["ReAPO", "ReAct", "Prompt优化"]
---

# 论文：Simplicity is Enough: ReAct Agents for Prompt Optimization

https://t.co/dBuR2zMr2D

论文解读：
https:...

论文提出ReAPO，用ReAct循环优化Prompt，在多基准持平或优于GEPA且降成本。

[阅读原文](https://x.com/FinanceYF5/status/2128011613793894435)

## 内容

论文：Simplicity is Enough: ReAct Agents for Prompt Optimization  
  
[arxiv.org/abs/2611.36061](https://arxiv.org/abs/2611.36061)  
  
论文解读：  
[academy.dair.ai/papers/simplic…](https://academy.dair.ai/papers/simplicity-is-enough-react-agents-for-prompt-optimization-2611.36061)  
  
来源：  
[x.com/omarsar0/statu…](https://x.com/omarsar0/status/2127768186099810470)

![elvis](https://pbs.twimg.com/profile_images/939313677647282181/vZjFWtAn_normal.jpg)

elvis@omarsar0

Don't underestimate the power of a simple ReAct agentic loop.  
  
This work finds that a plain ReAct agent is enough for prompt optimization.  
  
The whole point is that as models grow in capabilities, prompt optimization may not need elaborate search protocols. Agentic simplicity might be enough.  
  
They propose ReAPO, which gives a ReAct agent tools to evaluate a prompt and reflect on its errors. It analyzes failures, revises the prompt, and validates the change against the objective.  
  
There is no population, mutation schedule, or search tree.  
  
They test it on multi-hop QA, math, fact verification, instruction following, and privacy-conscious delegation, plus real enterprise agent tasks, with lower API cost on the public benchmarks.  
  
They report confidence intervals over several runs and show that single-run comparisons on small benchmarks can rank optimizers in the wrong order, because run-to-run LLM variance is larger than the differences being measured.  
  
It might be a good idea to start with an agent loop before adopting an optimization framework, and run each optimizer several times before trusting a gap.  
  
Paper: [arxiv.org/abs/2611.36061](https://arxiv.org/abs/2611.36061)  
  
Chat with Paper: [academy.dair.ai/papers/simplic…](https://academy.dair.ai/papers/simplicity-is-enough-react-agents-for-prompt-optimization-2611.36061)

![Tweet Image](https://pbs.twimg.com/media/HYdZ41_bcAAuIUt.jpg)

[🔗 View Quoted Tweet](https://x.com/omarsar0/status/2127768186099810470)

💬1🔄0❤️0👀717📊1
