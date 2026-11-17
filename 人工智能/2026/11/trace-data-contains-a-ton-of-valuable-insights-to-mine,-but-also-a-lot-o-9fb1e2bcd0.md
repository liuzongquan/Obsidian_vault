---
title: "trace data contains a ton of valuable insights to mine, but also a lot of sensitive data you need to..."
source: "Harrison Chase(@hwchase17)"
category: "人工智能"
score: 68
published: "2026-11-18T02:25:00+08:00"
link: "https://x.com/hwchase17/status/2122757916398862740"
tags: ["LangSmith", "trace治理", "权限控制"]
---

# trace data contains a ton of valuable insights to mine, but also a lot of sensitive data you need to...

LangChain CEO Harrison Chase介绍通过默认记录trace但限制输入输出可见性等方式实现负责任的trace数据治理。

[阅读原文](https://x.com/hwchase17/status/2122757916398862740)

## 内容

trace data contains a ton of valuable insights to mine, but also a lot of sensitive data you need to manage carefully  
  
these three new controls stack up nicely to enable responsible trace governance:  
- by default, trace everything to langsmith, but restrict access to inputs/ouputs. this lets people see number of calls, tools getting invoked, etc; but restricts any sensitive info  
- when a customer complains, get their permission and enable a small set of engineers to see inputs/outputs for their bad traces  
  
sounds simple/basic/boring, but security and governance is really important to get right for data like traces which can contain sensitive info!

![LangChain](https://pbs.twimg.com/profile_images/2028336270431453184/jRRpLAdG_normal.jpg)

LangChain@LangChain

We’re adding 3 new controls in LangSmith to help your team manage sensitive trace data.  
  
1️⃣ Control who can see trace inputs and outputs  
2️⃣ Manage team-by-team permissions with user groups  
3️⃣ Set trace-level access policies using metadata

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2122737082325987328/vid/avc1/1920x1080/gDhXxtuilXF7FfV2.mp4?tag=29)

[🔗 View on Twitter](https://x.com/LangChain/status/2122752224245793191/video/1)

[🔗 View Quoted Tweet](https://x.com/LangChain/status/2122752224245793191)

💬3🔄1❤️4👀1057📊3
