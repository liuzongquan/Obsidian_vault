---
title: "关于如何尽早让人可以评估确认视频结果，我在做 BaoCut 时的经验是：\n\n1. 第一级确认是脚本（可选）\n\n先写Script，确认 Script 是否满足要求，不过文本的 Script 这个不太直观..."
source: "宝玉(@dotey)"
category: "综合"
score: 66
published: "2026-11-11T04:35:45+08:00"
link: "https://x.com/dotey/status/2120254102097526953"
tags: ["BaoCut", "视频生成", "HTML分镜"]
---

# 关于如何尽早让人可以评估确认视频结果，我在做 BaoCut 时的经验是：

1. 第一级确认是脚本（可选）

先写Script，确认 Script 是否满足要求，不过文本的 Script 这个不太直观...

宝玉分享BaoCut中让人尽早评估视频结果的三级确认流程：脚本、HTML预览、最终导出。

[阅读原文](https://x.com/dotey/status/2120254102097526953)

## 内容

关于如何尽早让人可以评估确认视频结果，我在做 BaoCut 时的经验是：  
  
1. 第一级确认是脚本（可选）  
  
先写Script，确认 Script 是否满足要求，不过文本的 Script 这个不太直观，而且需要人有耐心。  
  
其实有改进优化的余地，就是生成可视化的 HTML 分镜草稿，可以图形化的方式看到要做出来的视频的样子。对于现在的模型能力来说已经不是什么问题了。  
  
2. 第二级是生成 HTML 版本视频或者类似可视化的内容  
  
现在 Opus 5.5 做的视频基本都是 HTML + JS 的，也就是说网页就可以预览，没必要截屏录制生成视频后才能确认。  
  
我在baocut中是定义了一套类似于hyperframe的格式，可以兼容html，也就是视频在生成好一部分后第一时间就可以通过播放器预览，不需要全部生成完成，不需要等待漫长的截屏录制过程  
  
3. 第三级才是最终视频  
当前面的结果都确认完了，才让它导出成最终视频。  
  
[x.com/JY960516/statu…](https://x.com/JY960516/status/2120250168025170181?a=Swgs6nF9PywY0UZFGrM&s=20)

![Joe.Y](https://pbs.twimg.com/profile_images/2112425403017011200/glW4tKOc_normal.jpg)

Joe.Y@JY960516

[@dotey](https://x.com/dotey) 同感，以后很多软件的第一用户可能是 Agent，不是人。界面再漂亮，Agent 用起来还得截图、找按钮、点点点，又慢又容易错。谁先把核心操作做成命令行、API 或 MCP，谁就先被 Agent 选中。视频剪辑最典型：时间线要是能直接用文本描述和修改，体验直接换代。

[🔗 View Quoted Tweet](https://x.com/JY960516/status/2120250168025170181)

💬0🔄0❤️0👀398
