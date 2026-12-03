---
title: "Narrow monitoring and security carveout for compute use definitions"
source: "LessWrong（全站，包含非AI内容）"
category: "英文社区"
score: 74
published: "2026-12-04T06:01:32+08:00"
link: "https://www.lesswrong.com/posts/QH3hJZJ5E5r6aw7XL/narrow-monitoring-and-security-carveout-for-compute-use"
tags: ["算力治理", "白名单定义", "AI监管"]
---

# Narrow monitoring and security carveout for compute use definitions

LessWrong文章提出算力节奏管控的新活动类别"客户推理加窄范围监控与安全豁免"，以白名单方式界定可允许的AI公司行为。

[阅读原文](https://www.lesswrong.com/posts/QH3hJZJ5E5r6aw7XL/narrow-monitoring-and-security-carveout-for-compute-use)

## 内容

Many pacing proposals involve restricting some uses of compute. For instance, “compute caps” restrict use of compute for some restricted class of activities, such as “AI capabilities research”. “Deployment lags” might restrict use of recently trained AI models for “AI R&D tasks” or “anything except for safety testing”. In this post I quickly introduce a new class of activities that could be used in pacing: **“customer inference plus narrow monitoring and security carveout”.**

This is a nice category because it’s easier to adjudicate than more complex whitelists like [this](https://www.redwoodresearch.org/blog/how-should-we-define-capabilities). I also generally prefer whitelists to blacklists because I don’t work at an AI company so it’s hard for me to know whether my blacklists are comprehensive enough to block concerning activities, but I can reason fairly well about whether the items on my whitelist are all acceptable for an AI company to do, and if people think my whitelist is too narrow, they can just tell me activities that they’d like to add to the whitelist. 

Here’s the category:

* Serving customers (defined [here](https://pacing-ai.com/#supplement-c)). One subtlety is that you have to check that the AI company isn’t outsourcing work to customers, e.g., getting customers to generate RL environments for them.
* Misuse classifiers.
* Monitoring for security breaches including from rogue AIs. The AI company can only monitor for behaviors that immediately threaten or have already compromised the developer’s security, not other malign behaviours such as “doing a bad job on a math problem” or "reward hacking".
* Assessing, monitoring, or mitigating cybersecurity risks due to hardware or software vulnerabilities. This includes using models to perform pen tests, search for vulnerabilities, or produce patches to existing vulnerabilities. This doesn’t include implementing vulnerability patches that also improve other aspects of software functionality. This also does not include any activities that involve modifying the behaviours or capabilities of models, even if such behaviours are related to cybersecurity risks. So, training models to be better at cyber defense is emphatically disallowed, for instance.

  
  
[Discuss](https://www.lesswrong.com/posts/QH3hJZJ5E5r6aw7XL/narrow-monitoring-and-security-carveout-for-compute-use#comments)
