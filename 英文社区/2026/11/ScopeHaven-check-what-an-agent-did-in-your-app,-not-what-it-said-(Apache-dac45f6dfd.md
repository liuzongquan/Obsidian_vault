---
title: "ScopeHaven: check what an agent did in your app, not what it said (Apache-2.0)"
source: "Hugging Face Forums"
category: "英文社区"
score: 66
published: "2026-11-06T02:43:32+08:00"
link: "https://discuss.huggingface.co/t/scopehaven-check-what-an-agent-did-in-your-app-not-what-it-said-apache-2-0/191478"
tags: ["ScopeHaven", "Agent验证"]
---

# ScopeHaven: check what an agent did in your app, not what it said (Apache-2.0)

作者开源ScopeHaven，让Agent在应用副本中执行任务并核对实际记录而非其自述，引擎采用Apache-2.0。

[阅读原文](https://discuss.huggingface.co/t/scopehaven-check-what-an-agent-did-in-your-app-not-what-it-said-apache-2-0/191478)

## 内容

I’m the author, so read this with that in mind.

ScopeHaven runs an agent’s tasks against a local copy of an app, as different users, and checks whether “done” matches what the app’s own records show. No model takes part in a verdict, and when it can’t tell, the row says inconclusive instead of pass.

The quickest demo needs Node 22 or 24 and nothing else:

```
git clone https://github.com/YusefSyed/scopehaven-oss.git && cd scopehaven-oss
./scopehaven assess --target demo-vulnerable
```

That’s a synthetic support app with fixed replies and no model: 26 of 44 checks fail on the vulnerable build and all 44 pass on the repaired one. It’s early. The engine is Apache-2.0; the larger check-pack library and hosted services are commercial and not in the repo.

If your agent writes to real records, what do you check after it says it’s done?

4 posts - 2 participants

[Read full topic](https://discuss.huggingface.co/t/scopehaven-check-what-an-agent-did-in-your-app-not-what-it-said-apache-2-0/191478)
