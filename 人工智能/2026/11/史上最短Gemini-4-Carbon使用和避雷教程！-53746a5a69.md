---
title: "史上最短Gemini 4 Carbon使用和避雷教程！"
source: "卡尔的AI沃茨"
category: "人工智能"
score: 72
published: "2026-11-20T11:22:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247513977&idx=1&sn=0e09bcc6595d8e4433d137200aa0eb76"
tags: ["Gemini 4 Carbon", "Antigravity", "swarm"]
---

# 史上最短Gemini 4 Carbon使用和避雷教程！

博主实测 Gemini 4 系列模型，列出 Antigravity 中 swarm 派发降级、Orchestrator 缓存清零等问题及两条提示语。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3MTk3NzYzNw==&mid=2247513977&idx=1&sn=0e09bcc6595d8e4433d137200aa0eb76)

## 内容

卡尔的AI沃茨 2026-11-20 11:22 新西兰

史上最短系列第10期！今天盘Gemini4全系列模型避雷，用2个提示语把Antigravity从垃圾框架救回来。

先说系列，

1️⃣ Hydrogen对标隔壁Claude Haiku，GPT Luna，速度能到175-200tokens每秒，价格低，写作文风拉爆gpt九条街。

2️⃣新发的Neon相当Opus5.5和6.2 Sol，做代码动画，动效或者UI都能追上Opus5.5，还带原生听觉。目前问题是缓存做太烂，实际能用额度低，好就好在平时回答不会像gpt那样说天书，拒答概率也低。

3️⃣ 比较重叠的是Argon和carbon，相当于Fable5.2和6.2 Astra，定位上Carbon是Argon的替代。仔细用这两代模型去对比的话，会发现Carbon更偏向coding模型，Argon在做一些设计，文风思路会更发散。

然后就是用Gemini4遇到的坑！

Antigravity，屎山中的屎山，用之前一定要先修修补补，不过产品负责人已经松口说能接到其他Agent里了。

1️⃣ swarm

本来是让多个Agent同时运行。但现在拉出来的subagent默认会用你当前对话同款模型，如果用的carbon，直接喜提额度消失术，外加模型骗人概率加100%，carbon会假装已经完成了，给我汇报进度。swarm还会出现派发的时候降级到旧版的3.x模型。

提示语1

```

写入全局规则：

调用/swarm派Gemini 4 Hydrogen并行处理，只提交原始发现，判断和结论由主模型做；开工前按工作量派3到4执行加1个检查，派出后查日志确认没被换成旧版，每人只写自己的 swarm/<任务名>/<角色>/ 目录；执行员每条发现必须附文件行号或URL加原文摘句，找不到就写未找到；单个执行员15分钟没产出或报错就算掉线，它的进度文件转给别人续做。

```

2️⃣Orchestrator

在同一个会话里动态切换规划模型Carbon和Argon和执行模型Hydrogen。接近纯Carbon成功率，少用24%额度，快19%。但是每次切模型缓存就清零。单用Carbon命中率能到92%，Orchestrator规划之后掉到81%，额度烧特快了4-5倍

提示语2

```

写入全局规则：

默认整段会话只用一个模型。用Orchestrator时，规划只在开头做一次，计划一次写全再批准；执行阶段不追问不插话，追问会强制切回规划模型；只有测试连挂两次才切回规划，一次会话切模型不超过 3次。系统提示、工具清单和长素材放在最前面，整场不改，新内容只往后加。

```

还有一个坑特明显，Google自己说1M token，在agy里自动压缩常卡在256k左右，我测试过128k早期上下文就忘了，上到300k后开始流口水了。

模型是追上来了，体验也跟上啊，

我100刀Ultra都准备好了。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=c5dfd947&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3MTk3NzYzNw%3D%3D%26mid%3D2247513977%26idx%3D1%26sn%3D0e09bcc6595d8e4433d137200aa0eb76)
