---
title: "这两天逆向玩上瘾了，又逆向了最新的 Claude Design。没想到 GPT-6.1 Sol 接上 Claude Design （最新 Artifacts 里面那个版本）的 Skill 后，设计能力..."
source: "宝玉(@dotey)"
category: "人工智能"
score: 74
published: "2026-10-12T11:12:57+08:00"
link: "https://x.com/dotey/status/2109482425722057154"
tags: ["Claude Design", "GPT-6.1 Sol", "BaoCut"]
---

# 这两天逆向玩上瘾了，又逆向了最新的 Claude Design。没想到 GPT-6.1 Sol 接上 Claude Design （最新 Artifacts 里面那个版本）的 Skill 后，设计能力...

作者逆向Claude Design的Skill并集成到开源项目BaoCut，称GPT-6.1 Sol接上后设计能力明显提升。

[阅读原文](https://x.com/dotey/status/2109482425722057154)

## 内容

这两天逆向玩上瘾了，又逆向了最新的 Claude Design。没想到 GPT-6.1 Sol 接上 Claude Design （最新 Artifacts 里面那个版本）的 Skill 后，设计能力有很大提升，可能因为 Claude Design 会默认使用 Claude Design System Skill。  
  
本来我做 BaoCut 只想做一个专注于视频剪辑的 Agent，结果把 Claude Slides 和 Claude Design 也给加进去了。  
  
都说做产品经理克制很重要，但有时候好东西就忍不住加进去，知易行难，我还得继续修行。  
  
理论上来说，可以把 Claude Design 和 Claude Slides 作为 Skill 的，但是没办法支持编辑修改和标记，所以先只是集成到 BaoCut 中。  
  
当然 baocut 是开源的，skill 和前端代码你都看的到：  
Design Skill 相关 commit：[github.com/JimLiu/baocut/…](https://github.com/JimLiu/baocut/commit/7aa049e8)  
  
如果你只是想试试，可以下载 baocut 或者本地运行，使用你本机 agent cli（比如 codex），会话的时候选一下 design skill。  
  
当然 baocut 最强大的还是视频相关的功能，比如你可以用本地模型去转录，基于转录结果去翻译字幕，生成切片等等。  
  
[baocut.com](https://baocut.com)

![Tweet Image](https://pbs.twimg.com/media/HUZiCzxWAAAcPIb.jpg)![Tweet Image](https://pbs.twimg.com/media/HUZiJd9W0AEv39h.jpg)![Tweet Image](https://pbs.twimg.com/media/HUZiXBkXIAAwYk1.jpg)![Tweet Image](https://pbs.twimg.com/media/HUZi-u5XcAATMNP.jpg)

![宝玉](https://pbs.twimg.com/profile_images/561086911561736192/6_g58vEs_normal.jpeg)

宝玉@dotey

用 REA 小试牛刀逆向了 Claude Slides 的 Slides 编辑器，几乎完整功能。（图1）  
  
我的用法很简单，不一定是最佳实践，仅供参考：  
  
1. 先去 Claude Slides 上把核心的脚本和样式表下载下来（图2）  
2. 按照 REA 官网的说明让 Codex 安装 REA  
3. 使用 REA Skill 去逆向混淆后的代码（图3）  
4. 用不了太久就能有一个目录结构不错的代码，但其实里面还挺乱的  
5. 然后再用 Claude Code 5.5 去重写了一遍就变成结构良好类型完整的代码了  
  
至于提示词，我没有直接逆向，而是换了个思路，先做个 Slides，然后在对话里面，说我要做一个 slides skill，让它帮我实现一个，要做的跟它的一样好，这样子出来的提示词，和原始的提示词肯定不一样，但是做出来的效果没什么差别。（图4是我用同样方法问 Claude Dashboard 的提示词）  
  
完整的代码参考：[github.com/JimLiu/baocut/…](https://github.com/JimLiu/baocut/commit/b8585e0c8d7a82bdee9f0ed019cf6edb075e41c1)

![Tweet Image](https://pbs.twimg.com/media/HUUyueaWEAI3toM.jpg)![Tweet Image](https://pbs.twimg.com/media/HUUy907WkAAijNk.jpg)![Tweet Image](https://pbs.twimg.com/media/HUUzbPCXkAAoJUl.jpg)![Tweet Image](https://pbs.twimg.com/media/HUU2D_4WcAAM2DJ.jpg)

[🔗 View Quoted Tweet](https://x.com/dotey/status/2109151666020794711)

💬9🔄0❤️27👀2558📊11
