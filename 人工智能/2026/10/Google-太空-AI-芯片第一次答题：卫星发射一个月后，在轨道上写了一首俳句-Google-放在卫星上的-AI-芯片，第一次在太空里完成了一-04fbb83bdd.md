---
title: "Google 太空 AI 芯片第一次答题：卫星发射一个月后，在轨道上写了一首俳句\n\nGoogle 放在卫星上的 AI 芯片，第一次在太空里完成了一次完整的提问和回答。Google CEO Sundar..."
source: "宝玉(@dotey)"
category: "人工智能"
score: 82
published: "2026-10-31T01:24:18+08:00"
link: "https://x.com/dotey/status/2116219659544399897"
tags: ["Project Suncatcher", "轨道TPU", "太空算力"]
---

# Google 太空 AI 芯片第一次答题：卫星发射一个月后，在轨道上写了一首俳句

Google 放在卫星上的 AI 芯片，第一次在太空里完成了一次完整的提问和回答。Google CEO Sundar...

宝玉转述谷歌卫星上TPU首次在太空完成完整问答，用Gemma 4写俳句回传，并解析后续辐射散热测试计划。

[阅读原文](https://x.com/dotey/status/2116219659544399897)

## 内容

Google 太空 AI 芯片第一次答题：卫星发射一个月后，在轨道上写了一首俳句  
  
Google 放在卫星上的 AI 芯片，第一次在太空里完成了一次完整的提问和回答。Google CEO Sundar Pichai 10 月 30 日发推说，团队从地面把指令发到轨道，启动 TPU，跑完提示词，收回了第一份完整回复：一首俳句。  
  
这颗卫星属于 Google 的 Project Suncatcher（“捕光者”计划），研究能不能把 AI 算力搬到太空，用太阳能供电。Google 给的理由是，在合适的轨道上，同一块太阳能板的发电量最多能到地面的 8 倍，而且几乎不间断。地面数据中心现在最缺的就是电。  
  
卫星是 Google 和卫星公司 Planet 合作造的，10 月 1 日搭 SpaceX 的拼车发射任务 Transporter-18 升空。据《纽约时报》此前报道，上面装了 4 颗 TPU，设计寿命约一年。  
  
升空后几周，团队按清单逐项给主机和 TPU 上电，跑了一些简单的机器学习测试。这周走到了“Hello World”这一步。程序员写第一个程序，惯例是让它输出“Hello World”，意思就是跑通了。  
  
过程是这样的：卫星经过地面站上空时，团队把提示词传上去，让星上的 Gemma 4 写一首关于身处太空的俳句。卫星飞过挪威斯瓦尔巴群岛时，把诗传回了地面：  
  
Blue marble below  
Data streams in silent grace  
Starlight feeds my core.  
  
大意是：脚下是蓝色弹珠（指地球），数据在寂静中流淌，星光喂养着我的核心。最后一句说的正是这个计划要验证的事：靠阳光供电跑 AI。之后团队又让它写了几首太空主题的打油诗，还让它汇报设备的运行状态。  
  
这首诗说明，芯片扛过了火箭发射的剧烈震动，在轨道上能开机、加载模型、算出结果、再把结果传回地面。Google 称这是“数据中心级 TPU”在轨道上的第一次 AI 回复。在太空跑大模型本身不算首次：英伟达投资的创业公司 Starcloud 去年 12 月就用卫星上的 H100 显卡跑过 Gemma，还训练了一个小模型。这次是 Google 自家芯片第一次过这一关。  
  
更难的部分在后面。太空辐射会让芯片算错甚至损坏，散热也比地面麻烦，真空里没有空气帮忙带走热量。Google 接下来要测 TPU 在冷热交替和辐射下能不能稳定干活。下一个节点是 2027 年发射两颗互相连通的卫星。  
  
对普通用户来说，这件事短期内不会影响你用的 AI 服务。按 Google 去年发布计划时的测算，要等发射价格降到每公斤 200 美元以下，大概 2030 年代中期，太空数据中心的成本才可能和地面数据中心的电费打平。  
  
原文：Sundar Pichai 推文（[@sundarpichai](https://x.com/sundarpichai)，2026 年 10 月 30 日）  
Google 博客：[blog.google/innovation-and…](https://blog.google/innovation-and-ai/models-and-research/google-research/project-suncatcher-satellite-response/)

![Sundar Pichai](https://pbs.twimg.com/profile_images/2051799620062429184/AL8CoAUG_normal.jpg)

Sundar Pichai@sundarpichai

A ‘hello world’ milestone for Project Suncatcher 🚀  
  
After launching our prototype satellite a few weeks ago, we’ve now successfully sent a command up to orbit, booted up the TPU, ran the prompt, and received our first complete response back on earth - a haiku!

[Your browser does not support the video tag.](https://video-s.twimg.com/amplify_video/2116214727835828224/vid/avc1/1920x1080/pEIO6vAh51GKep_W.mp4?tag=29)

[🔗 View on Twitter](https://x.com/sundarpichai/status/2116214866444943853/video/1)

[🔗 View Quoted Tweet](https://x.com/sundarpichai/status/2116214866444943853)

💬15🔄5❤️51👀14872📊17
