---
title: "Orca 的 Bot，不是用来写代码的"
source: "刘小排r"
category: "综合"
score: 70
published: "2026-12-03T07:33:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247503890&idx=1&sn=1b3f617b722a79d918b8f8c913f27c67"
tags: ["Orca", "Bot", "编程工具"]
---

# Orca 的 Bot，不是用来写代码的

作者刘小排纠偏认为Orca的Bot并非用于写代码，批评部分博主误导用户用Bot做开发导致Token浪费。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247503890&idx=1&sn=1b3f617b722a79d918b8f8c913f27c67)

## 内容

原创 刘小排 2026-12-03 07:33 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=62c6a9e8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbNXgmkeA0EpNEibr7fSHdqsq934rueQOwz4dGpbRNdDK0Y8gib4o3jTic07arDHd5ia89PKYAxvTLqnwsV8RfDCOvxLmhDJXV8O7hc%2F0%3Fwx_fmt%3Djpeg)

前几天我写了篇推荐 Orca 的文章，后来也有一些 AI自媒体大V跟进了。后来，他们把风气给带偏了。

哈喽，大家好，我是刘小排。

说一件又好玩又好气的事儿。

前几天我写了篇[推荐 Orca 的文章](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247503807&idx=1&sn=3e2a16db336d79e73e910e2446da3fc5&scene=21#wechat_redirect)，后来也有一些 AI 大V 跟进了。

这几天，陆续看到好几位大V 晒出自己用 Orca 的截图。

仔细一看，截图里全是用 **Orca 的 Bot** 在做开发工作，还把不少读者带坏了。

下面这张图，是我一位学员发来的。说是看到某个 AI 自媒体大 V 这么在用，他也这么用了。

左边建了一排「研发总工」「全栈工具与运维官」之类的 Bot，聊天框里正热火朝天跑着“多模型开发”“极高代码审查”“P0 复验”。左下角真正用来写代码的项目和 Worktree，倒晾在那儿二十多个小时没动过。

![学员发来的 Orca 实机截图](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd79e9fb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbNUKS5DiayOiaAQctXibALq1z1mALt6uFp2xZp5ZfnE2t6VupRkhyNFpm9F7PK5yicmhibRe4gljsLU6cUia3RmRvRdtJI7dbf2sUVOM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

学员发来的 Orca 实机截图（已做隐私打码）

再看 X 上这两天流传的 AI 博主晒图。

手机里拉了个叫「项目组」的 Bot 群，总指挥、程序猿、增长官轮流互相发消息，一分钟刷出两条“没有需要汇报的内容”。配文写着强烈推荐给深度编程的人用，往下翻一条博主自己的评论，原来干的活是自动找词、买域名、批量做 SEO 站发外链，自己都说“我都不用看，因为看也看不过来”。

![X 上某博主晒出的 Orca Bot 群聊截图及评论区自述](https://wechat2rss.bestblogs.dev/img-proxy/?k=9e2ce9f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbOK3la9djrF456z4zicumx6wnSZKqPKnQz8NO4DBnMyibhTXWDHTVHBWWO9OiaicaDeFzBDkaBFxjPsdDBG9ZPggds1azltwxfjBFQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

X 上某博主晒出的 Orca Bot 群聊截图及评论区自述（已打码）

这种截图晒多了，读者真就跟着往沟里跑。

就在今天，X 上已经有人恍然大悟，说“原来 Orca 的精髓是 Bot”，也有人跑去问“是不是以后都不需要在项目里对话了”。真照着试了一圈的，很快就在评论区吐槽：Token 耗得特别快，还拉出一堆垃圾会话，根本管不过来。

![X 上近两日的普通用户发帖及实测反馈](https://wechat2rss.bestblogs.dev/img-proxy/?k=3501d675&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbNwcECemo2MFacSlkpAWRAtRw8PNRTzclwxJXZt8E6kfeYA964KqwibicJD3796TsS583IibX1iaBBqcJtH7SlUJfJkvNMBrmqico2I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

X 上近两日的普通用户发帖及实测反馈（已打码）

今天必须把这件事拨乱反正。

**Orca 的 Bot 能不能用来写代码？**

能。就那些 AI 自媒体大V 写的那点东西，单页 Demo、批量 SEO 词站、自媒体内容脚本，随便哪个啥，只要能和 AI 聊天的，都能写。拉个飞书群挂个机器人，照样能写出来。

**那拿 Orca 的 Bot 来写代码，是不是好的实践？**

**当然不是。这是错误的实践。**

前几天我推荐 Orca，核心就一个理由：它把 Git Worktree 做成了一等公民。

左侧平铺机器、项目和 Worktree，点进去直接和原生的 Claude Code、Codex、Antigravity 对话。你能盯着真实终端，逐行批注代码 Diff，调前端开内置浏览器直接点元素，遇到难题还能让几个模型同题赛马。

绕开项目和 Worktree，跑去跟一个“研发总工 Bot”聊天，等于买了一整套专业工作台，最后退化成飞书群里口头派活。

中间多架一层 Bot 当传话筒，不只是 Token 翻倍烧、多造一堆垃圾会话，更要命的是**会把你对产品的判断和审美全过滤掉**。

前几天 X 上有条挺火的英文帖，博主吹自己再也不碰终端了，什么活全丢给手机里一个 Orca Bot 跑，顺带嘲讽还在切 CLI 标签页的人。

底下评论区直接顶了回去：我切 5 个 CLI 标签页，是因为每一步关键决策，都是在把我的审美和品味（taste）刻进产品里，我不想把这件事外包出去。

![海外 X 原帖及评论区开发者的回应](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5687ad1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbPxNpfjiaFQnMjE6kV9eqWGB0uvhMJwIsxEgcMZEop9lTR9oc6SGNc3bnLHN9tqtofL8S4fxekB15noz2rDFaViaAcnAb1Npf63s%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

海外 X 原帖及评论区开发者的回应

连 Orca 官方自己，都没打算让你拿 Bot 当主力写业务代码。

打开 Orca 官网的 Bot use cases 文档数一遍，官方一共内置了 24 个 Bot 模板：整理需要回复的邮件、早上九点写站会日报、开会前十五分钟准备资料、给 GitHub 和 Linear 工单打标签、监控 CI 是真挂还是偶发抖动、每周五清理废弃的 Worktree。

![Orca 官方文档 Bot use cases 内置模板清单](https://wechat2rss.bestblogs.dev/img-proxy/?k=86724536&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbMp5GTIxdQSbTfXl6km3ia9y3Feic4u902nuzqia1G9JjdsAWFYO8p0mdGpYkiaj3fvUKjMPyrnAcUng8qMsFCxZdBMJNeOksNOLa8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Orca 官方文档 Bot use cases 内置模板清单

这 24 个模板里，一个“从零开发新功能”的都没有。

Orca Bots 的本来定位，就是帮你替掉 OpenClaw 和 Grok Bot 这类常驻助理，接管外围的值班、分诊、定时巡检和运营杂活。哪怕偶尔在 Slack 里接个零碎小 Bug，官方设计也是让 Bot 后台起个临时 Worker 进独立 Worktree 改完提 PR，最后还得等你回到 IDE 里验收。

真要写正经代码、做产品，老老实实进 Orca 的 **Projects 和 Worktree**，直连 Claude Code、Codex 或 Antigravity，自己盯 Diff、盯架构、做关键决策。

外围的定时任务、工单分诊和自媒体内容流水线，才轮到 Bot 上场。

**让我们看看真正的高手**

**是如何用 Orca 的**

去 X 上翻翻真正拿 Orca 写重代码的海外开发者，画风跟“Bot 群聊派活”完全是两个世界。

有人拿 Orca 跑代码安全审计，直接用 orca-cli 从主分支拉出三个完全隔离的 Worktree，同时让 DeepSeek、Qwen 和 Claude Opus 干同一件事。

三个 Agent 互不干扰，谁也没碰别的文件，几分钟后各自交出一份报告。他横向比对完，挑结果最稳的那一版提 PR。他把这套打法叫 “Winner takes all”。

![X 开发者 @felipepoloruiz 分享的 Orca 多 Worktree 同题赛马实测](https://wechat2rss.bestblogs.dev/img-proxy/?k=945d7d55&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbPT58iaajOxwcNiakibUCV5Gwuib67k4IvaibhhKJCNe868akmamyzSbic0wLIBvtYKjufJQfNdibocd6GcGHJiciaicBbAZZwe3YrrOqAyY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

X 开发者 @felipepoloruiz 分享的 Orca 多 Worktree 同题赛马实测

还有人手里同时摊开 4 个项目、10 个 Worktree，并发跑着 8 个 Agent 会话。

嫌切来切去容易看花眼，他根本没去建什么“研发总指挥 Bot”替自己管人，而是顺手给 Orca 写了个开源侧边栏插件，叫 Pit Wall，灵感来自 F1 赛场的指挥墙。

架构图最顶上那个节点写得清清楚楚：**You · in command**。哪个 Worktree 等你批权限、哪个抛了问题、哪个刚提完 PR，一屏全摊开，拍板的人始终是自己。

![X 开发者 @JuanpeCatalan 开发的 Orca 多 Worktree 指挥墙插件 Pit Wall](https://wechat2rss.bestblogs.dev/img-proxy/?k=bbd73d74&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbOnaKfOGrk3rmwxhLGEQ7I2PgkiaCf4SoZZWsNwh9PbrPIf76AGJTiaf7HRyhZTocgZH73vauTt2ZkiaBe83kUicRl9r9pC3WNLeq4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

X 开发者 @JuanpeCatalan 开发的 Orca 多 Worktree 指挥墙插件 Pit Wall

更狠的，是跨好几台机器一起开会话。

工程师 Matt 在本地 Mac 和几台远程机器上同时跑 Orca，并发拉太满，本地电脑动不动卡死，又看不到远程机器的资源占用。

他直接给 Orca 搓了个多机监控插件 Fleet Monitor，就在编码面板里实时盯着每一台配对机器的 CPU、内存压力和负载曲线，哪台快扛不住了直接标红预警。连 Orca 创始人都在评论区点赞说太实用了。

![X 开发者 @mswdev 推文卡片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b2baffd8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbPCHuxwyjhWXyFQky6Zc1JDoxe5ZyCfiaGOaWoyJNcuhpElicqrgwEaIkeekCo38b0jO1giboCpwT5bzlsykO2HodAjWSIHQEnPyo%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)![Fleet Monitor 多机资源监控实机演示动图](https://wechat2rss.bestblogs.dev/img-proxy/?k=ba8ace91&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fq6aOmBZKAbNQpaANLT8FXibssUdwklicaWzibQkx3GJow7XGGYOArl1sAXSYDialuy2yziboP4JMMiaDtDuGVq8CxR9xicCpKzUf2bQpRlabiaF2CEY%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

X 开发者 @mswdev 开源的 Orca 多机资源监控插件 Fleet Monitor 实机演示

另一位开发者试了一圈同类编码工具，最后还是留在 Orca，顺手给它写了三款免费开源插件，全钉在侧边栏里。

切一个 Git 分支，右侧 Linear 工单看板自动把对应的任务置顶；下场会议还有几分钟开始，状态栏直接倒计时一键入会；写到兴头上，还能顺手让终端里的 Agent 给自己切首无歌词的歌单。

动图开头底下有行小字：The place I work with my coding agents。人家的核心阵地，从头到尾都是 Worktree 和终端。

![X 开发者 @BPessagnoo 推文卡片](https://wechat2rss.bestblogs.dev/img-proxy/?k=079c3d0d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbPBkEDlymeKrn5SDyZ6wNcgchmVuLAsEfiaKhBAH5nMtsbNelA32pib7UwYL5APrXBdrSTctvayg6WMO9mRZw8UklEU3EicxbXPeE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)![三款 Orca 侧边栏插件实机演示动图](https://wechat2rss.bestblogs.dev/img-proxy/?k=53b28021&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2Fq6aOmBZKAbMxuD4GYYDcez5pQCWU4Nw1GaFt3jhnd7Kz3ephjqicqWcO01s0dH6HNd9GKXVH8DricI2XKicO8P9TNavUYBAzibOLzUNrXkVtsh4%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

X 开发者 @BPessagnoo 开源的三款 Orca 侧边栏插件实机演示

你看这几位把 Orca 玩出花的人，全在围绕 **Worktree、多模型并行、跨机负载和贴近终端的插件** 死磕工程效率。

没有一个人，把写代码这件事丢进 Bot 群聊里当甩手掌柜。

···

有人说，人家AI自媒体大V，上百万粉丝，他推荐的AI工具和用法，还有错？无脑跟着学不就行了？

嗯，那我打个比方。

**我非常尊重乒乓球世界冠军樊振东，但是，我没必要跟樊振东学踢足球吧？**

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=5e2531ad&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI1MTUxNzgxMA%3D%3D%26mid%3D2247503890%26idx%3D1%26sn%3D1b3f617b722a79d918b8f8c913f27c67)
