---
title: "TRAE 个人助理限免一周，实测感觉编程PA时代来了！"
source: "向阳乔木推荐看"
category: "综合"
score: 72
published: "2026-11-02T11:26:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzAwODIyOTQ4Mw==&mid=2649448692&idx=1&sn=d1839d56183347efb45fdf0a5fce20d3"
tags: ["TRAE宝", "Personal Agent", "Codex Dots"]
---

# TRAE 个人助理限免一周，实测感觉编程PA时代来了！

作者实测TRAE新版个人助理TRAE宝，支持跨平台上下文与并行任务，类比Codex Dots与Claude Duet。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzAwODIyOTQ4Mw==&mid=2649448692&idx=1&sn=d1839d56183347efb45fdf0a5fce20d3)

## 内容

原创 向阳乔木 2026-11-02 11:26 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=995db45d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FJFYs9xQHMpQqK7enYmDB7kNviaCJoJUmmHDxWVkz6fDvEn8UOUhzeHVQmMr3TsGSKO6GO8rN4Gu2oXScIfkNujpmnjJ6wWfmUBw4bnVDz2tM%2F0%3Fwx_fmt%3Djpeg)

**AI Agent 的下一个瓶颈，就是人类自己。**

AI 能够同时完成的任务越来越多，人类管理这些任务的注意力却没有同步增长。

给大家看下我的 Codex 项目，每次想找到某个项目迭代，都要翻好久。

OpenAI 推出 Dots 后可缓解这个问题，但目前优化的不好，项目会话能轻松搞定的事，Dots 反而搞不定。

![图片展示的是Codex项目中关于“QMReader site”密钥被限制只能跟特定模型对话的聊天记录。记录中提到该密钥限制导致7个模型全部返回403，且在DeepSeek上，Magpie链路上的模型一个都没用到。还提及了对“QMReader site”密钥的修改情况，以及对DeepSeek、goldensee-v4.1-flash、opencode-go等模型的测试结果。该图片与上下文提到的每次想找到某个项目迭代都要翻好久，以及对Codex项目管理开发的讨论相关。](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a32acaa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FJFYs9xQHMpSKlWFljFXpvFcvAyg0zvskP8FVKSFCfUPpAhK40Od7jWepgCSib9gpDhRgHH0T3XghsHu8z8rZib52vRbyteh8iaBcX8HvoPN4ao%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

**为啥不能通过一个主 Agent 实现所有项目的管理开发？**

DeepSeek 团队最近提出Super-agent 构架，也是来源于类似观察。

**人注意力相当有限，通常只能跟进 3~5 个活跃 Session 。**

> [<https://mp.weixin.qq.com/s/zoS7GlReWPhfCjENGxXCdg>](https://mp.weixin.qq.com/s?__biz=MzY4NzM3MTkxOQ==&mid=2247483844&idx=1&sn=1e93a1f1dc5ae0996f9c45794b896495&scene=21#wechat_redirect)

其实，大家都意识到了类似问题。

所以 Grok bot 添加了主 Bot，OpenAI Codex 推出了 Dots，Claude Code 推出了 Duet。

这类工具一般叫 Personal Agent。

最近 TRAE 也推出了专属于开发者的个人助理（Personal Agent）- **TRAE 宝。**

个人觉得名字不重要，但大家想解决的问题高度一致：

**让 Agent 从单次会话中解放出来，成为一个能够长期运行、跨平台保持上下文、并行推进任务的连续实体**。

以国内最容易访问的 TRAE 为例，讲讲有了编程 PA 后的新开发体验。

> 官网下载：<https://www.trae.cn/>

## 全局助理

下载或更新最新版 TRAE 后，“新建任务”下面有个图标叫 “TRAE 宝” 。

这是一个全局 AI 助理，能自定义名字，比如我改名叫“狂暴气息”，点击 2，会展示一个卡片。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4078322a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FJFYs9xQHMpRerylTTqDrSRlFuicfaz0AiaPx6pHxY42f9wPODibCFVy6Ir51EF3tib0PxCwzmHAjzU0l9FH6jibyZtCv83H94rm3UEFQicAByJibGo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可绑定飞书或微信，哪怕不用打开 TRAE ，也可以发起任务。

![图片展示的是TRAE全局AI助理的IM连接设置界面。界面上方显示“IM连接”，说明连接后可通过IM向助理发起任务并跟进结果。下方有飞书和微信的图标，均显示已绑定状态，右侧有“解绑”选项。再往下是“保持唤醒”和“完全访问”开关，前者开启电脑唤醒以接收消息，后者开启完全访问减少对话确认，两个开关均处于开启状态。该图片与上文提到的可绑定飞书或微信，且在微信可发起任务等内容相呼应。](https://wechat2rss.bestblogs.dev/img-proxy/?k=552290cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FJFYs9xQHMpQ8eCrBLh22zXkaLTvKBW2t8EibbsIchZhhGX9sqqQ6OvxES9eNKjuJE2d8eRIVhD8GNtAYxIgL4Xgkpgiae4skJ2t1XnuxDmBpE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

比如在微信，让它查下我的 Github 仓库的用户反馈。

![图片展示的是TRAE宝在微信中查询GitHub PR的对话界面。用户提问“查询下github PR，看哪些需要修复或合并，直接给我结果”，TRAE宝回复了相关信息。显示33个仓库、103个open PR，可合并29个，需修复35个，待决策39个，且列出了可直接合并、需要修复、待决策的PR详情。该图片与上文提到的TRAE宝可绑定飞书或微信，发起任务，如查询GitHub仓库用户反馈等内容相呼应，直观呈现了其功能。](https://wechat2rss.bestblogs.dev/img-proxy/?k=15cba0d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FJFYs9xQHMpS02ISDbnynFqIHWLu03MqImUn9rezTXugQEh52q7Es5b62N7I5UgvuPr1HCObDnr4iacbW1jQKBCljXPB5GbGsJwRdDYHEyJS4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

查询我开发的 Obsidian 插件的下载量。

![这张图片展示了名为“狂暴气息”的AI助理的查询结果页面，内容是对11个Obsidian插件仓库（含1个浏览器扩展）的统计信息。页面显示社区市场总下载约2.94万次，GitHub Release累计下载约7.6万次，其中Qiaomu-reader和Qiaomu-irs的下载量合计占总下载量的约63%。表格中列出了多个插件的名称、版本、社区下载量、GitHub资产数量、Star数及最新版下载量，包含Qiaomu Reader、Qiaomu AI RSS等多个插件，还标注了部分插件的最新更新时间，比如book Reader Legacy是9月07日的最后一次更新。](https://wechat2rss.bestblogs.dev/img-proxy/?k=9bd6f0f0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FJFYs9xQHMpTfKc7H7WNnCQq7mQN5MROZuibrcFXmyIqNJIZArl7jfnGYBEHeEauCf5CQvhmNXGlRMJEyshP4yAVOcd2OacPuWpLw9yonbLfM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 全局助理开发体验

任何任务，只需要跟全局助理说就行，再也不用费劲找项目 Session 对话了。

也不用反复介绍项目背景，它能准确理解你说的是哪个项目，支持跨项目并行开发，聊的越多越懂你。

比如最近，我把喜欢的播客节目都做成了网站，比如张小珺商业访谈录、42 章经、AI 炼金术等。

![图片展示了“中文播客精读站·本地预览”界面，每站独立端口，精读在后台持续生成，刷新可看到新内容（需重新构建）。界面中有多个播客网站图标及名称，如张小珺商业访谈录、42章经、晚点聊LateTalk等，每个网站名称后还标注了篇精读数量及RSS链接。该图片与上文提到的“把喜欢的播客节目都做成了网站”相呼应，直观呈现了这些网站的本地预览情况。](https://wechat2rss.bestblogs.dev/img-proxy/?k=f11278fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FJFYs9xQHMpQWGNW8CrzcsZJqg6SrBfstfV1wdNfUapBHWLtjCSCyiazOh7TWbCXjJdoDVujc3XpMpML67Z3JJ18kc5aIpGSz82wmfXEbH3AE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

每个网站都对应了一个项目文件。

之前想迭代，我需要找到项目文件夹，新建会话提需求。

有了编程 Personal Agent 后，我只需跟 TRAE 宝说：

> 42 章经播客网站你觉得还可以加什么功能，让用户体验更好？

它马上就知道我指的是哪个网站项目，启动本地预览开发。

![图片展示了TRAE宝与用户在42章经播客网站项目开发中的对话。用户询问42章经播客网站还能加什么功能，TRAE宝回复可优化网站功能，如增加用户评论、优化搜索功能等。接着用户让TRAE宝启动本地预览开发，TRAE宝表示已启动并附上链接。最后用户询问42章经播客功能建议，TRAE宝给出多项建议，如优化搜索功能、增加用户评论等。图片直观呈现了TRAE宝在项目开发中与用户沟通的场景，与上下文介绍的编程Personal Agent开发体验相契合。](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd036439&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FJFYs9xQHMpRJ295V6ibT3L4H3xedgP7drgXnCpdO860icWWkVialZFeDmxBr2VXqnlWARJScjIBqUFgAAs7oGjgJKEzdUuyCr7CJMiaQW28jweE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

完全不用我从零解释，也不需要复杂的提示词和上下文，像跟一个真人程序员话说感觉一样。

**同一个会话中，提多个不同开发任务也不会上下文污染。**

比如，先说先让它修 qiaomu-reader 的 Bug，又让它写一个定时任务查 umami 流量统计。

![图片展示了TRAE宝与用户在开发任务中的对话。用户先让TRAE宝修复qiaomu-reader的bug，随后又要求其写一个定时任务查umami流量统计。TRAE宝在修复bug后，告知已解决并可CI跑绿，还提供了修复后的GitHub PR检查结果。之后，TRAE宝根据用户需求，详细说明了umami每日Top10流量日报的任务安排，包括执行时间、API验证信息、执行脚本等，体现了其在开发任务中的高效处理能力。](https://wechat2rss.bestblogs.dev/img-proxy/?k=838375df&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FJFYs9xQHMpSWiaWKMCLiawfxmyH8qsMRZJKJSJHwn0CGLfGkDQnykjXkj4mo9feT4rxJsriciaobexDXxUx0cZOTyDteNNsPibLlTR2nxGkOz7OU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 项目专属助理

除了全局助理，每个项目也可以创建专属助理。

它面向本地开发任务，更了解上下文，同样支持任务自动拆分执行、跨任务分析，你只需要负责目标和决策，其他都不用操心。既省心，效果又好。

**创建方法**：新建项目或点击左侧项目名后，默认进入该项目专属的 TRAE 宝对话界面。

![图片展示了TRAE宝界面中“qiaomu - simpleui”项目的专属助理对话框。左侧为项目专属助理菜单，有“项目专属助理”“产品化空间分析”“clipper”“优化优先级”等选项。右侧对话框中，助理询问项目专属助理有什么功能值得借鉴，下方显示了“clipper 可靠性功能分析”“流媒体实现现状”“看 Kindle 型号”等项目任务。该图片与文档中介绍项目专属助理创建方法及拿Kindle开发项目举例的内容相关，直观呈现了专属助理的界面及功能。](https://wechat2rss.bestblogs.dev/img-proxy/?k=fdf34bce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FJFYs9xQHMpSBdiakJqurJ5Jzl1BeQESIeQs1ARetqHztMhcZGibsJErNma51LoAU5puAnL1hCnIianuY5Srf4LCBkzKUkXsg8vl4icgNpw817sQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

拿我的一个 Kindle 开发项目为例，背景是这样：

亚马逊离开中国后， Kindle 国内没了在线书店，下载安装图书变的很不方便。

最近让 AI 把 Kindle 越狱，基于 KOReader 和 SimpleUI 开发一套无线传书和 RSS 阅读系统。

开源地址：<https://github.com/joeseesun/qiaomu-simpleui>

之前的 Kindle 是十多年前买的 PaperWhite 3，速度稍微有点慢。

所以，我又买了一个二手的 Kindle PaperWhite 5，安装了上面的定制系统后。

我还想给它加上 AI 辅助阅读功能，最好支持流式输出。

先让它搜索最佳实践，输出开发方案，然后执行开发。

![图片展示的是优化AI辅助阅读功能的界面。上方显示“优化AI辅助阅读功能，搜索最佳实践”。界面中“TRAIE”部分有思考内容及过程，提到了解当前项目的AI辅助阅读功能，再搜索最佳实践，已读取2次文件，执行了3条指令。下方“搜索范围优化”弹窗中，P0（推荐）选项被勾选，其内容为流式输出 + 结果缓存 + 测试/快速失败，感知提升最大，改动集中在client/actions两个文件夹。该图片与上下文介绍的AI辅助阅读功能优化相关，展示了具体操作界面。](https://wechat2rss.bestblogs.dev/img-proxy/?k=4246b307&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FJFYs9xQHMpTpL4klwX8UL78VLnNAPt0r38icUJz3CUVvXa0nM4icF9qD3wPXBPrxia26rDrB5eeynaZT5dfzibmtmAjkfsBsJlpSlmD2AEa5fVI%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

为实现 AI 功能，让它参考 qiaomu-clipper ，但这是另一个项目，不在这个项目文件夹中。

它会派出一个 Agent 去执行。

我完全不用关心这个项目路径，Agent 会自动找到、读源代码，并给出学习建议。

![图片展示的是项目专属助理与用户关于“qaomu-clipper”项目的对话。用户询问项目中有哪些功能值得借鉴，项目专属助理回复了上层动画、取消、回退、回复等操作及代码分析，并给出三个优先项和移植难点。助理还提到今日阅读笔记、clipper的AI理解+摘录+AI补充等值得借鉴之处。该图片与上下文紧密相关，直观呈现了项目专属助理的功能及与用户交流的场景。](https://wechat2rss.bestblogs.dev/img-proxy/?k=c945b1c0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FJFYs9xQHMpQUMr7MdhGwdhW815ibpnViaPpzVbzwBzvfeWfdQL5URnhpKOhLE8lFSpYFpzLwvPuhc5DKwwtocLL0Jib845x9Ss92LXj47W0cGE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

随着你开发的产品越来越多，很多功能其实可以复用。

想借鉴时，只需知道项目名称，其他工作都能让项目专属助理去搞定。

完全不用自己拆任务、切会话、盯进度、拼结果。

**在一个会话中完成所有工作，这更符合人性，因为“懒是第一生产力”。**

另外，仅需关注一个会话，有效减少注意力切换，就能把更多精力放在产品体验设计上。

比如 Kindle 上输入 API key 很麻烦，我跟它讨论出的方案很巧妙：**生成一个二维码，手机扫码打开网页配置。**

![图片展示的是Kindle上“乔木 AI 设置”界面。界面上方显示“乔木 AI 设置”及IP地址，下方有“服务”选项卡，列出多种AI服务，如DeepSeek、Kimi（Moonshot）、通义千问等，还有“自定义接口”和“去获取 API Key”按钮。下方是“API Key”区域，显示已保存的Key。底部有“测试连接”和“保存到 Kindle”按钮，下方提示已保存到Kindle并关闭配置页。该图片与文档中介绍Kindle输入API key的方案相关，展示了实际操作界面。](https://wechat2rss.bestblogs.dev/img-proxy/?k=334a38c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FJFYs9xQHMpToFHdiaUc2iaXrNVb5r1dGGMdvjUpUHROHSCAGntHEvsicYvM4ew5TmM8UElSV9M7oktdhFaTU7tBkxsNnbYicCGvwoxo0NxSwjsA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

最终实现效果如下。

![图片展示的是Kindle上输入API key的体验界面。界面中显示“给AI文本打水印：能检测，但一改写就废”，并介绍了OpenAI的EU文本溯源方案。下方有“翻译”“总结要点”“补充背景”“出题考考我”“自己提问”“关闭”等选项，其中“自己提问”选项被白色箭头指向。该图片与文档中介绍TRAE宝在Kindle上输入API key的巧妙方案相呼应，直观呈现了实际操作界面。](https://wechat2rss.bestblogs.dev/img-proxy/?k=046ed96a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FJFYs9xQHMpQMXvsO6CibwsUB9YfqUjuveSIJ0bFBA65bu1DZMn75u9Seaibpsg1ONlFtj7d255iad3pcLfFXKuHWCvEbDIqN6X6oCr9RUACFzk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

上面是 TRAE 宝的实际体验，更多 TRAE 的功能介绍：

> [<https://mp.weixin.qq.com/s/JnGKhOVdltDATbG6o9ueMQ>](https://mp.weixin.qq.com/s?__biz=MzAwODIyOTQ4Mw==&mid=2649448612&idx=1&sn=0fbf8dd442488a032f0bd0522c890c4d&scene=21#wechat_redirect)

不过当前版本只支持本地任务（本地设备、本地项目），希望早点开放云端任务和移动端能力。

## 写在后面

我感觉，有了 TRAE 宝后，普通用户的开发体验越来越好了。

非常有“当老板”的爽感：

**你只需安排任务，哪怕提供的上下文不全，任务要求颠三倒四。**

这个 Personal Agent 都能很好的理解、执行。

AI Coding 前两年解决的是“会不会写”。

现在解决的问题是如何让 AI Agent 持续理解你的开发工作。

一个会话搞定一切，而背后复杂的跨项目记忆与子 Agent 调度，你都不用操心。

**让你从忙碌的调度员，变回做判断的那个人。**

BTW：这个新功能从 10 月 29 日开始限免一周。

所有从 TRAE 宝入口发起的任务全免费，抓紧时间蹬啊，朋友们。

能读到这里都是乔帮主铁杆，求三连！拜谢。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=743d0979&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzAwODIyOTQ4Mw%3D%3D%26mid%3D2649448692%26idx%3D1%26sn%3Dd1839d56183347efb45fdf0a5fce20d3)
