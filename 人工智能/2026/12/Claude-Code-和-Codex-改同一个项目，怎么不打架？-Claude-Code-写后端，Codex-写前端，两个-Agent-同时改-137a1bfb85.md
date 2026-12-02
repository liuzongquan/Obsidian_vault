---
title: "Claude Code 和 Codex 改同一个项目，怎么不打架？\n\nClaude Code 写后端，Codex 写前端，两个 Agent 同时改一个仓库：要么抢同一个文件，要么抢同一个端口，各自改得..."
source: "宝玉(@dotey)"
category: "人工智能"
score: 70
published: "2026-12-03T04:03:09+08:00"
link: "https://x.com/dotey/status/2128218433359606181"
tags: ["Claude Code", "Codex", "多Agent编排"]
---

# Claude Code 和 Codex 改同一个项目，怎么不打架？

Claude Code 写后端，Codex 写前端，两个 Agent 同时改一个仓库：要么抢同一个文件，要么抢同一个端口，各自改得...

宝玉分享Claude Code与Codex协作改造同一仓库的编排方案，涉及worktree隔离与流程关卡。

[阅读原文](https://x.com/dotey/status/2128218433359606181)

## 内容

Claude Code 和 Codex 改同一个项目，怎么不打架？  
  
Claude Code 写后端，Codex 写前端，两个 Agent 同时改一个仓库：要么抢同一个文件，要么抢同一个端口，各自改得都对，合到一起却跑不起来。上一期搭好的编排器还只是样板间。  
  
Erwin 第二篇文章讲怎么把它变成能真开工的车间，分四关：编排器怎么指挥 Agent，隔离到什么程度才够，流程该定多死，权限怎么收。  
  
结论是：代码交给程序，怎么干交给模型；先做 ACP 驱动、worktree 隔离和流程关卡，沙箱等团队大了再加。

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2128218012322865152/vid/avc1/1920x1080/z6G7IRSWpTVEBLjW.mp4?tag=29)

[🔗 View on Twitter](https://x.com/dotey/status/2128218433359606181/video/1)

[Your browser does not support the video tag.](https://video.twimg.com/amplify_video/2128218059676479488/vid/avc1/1920x1080/muVx9bK0aVqHNzFp.mp4?tag=29)

[🔗 View on Twitter](https://x.com/dotey/status/2128218433359606181/video/2)

![Erwin](https://pbs.twimg.com/profile_images/2105496647035990016/LZZVMW9Q_normal.jpg)

Erwin@ErwinWu000

Part 1 just crossed 500K views! Yet if you only wire up those basics, all you have is JUST A DEMO TOY.  
  
Part2 shows you the real engineering philosophies to take your orchestrators to REAL PRODUCTION. [x.com/i/article/2127…](https://x.com/i/article/2127766374751825920)

[🔗 View Quoted Tweet](https://x.com/ErwinWu000/status/2128133510900883789)

💬7🔄2❤️6👀1416📊7
