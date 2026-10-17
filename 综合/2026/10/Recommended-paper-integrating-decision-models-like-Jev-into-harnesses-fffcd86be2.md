---
title: "Recommended paper integrating decision models like Jev into harnesses."
source: "elvis(@omarsar0)"
category: "综合"
score: 84
published: "2026-10-18T00:35:57+08:00"
link: "https://x.com/omarsar0/status/2111496448013725697"
tags: ["决策模型", "成本降14.2%", "4B蒸馏"]
---

# Recommended paper integrating decision models like Jev into harnesses.

论文提出JevAgentHarness与AgentDecision-4B，仅在高置信度时用小模型决策，工具调用成本降14.2%且不改变500任务结果。

[阅读原文](https://x.com/omarsar0/status/2111496448013725697)

## 内容

Recommended paper integrating decision models like Jev into harnesses.

![DAIR.AI](https://pbs.twimg.com/profile_images/1643277398522187778/31dedbLo_normal.jpg)

DAIR.AI@dair\_ai

Must-read paper integrating decision models like Jev into harnesses.  
  
They distilled an open 4B decision model, mostly from Jev's answers on the agent's own states, that beats Jev inside that agent and is much cheaper to run.  
  
Their harness, JevAgentHarness, sends each routine choice to the decision model and uses its answer only when the confidence clears a threshold fitted on the agent's own trajectories. Below the threshold, the LLM decides as usual. With the fitted threshold, tool and argument cascades cut cost by 14.2% without changing the outcome of any of 500 tasks. A fixed threshold of 0.5 lost 21.5 points.  
  
They also train AgentDecision-4B on states the agent reaches after its own mistakes, with Jev's answers as labels. On tasks unlike its training data, the agent solved 91.5% with it and 82.0% with Jev. On familiar tasks, 4B models trained this way made agents 81.1 to 89.0% cheaper and up to 2.5 times faster while staying within 3 points of success.  
  
Paper: [academy.dair.ai/papers/jevagen…](https://academy.dair.ai/papers/jevagentharness-benchmarking-deploying-and-training-decision-models-that-share-c-2610.21412)

![Tweet Image](https://pbs.twimg.com/media/HU2KnkVaIAAZeTn.jpg)

[🔗 View Quoted Tweet](https://x.com/dair_ai/status/2111496216567742892)

💬0🔄1❤️1👀1648📊1
