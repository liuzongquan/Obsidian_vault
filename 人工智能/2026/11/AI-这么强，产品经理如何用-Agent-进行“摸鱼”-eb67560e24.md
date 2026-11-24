---
title: "AI 这么强，产品经理如何用 Agent 进行“摸鱼”"
source: "人人都是产品经理"
category: "人工智能"
score: 65
published: "2026-11-24T11:27:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651934901&idx=3&sn=ec079b91335a7a47ac1163892669ce4d"
tags: ["Claude", "PRD生成", "产品经理提效"]
---

# AI 这么强，产品经理如何用 Agent 进行“摸鱼”

文章介绍产品经理用Claude加Skill自动生成PRD、做竞品对标与用户反馈聚合的三个提效场景。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651934901&idx=3&sn=ec079b91335a7a47ac1163892669ce4d)

## 内容

原创 叫我嘉爷 2026-11-24 11:27 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ec92e9b1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQFicQVDEo6wVLXSpM2bzcMTyDU2ibFzEKdfApYCO2lPjWQibfjzbxS6G7tzq4suMic7tM0mud9rbh4Ko2vnAHtBPUicm3EIoZkpia9Jg%2F0%3Fwx_fmt%3Djpeg)

不是工具的问题，是怎么用的问题。

你是一名产品经理，某天下午在写一份需求文档。需求很清楚，就是要改一个新用户引导的界面。按照公司规范，这份 PRD 要包括五个部分：需求背景、业务目标、功能描述、验收标准、风险评估。

从 2 点写到 5 点，才把初稿敲出来。然后老板看了一眼说“改一个地方”，他又改了半小时。最后这份文档发给技术团队评审的时候已经是 6 点了。

文档不复杂，就是重复：整理思路 20 分钟，查历史需求规范 15 分钟，写背景描述 20 分钟，算投入产出比 20 分钟……都是机械活儿。真正的产品思考，可能就占 20%，剩下 80% 是整理和逻辑补全。

现在有一种办法：用 Claude 加上一句提示词，然后加个 Skill ，把需求的关键信息一说，让 AI 自动生成 PRD 框架；再花 10 分钟微调一下，这份文档就可以发出去了。

从 3 小时变成 20 分钟，成功摸鱼。

这种工作状态，换你你要不要？

## 01产品经理的日常

很多 PM 的一周，大部分时间都在做这样的事：

1.  **写需求文档**：需求很清楚，但要整理成一份规范的、可评审的 PRD，需要补背景、定目标、拆功能点、列验收标准。一份完整的 PRD，从口头需求到能发给技术团队，要花 3 到 6 小时。

2.  **竞品对标**：要了解市场对标的产品在某个功能上怎么做的，你得下载 App、体验流程、找评测文章、对比核心功能。如果要对比五个竞品，可能要花一个下午。

3.  **需求分析**：每个月 PM 要整理一下当前的需求池——哪些是核心的、哪些是可以延后的、哪些是伪需求。这个整理过程涉及翻阅历史需求、对标业务目标、权衡人力。重复性很高。

4.  **用户反馈处理**：用户反馈来自各个渠道——问卷、客服工单、用户访谈、小红书评论。把这些分散的反馈整合成“用户真实想要解决的问题”，而不是“用户说的表面需求”，这个工作很关键，但很繁琐。

这些工作都很重要，但都是在“整理”和“转述”，而不是在做产品决策。

如果 PM 一周的时间分配是这样的话，大概 60% 在做“体力活”，40% 在做“脑力活”。

而产品经理真正的价值，应该在那 40% 里。

## 02三个场景，三种提效方式

**场景一：从需求到 PRD**

需求很清楚。老板说“改一个新用户引导”，或者客户反馈“导出功能要加个时间筛选”。

传统做法：你脑子里有了需求逻辑，然后一个字一个字打，补充背景、验证假设、列举风险。最快也得两三小时。

用 Agent 的做法：你只需要用口语化的方式把需求核心描述出来，比如“做个新用户引导改版，用户首次进来的时候分步介绍核心功能，步骤别太多，跳出率要压住”。然后丢给 Agent，它自动生成一份框架化的 PRD——包括需求背景、业务目标、功能描述、验收标准。

你再花 10 分钟看一遍，改改不满意的地方。这份文档就可以发给技术团队了。

从 3 小时变成 20 分钟。

**场景二：竞品对标和市场调研**

通常的做法是自己去下载对标产品、体验、整理功能矩阵。如果要对标五个产品，加上搜索相关评测文章和商业新闻，大概要半天时间。

用 Agent 的做法：描述一下你要对标哪几个产品，调研的维度是什么（比如"用户引导""支付流程""数据导出"）。Agent 自动去各个渠道搜集信息——下载产品资料、整理功能对比、找相关的业内评测和案例。

它会生成一份功能对比矩阵，包括每个产品在各个维度的做法、创新点、以及用户评价。

从半天变成 1 小时。

**场景三：用户反馈的汇总和分析**

用户反馈经常是散乱的。客服工单里有"加导出功能"，小红书评论里有"导出方式太麻烦"，用户访谈笔记里有"我想把数据转移到 Excel"。表面上这是三条不同的反馈，但本质是同一个用户需求："我需要把数据导出去"。

传统做法：PM 自己读完所有反馈，手动分类、统计频次。工作量大，而且容易遗漏。

用 Agent 的做法：把所有反馈（工单、问卷、访谈记录、评论截图）一股脑扔给 Agent。告诉它"帮我按照用户真实想解决的问题来聚合"。Agent 会自动识别哪些反馈本质上是同一个问题，然后生成一份"用户需求总结"——包括每个需求的出现频次、涉及的用户群体、以及建议的优先级。

这样做还有个好处：Agent 能识别出一些隐藏的需求。比如十条"加个导出功能"的反馈，Agent 能总结出"用户真实的问题是数据孤岛，不仅需要导出，还需要更好的数据流转机制"。

从一个下午变成 20 分钟。

而根据这些场景，我们可以采用以下这些 Skill 来（更好地摸鱼）：

## 03推荐用的 Skill

**pm-agent-toolkit**

安装地址：<https://github.com/hugoooo1018/pm-agent-toolkit>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a99a8bd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FibEdImMv0CQE6lvK9SmNvs8oxBRwia2OXU91iaH9PrJ7AmDicKXzn3hErM8CSN5aaqLhrApRUonYu6T2icR8JzhRicVNCePp2dUBjUqp6kEjWkhdg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

开源的 PM Agent 工具包。一句话需求就能生成工业级 PRD。知识层/绑定层/集成层三层分离的架构，支持 Claude Code、Cursor 或任意 LLM，特别适合已经在用这些工具的 PM。

**cv-cat/All-IN-ONE**

安装地址：<https://github.com/cv-cat/All-IN-ONE>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=90c0c7df&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FibEdImMv0CQGS0IzfrEecwyblp0SibNp4WJr7BIr4JVxluVFoicia8CicWUnMuVSwnAtjpZiam49Fckia2icwmGibmahBcscmWJKvL7bmH3rXdkrk2IU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

如果你需要调研小红书、微博、抖音上的产品评价和用户反馈，这个工具可以统一操作三个平台，146 条命令，JSON 输出。对国内竞品的舆情和用户声音特别有帮助。

**WorkBuddy 的专家团**

前面推荐的技能大多数 AI 工具都可以使用，但在国内的环境来说，可能当前市占率第一的 WorkBuddy 也是一个不错的选择。因为 WorkBuddy 不是又一个聊天机器人，而是真能把活干完、再交给你验收的。

在 WorkBuddy 的专家库里，有一个叫"资深产品经理"的专家：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d187aa10&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQHo5Lr4yl1ia98ugicN5JribVBDKMJ9UIXUHr6adsqRib5AxDDn5uHk3B0m9yu6CHuNCBiaAZtaaFicgkS7LOpygbpOC3canM82pmBgw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

打开这个专家，它会告诉你能干什么——写 PRD、做需求评审、进行优先级判断、风险评估。不仅能生成文档，还知道怎么写一份让工程师能快速理解的 PRD，怎么在设计评审里提出有价值的问题。

打开 WorkBuddy，点"专家"，搜索"资深产品经理"，就能看到这个对话界面：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b69fb621&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FibEdImMv0CQHXq9c9YRPf0xqjL37fUibMf8qSDT3nRzRr2qTntpZ9FoHQ9zSF4kPoVLMHXaNSV7wauibIiaILSa34Bw56AuyxJlFcbp8hSt2urQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

点“开始对话”，然后告诉它你的需求，就可以了。

它会问你几个澄清问题——目前的跳出率是多少？目标用户的技术水平怎样？有什么限制条件？然后生成一份可以直接给技术团队的初稿。

关键的一点：这叫"派活"，不是"提问"。派活的意思是你要说得很清楚——做什么、有什么资源、想要什么结果。这样 Agent 知道干什么，输出的质量也会高得多。

## 04写在最后

"摸鱼"听起来不太专业，但本质就是把机械性的工作交给 Agent，把人脑留给判断力。

这个转变的关键不是有没有好工具，而是 PM 自己要想清楚：我一周有多少时间在做"体力活"，多少时间在做"脑力活"。如果体力活超过 60%，那就值得试试。

从需求文档、竞品对标、用户反馈这三个场景来看，Agent 能直接帮你节省 70%-80% 的时间。省下来的时间，你可以用来做真正的产品决策：跟用户聊天、思考商业逻辑、协调团队资源。

有句话说得好：好的 PM 不是最懂技术、也不是最会写文档，而是最能把有限的精力投入到最重要的决策上。

用 Agent 的 PM，能把 60% 的"体力活"压缩到 15%，剩下的精力就可以做真正值钱的工作。

这就是为什么有些 PM 用 Agent 能"摸鱼"，有些 PM 用了还是一样忙。

不是工具的问题，是怎么用的问题。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=74013a5e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5OTEwNjI2MA%3D%3D%26mid%3D2651934901%26idx%3D3%26sn%3Dec079b91335a7a47ac1163892669ce4d)
