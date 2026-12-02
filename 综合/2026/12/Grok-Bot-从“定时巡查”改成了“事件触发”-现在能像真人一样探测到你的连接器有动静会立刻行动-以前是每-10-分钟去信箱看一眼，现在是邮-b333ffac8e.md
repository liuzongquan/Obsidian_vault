---
title: "Grok Bot 从“定时巡查”改成了“事件触发”\n\n现在能像真人一样探测到你的连接器有动静会立刻行动\n\n以前是每 10 分钟去信箱看一眼，现在是邮递员到了直接按门铃\n\n而且更省用量：\n\n以前靠 cr..."
source: "小互(@imxiaohu)"
category: "综合"
score: 68
published: "2026-12-02T06:50:38+08:00"
link: "https://x.com/xiaohu/status/2127898195640607045"
tags: ["Grok Bot", "事件触发", "MCP"]
---

# Grok Bot 从“定时巡查”改成了“事件触发”

现在能像真人一样探测到你的连接器有动静会立刻行动

以前是每 10 分钟去信箱看一眼，现在是邮递员到了直接按门铃

而且更省用量：

以前靠 cr...

Grok Bot由cron定时轮询改为事件触发，连接器有动静即行动并减少无效模型推理消耗。

[阅读原文](https://x.com/xiaohu/status/2127898195640607045)

## 内容

Grok Bot 从“定时巡查”改成了“事件触发”  
  
现在能像真人一样探测到你的连接器有动静会立刻行动  
  
以前是每 10 分钟去信箱看一眼，现在是邮递员到了直接按门铃  
  
而且更省用量：  
  
以前靠 cron（定时任务）每隔一段时间触发一次模型推理，只为去 MCP（连接外部应用的接口）问一句“有没有新消息”。大部分时候答案是“没有”，这些推理就白花了。  
  
现在由事件主动推送，这部分浪费没了  
  
建议你直接让 [@bot](https://x.com/bot) 帮你把这个配置好

![Grok Bot](https://pbs.twimg.com/profile_images/2087219239275069440/KW6C403V_normal.jpg)

Grok Bot@bot

Grok Bot now acts as soon as an event happens.  
  
A prospect replies, an invoice gets paid, a teammate Slacks you, and Bot starts work right away instead of checking your apps on a schedule.

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2127821559096344576/vid/avc1/1920x1080/4ZpdL988skvXJZVn.mp4?tag=29)

[🔗 View on Twitter](https://x.com/bot/status/2127825509849743636/video/1)

[🔗 View Quoted Tweet](https://x.com/bot/status/2127825509849743636)

💬64🔄21❤️276👀68629📊96
