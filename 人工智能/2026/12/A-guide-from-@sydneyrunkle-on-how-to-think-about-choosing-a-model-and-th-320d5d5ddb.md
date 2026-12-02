---
title: "A guide from @sydneyrunkle on how to think about choosing a model and thinking level ⤵️"
source: "LangChain(@LangChainAI)"
category: "人工智能"
score: 72
published: "2026-12-03T01:20:41+08:00"
link: "https://x.com/LangChain/status/2128177546919657779"
tags: ["LangChain", "模型路由", "思考档位"]
---

# A guide from @sydneyrunkle on how to think about choosing a model and thinking level ⤵️

LangChain转发指南，分析模型规模与思考档位对成本、延迟和智能表现的影响。

[阅读原文](https://x.com/LangChain/status/2128177546919657779)

## 内容

A guide from [@sydneyrunkle](https://x.com/sydneyrunkle) on how to think about choosing a model and thinking level ⤵️

![Sydney Runkle](https://pbs.twimg.com/profile_images/1955622250629021696/WOrOq2Mw_normal.jpg)

Sydney Runkle@sydneyrunkle

as we've been working on building a model router, we've been thinking a lot about model choice and tuning thinking levels.  
  
it's common knowledge that as models get bigger (more parameters, e.g. luna → terra → sol → astra), they get smarter and cost more per token.  
  
thinking levels are less appreciated. the thinking level sets how many reasoning tokens a model spends before it answers. a higher level boosts intelligence (it can solve more complex problems, and solve them more reliably) at the cost of time and tokens. those reasoning tokens are billed as output, so the same model costs more per task on a higher setting even though its per-token price doesn't change.  
  
as you can see in the chart, the biggest jump in intelligence is generally from low to medium. for example, GPT-6.2 Sol gains 11.8 points while time to first token only goes from 2.3s to 3.6s. past medium it gains another 4.9 points, but cost per task goes from $0.41 to $1.01 and the first token takes up to 103s.  
  
it's tempting to reach for a smaller model on a higher setting when the intelligence score is comparable, like GPT-6.1 Terra on max vs Sol on medium (51.4 vs 52.4). BUT!! don't be fooled by Terra's lower per-token price. it uses about 4x the output tokens, so it costs $0.96 per task vs $0.41 for Sol, and its first token takes 192s vs 3.6s.  
  
my current thinking is to pick a capable (but not top tier) model on medium effort as a daily driver, upgrading to higher levels when work is async or more complex, and latency isn't an issue.

![Tweet Image](https://pbs.twimg.com/media/HYjNQiBa0AA5D7b.jpg)

[🔗 View Quoted Tweet](https://x.com/sydneyrunkle/status/2128176569910993244)

💬0🔄0❤️2👀1077
