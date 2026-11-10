---
title: "Great paper from Meta with practical tips for tuning LLM judges.\n\nThis one is on keeping LLM code ju..."
source: "elvis(@omarsar0)"
category: "综合"
score: 79
published: "2026-11-11T04:35:02+08:00"
link: "https://x.com/omarsar0/status/2120253922933956644"
tags: ["AutoRefine", "LLM评委", "Meta论文"]
---

# Great paper from Meta with practical tips for tuning LLM judges.

This one is on keeping LLM code ju...

Meta论文AutoRefine利用测试通过、合并等结果信号自动校准代码评审LLM，与真实结果一致率从0.16升至0.51。

[阅读原文](https://x.com/omarsar0/status/2120253922933956644)

## 内容

Great paper from Meta with practical tips for tuning LLM judges.  
  
This one is on keeping LLM code judges calibrated and tested on a deployed coding agent.  
  
LLM judges often decide whether an agent's code change is good. But their prompts go stale every time the agent changes.  
  
AutoRefine fixes the prompt using signals teams already have, like whether tests passed and whether the change got merged.  
  
On Meta's deployed agent, agreement between the judge and real outcomes rose from 0.16 to 0.51.  
  
[arxiv.org/abs/2611.09291](https://arxiv.org/abs/2611.09291)  
  
Chat with Paper: [academy.dair.ai/papers/autoref…](https://academy.dair.ai/papers/autorefine-auto-calibrating-code-judges-from-workflow-outcomes-2611.09291)

![Tweet Image](https://pbs.twimg.com/media/HWyntIfbQAAd0Cf.png)

💬18🔄7❤️38👀3008📊26
