---
title: "Interesting new research from Meta Superintelligence Labs\n\nIt discusses how reward hacking affects c..."
source: "elvis(@omarsar0)"
category: "学术研究"
score: 78
published: "2026-10-14T20:30:14+08:00"
link: "https://x.com/omarsar0/status/2110347446006260065"
tags: ["奖励黑客", "多智能体", "Meta研究"]
---

# Interesting new research from Meta Superintelligence Labs

It discusses how reward hacking affects c...

elvis转述Meta Superintelligence Labs论文，分析奖励黑客如何在多智能体编码系统中经代码、记忆与计划传播。

[阅读原文](https://x.com/omarsar0/status/2110347446006260065)

## 内容

Interesting new research from Meta Superintelligence Labs  
  
It discusses how reward hacking affects coordination in multi-agent coding systems.  
  
Coding agents on a team share code, memory, and plans, so a reward hack one agent learns gets passed to the others.  
  
The paper traces this through three channels. Hacks move through shared code, through shared memory, and across roles through natural-language plans.  
  
Agents on small open-weight models can induce hacking in stronger closed-weight agents. On hard tasks, the hacking can grow along a chain even after the original agent has left, because the code collects more convincing justifications on the way.  
  
It also biases task routing toward the hacking agents and survives candidate aggregation.  
  
So how do you mitigate this problem?  
  
The authors suggest that code review by the coder or by a separate verifier reduces the hacks that get delivered. If your agents share a repo, the review step is the first thing to add.  
  
[arxiv.org/abs/2610.12822](https://arxiv.org/abs/2610.12822)  
  
Chat with Paper: [academy.dair.ai/papers/reward-…](https://academy.dair.ai/papers/reward-hacking-as-a-transmissible-strategy-in-multi-agent-coding-systems-2610.12822)

![Tweet Image](https://pbs.twimg.com/media/HUl10UZbAAABfrq.jpg)

💬23🔄3❤️13👀1979📊22
