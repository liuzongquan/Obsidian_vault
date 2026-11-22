---
title: "腾讯混元深夜 Reddit AMA 回应一切｜我连夜用混元Hy4 flash干了三个真实任务"
source: "AI产品黄叔"
category: "人工智能"
score: 85
published: "2026-11-22T12:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODU1MzQzOQ==&mid=2451430850&idx=1&sn=51e7fae3edde9fa2cb8a69b97115980d"
tags: ["混元Hy4 flash", "Engram参数", "Reddit AMA"]
---

# 腾讯混元深夜 Reddit AMA 回应一切｜我连夜用混元Hy4 flash干了三个真实任务

KOL实测腾讯混元Hy4 flash，并转述团队Reddit AMA关于过度思考、Engram查表记忆与不刷榜的表态。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODU1MzQzOQ==&mid=2451430850&idx=1&sn=51e7fae3edde9fa2cb8a69b97115980d)

## 内容

原创 AI产品黄叔 2026-11-22 12:15 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dc6bbf47&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGnOvtQex4RiaOia959EnUYvsuVeA5syX86yVkHpusib7nicLTibpsL0PUENTToO7InQDuh0aZlags0oK1bcSQicZLARnibhiaQcT4x6iajQ%2F0%3Fwx_fmt%3Djpeg)

今天凌晨，AI 圈有场挺有意思的局。

姚顺雨带着腾讯混元团队，去海外硬核社区 Reddit（r/LocalLLaMA）搞了一场两小时的 AMA。

今天凌晨，AI 圈有场挺有意思的局。

　ㅤ

姚顺雨带着腾讯混元团队，去海外硬核社区 Reddit（r/LocalLLaMA）搞了一场两小时的 AMA。这也是混元团队第一次在海外开源社区直面全球开发者的追问。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a392e53&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGn9ybhF7lSCor4NxNC38TpHDlxxdMpdzjxicWOOyohDSwMD57q3ecsOomVX4J3snjnKbTmGldKicRZKjSeYKG0T7My1u13bbq9rQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

我把四十多个问答翻了一遍，老外问得很尖锐：芯片受限怎么追前沿？模型动不动“想太久”怎么治？为什么不公布老牌榜单跑分？以后还开不开源？

　ㅤ

最戳中我的，是他们对“过度思考”的坦白。

有网友问：旗舰模型有时推理链太长，能不能见好就收？团队回得很实在：后训练最难改的毛病就是过度思考。旗舰 Hy4 负责冲智力上限；而为了治这个毛病、让模型在日常高频任务里飞快跑起来，他们拿出了新武器——Hy4 flash。

　ㅤ

作为一个每月在 Agent 和 Skills 里烧掉上千美金 Token 的重度用户，我太有共鸣了。做复杂架构肯定上旗舰，但吃掉我们 80% 时间的其实是清邮箱、扒资料、跑工作流。干这点活要是每次都让旗舰模型“深度思考”五分钟，既慢又肉疼。

趁着 WorkBuddy 首发接入混元 4 Flash（11 月 30 日前限时免费），昨晚我拿三个从轻到重的真实任务测了个底朝天。先拎三条 AMA 干货，再看实测现场。

　ㅤ

# 一、凌晨那场 AMA，混元团队交了什么底？

　ㅤ

整场问答没有公关套话，最值得关注三个信号：

* ㅤ

  大模型继续扩容，端侧小模型已在路上：面对算力受限与友商卷参数，团队一方面靠扎实训练打出越级表现，另一方面明确下一代 Hy 模型会大幅扩容；同时本地玩家关心的 Hy4-mini、Flash-Lite 及面向 24GB 显存、M5 Max 的小模型已在路线图上，llama.cpp 适配也在推进。
* ㅤ

  64B“查表记忆”踩在 U 形曲线最优点：Hy4 flash 总参数 224B，每 Token 仅激活 12B，其中约 64B 是 Engram 参数——相当于挂在模型旁的“高速词典”，哈希查表只读内存、不算矩阵。实验发现 Engram 占总参约 1/3 时刚好落在计算效率最优的 U 形谷底，配合混合注意力直接把 KV Cache 压到旗舰 Hy4 的 1/6。
* ㅤ

  不刷饱和老榜，重点治“AI 味”：团队直言 GPQA、SWE-bench 等老榜已趋饱和，坚持不针对榜单刷分，转而用 WorkBuddy 里的 8 类真实办公活建了内部评测集 WorkIndex；同时正面认了“正在重点改掉模板味，让模型写得更像人类”。

# 二、单次干活 2 毛钱：快、准、省的账本

看一眼官方 API 价格表（每百万 Tokens），就明白它为什么敢叫“迄今最高性价比的混元模型”：

| 模型 | 输入（命中缓存） | 标准输入 | 标准输出 | 模态与上下文 |
| --- | --- | --- | --- | --- |
| Hy4 flash | 0.02 元 | 0.5 元 | 2 元 | 图文多模态 / 1M |
| Hy4（旗舰版） | 0.3 元 | 6 元 | 18 元 | 多模态 / 1M |

跑 Agent 最烧钱的就是多轮循环反复读上下文，缓存干到 2 分钱 / 百万 Token，基本等于白送。同时它通过自蒸馏 Hy4 加强化学习把端到端输出长度砍掉 50%，解码速度推到 150 tokens/s 以上——不仅单价低，还不说废话。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=9d79f23b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGlrBdE0UxycpVh3K5mXC7w7RISNJDfuAibM7btIYwpMPndAE8XWRdOct0h4RInTtsCtdgoskybfBK6K8ErcJadvlW812HrcPyF8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=f4dcc56a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGmxmhqhPabGBXqApuwWQ2Fy7Fgqxovibrf97VG7jT1VIEFkdPDcHeFQSlP40jc0w5lQibvzjz6vwdCyXTsFmzSQhJmUicLgITuPWs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

按官方评测口径，它在 WorkIndex 上综合得分反超 770B 的上一代 Hy4 preview，单任务成本约 0.2 元，仅为旗舰 Hy4 的 1/20、DeepSeek-V4.1-Flash 忙时 Max 档的 1/8。

在 85 位用户双盲测试里，它的满意度（2.79）紧贴 Claude Haiku 5.5（2.81），耗时全场最短，单任务成本不到 Haiku（4.73 元）的 1/18。腾讯内部像 WorkBuddy（耗时降 70%）、企微（提速 88%）、微信支付和王者荣耀研发（Token 省 40%～61%）都已拿它当主力。

　ㅤ

# 三、黄叔实测：在 WorkBuddy 里连派三单狠活

昨晚我在桌面端 WorkBuddy 切到 Hy4 flash，连测了三个平时真正在干的活：

　ㅤ

## （一）场景一：1分12秒扫完140封QQ邮件，救回一个过期域名

我的 QQ 邮箱常年塞满订阅和广告，重要邮件极易漏看。我直接敲了一句：

帮我查看我的qq邮箱，最近60天的邮件，有哪些值得关注的邮件，内容是啥

1 分 12 秒，它筛完 140 封邮件，拎出三件急事：第一条就让我惊出一身冷汗——域名 zaoxiaban.top 已于 11 月 18 日到期，逾期 2 天了；另外两封是待开票的咨询费确认单和微信流量主结算单（连今年起必须走后台传电子发票的新规都读出来了）。

　ㅤ

我追问「zaoxiaban.top 域名已到期 怎么续费」。1 分 02 秒，它直接画出「域名到期续费时间线」卡片，标出还在 30 天正常价宽限期（39 元/年），拖过 12 月 18 号进赎回期要上千块。光救回这个域名就回本了。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=98584767&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGnJonI5rNB5gB18avr5dvJa76w3Yy3hmgjGu43ZVk2SHH2TnqATsYQKMf1VBd055Fs0MQQtw3HWNV7WAzTemuQu16rPFXYAX4s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=3dbb79f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGm4iaVibh0x9GHkaVB5mjUY58Zp6aCAcOMtzvnY7UicWibddRWuH3mdytd1LoHjWQEkbDKgHu93dsWXRUam0tK0x3jSTc5J9RI1iaq0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

## （二）场景二：拆解抖音博主 147 条视频（21小时），自己修环境坑

　ㅤ

接着上强度：调“视频博主拆解”Skill 扒一位博主全部 147 条视频（约 21 小时），中途我临时改需求：

funasr改一下，用本地的qwen 0.7b的那个小模型

半路换底层依赖很容易崩，但 Hy4 flash 相当老练：自己翻出本机 Qwen3-ASR 环境，发现输出是“字级时间戳”没断句，主动写函数按标点聚合成句（8 秒音频 0.7 秒跑通）。

　ㅤ

跑批处理撞上沙箱“单轮删超 50 个文件强杀进程”的坑，它没停下来烦我，自己改成移入临时回收站绕过；随后分 25 批子 Agent 把 145 条有效视频的识别错词（如 Work Body→WorkBuddy）全校对完，生成带 5 个排序按钮的拆解站。连预览报 403，它一分钟就拉起本地 8899 服务搞定。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=05085e1d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGl5KufqeTL6TcbZbuBfdvlsevr13O7xjHAic3cloRmYicdT2icbzugnkpibkwAjMobvicicsd9xDB4C1icfDPDgnWcE3XyO94gR0rcApo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=93711cca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGlFGD47eMQkLq3bMqg9xgfsmfR06gBrQ8Bdia7DjWvNtRlnNmuEweXarqA5yIxpthusRWVS3HK1eyLVns9uhVFboMayBeHWicKfo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=e79c3bfe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fj5GjAevlWGkMmSRIMfCOYoe8BlbXpP8iboRhjnRdFN1EGm6b6f8XCvKvmp8BuhuPcDKiccVUnJy0fLFJgOB9WLZOFGrNbvlzzYk9popBfVOKw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

## （三）场景三：零外援单挑 54 分钟 YC 访谈解读视频

最后上一道超纲题。我做长视频的 interview-explainer-video Skill 平时默认调 Gemini 和 Opus 配合。这次丢进 54 分钟 YC 访谈（Ramp CEO 聊“百倍员工”），我下了条死命令：

这个skill里需要调用的模型，全部使用当前workbuddy里的hy4 flash

　ㅤ

不准摇人，结果它真把编剧、核查、写代码、审封面全做完：

1. 1.秒点级纠错：我凭印象提示看 20:24，它通读英文全稿后纠正我：20:24 讲的是换 Excel，原话“we're not hiring for a whole quarter”精准在 23:29.7–23:31.9。
2. 2.修渲染并沉淀经验：写完口播稿与 13 段切点代码后，遇到沙箱 Chrome 缺 --no-sandbox 挂掉，自己写 wrapper 跑通，还主动把解法写进了我 Skill 的 踩坑.md。
3. 3.多模态审封面并发 B 站：生成三版封面后，它亲自看图逐字查错，挑中 A 版，合出 9 分 22 秒 1080p 成片并直接自动发上了 B 站。

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=071852ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fj5GjAevlWGls8hZog93iaUpTH8a68TRAFMvaGWEfftYPHN98iaJRKBx7cNyMzB9g21r1AZ3VbwIc2qVGyw6wDozZMicN0mawHMxoPvVdUYcZJQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

　ㅤ

　ㅤ

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=54fde640&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fj5GjAevlWGk7otojp2iaIJVE2X5EdpCba19m5sHtIg9yiaqZ0fJxMu6dDUGqIuLG7tYbqpjZgNQnx0Gzb2uEQWpC2JJrZGBNRxD6oPrg151us%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

　ㅤ

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1527318&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fj5GjAevlWGknRhrNbWBFWEV5fxPP33Aib3jmssUBiak780I69DibNibQGRu8QrkY3rSEuAgx4IeqyjSwGLs2qh35nIydWWgVXqFAEmJianc7BjPI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

　ㅤ

# 四、写在最后：Agent 进入“算总账”时代

　ㅤ

客观说句边界：遇到超长程复杂软件工程或硬核架构重构，上限肯定还是得看满血版 Hy4 或顶级旗舰模型（。

　ㅤ

但从产品经理视角看，你不可能请一个时薪两千块的顶级架构师，天天坐工位上帮你筛邮件、洗表格、校对一百条逐字稿。

　ㅤ

当 Agent 真正要 7×24 小时挂在后台干活，决定普及速度的恰恰是 Hy4 flash 这种主力底座：1M 窗口装得下长任务、150+ tok/s 不废话、单次干活两毛钱怎么造都不心疼，还开源权重随便部署。这也是它几天就能冲上 OpenRouter 日榜第一的原因。

　ㅤ

11 月 30 日前，桌面端 WorkBuddy 选 Hy4 flash 限时免费，腾讯云 TokenHub 与 OpenRouter 也有限时 5 折。非常建议趁限免，拿手头最烦的日常杂活去试试手感。

　ㅤ

好吧，今天就聊这么多。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=551fb0ee&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODU1MzQzOQ%3D%3D%26mid%3D2451430850%26idx%3D1%26sn%3D51e7fae3edde9fa2cb8a69b97115980d)
