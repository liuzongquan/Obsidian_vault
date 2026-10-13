---
title: "router lives in the harness, not a gateway, bc the harness knows the task\n\nblog: https://t.co/k9b306..."
source: "Harrison Chase(@hwchase17)"
category: "综合"
score: 80
published: "2026-10-14T00:16:08+08:00"
link: "https://x.com/hwchase17/status/2110041909284745578"
tags: ["LangChain", "模型路由", "成本降64%"]
---

# router lives in the harness, not a gateway, bc the harness knows the task

blog: https://t.co/k9b306...

LangChain CEO 提出路由应放在 harness 而非网关，并引用实验显示路由后单线程中位成本降 64%。

[阅读原文](https://x.com/hwchase17/status/2110041909284745578)

## 内容

router lives in the harness, not a gateway, bc the harness knows the task  
  
blog: [langchain.com/blog/how-to-bu…](https://www.langchain.com/blog/how-to-build-a-model-router-in-the-harness)[x.com/neil\_xbt/statu…](https://x.com/neil_xbt/status/2109979966859510156)

![NeilXbt](https://pbs.twimg.com/profile_images/2060131227756072962/s8DV8v8L_normal.jpg)

NeilXbt@neil\_xbt

LangChain gave its coding agent three models and a router.  
  
Open SWE, their open-source coding agent, now sends each thread to the cheapest model likely to finish the job.  
  
they tested it on 973 threads, half routed and half always on GPT-6 Astra.  
  
median cost per thread: $0.94 against $2.61. that's 64% lower.  
  
threads ending in a merged PR: 29.2% routed, 27.3% on Astra. LangChain's p-value for that gap is 0.49.  
  
the router sent 56% of threads to the balanced model, 34% to the fast one and 10% to the performance one.  
  
they also tried always using the fast model. that test ended within a day, because engineers reported low output quality.  
  
LangChain's own caveats: the control was the most expensive model, and the router is a proof of concept.  
  
Which three models would you put in the tiers?

![Tweet Image](https://pbs.twimg.com/media/HUcamoyXQAAzkKa.jpg)

[🔗 View Quoted Tweet](https://x.com/neil_xbt/status/2109979966859510156)

💬10🔄3❤️20👀1779📊11
