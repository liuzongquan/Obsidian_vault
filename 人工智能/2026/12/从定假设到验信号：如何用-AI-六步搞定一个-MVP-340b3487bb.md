---
title: "从定假设到验信号：如何用 AI 六步搞定一个 MVP"
source: "人人都是产品经理"
category: "人工智能"
score: 70
published: "2026-12-01T08:11:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651935529&idx=3&sn=b0e7262097b2e6fc272ac38c35adc01c"
tags: ["MVP", "AI工作流", "提示词"]
---

# 从定假设到验信号：如何用 AI 六步搞定一个 MVP

介绍用AI六步完成MVP的流程，包括假设、验证、Spec与提示词。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651935529&idx=3&sn=b0e7262097b2e6fc272ac38c35adc01c)

## 内容

原创 柠檬不酸 2026-12-01 08:11 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8949a00&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQE2wCIEc8jUKib5u8IO9D2QauMmChhOnXwVIFYaibIwSmy2Cdt4mnrF0GFo03dkrxM7nbXYibFeib8SiaL7MlhehQvZLuMjG9icyvZYw%2F0%3Fwx_fmt%3Djpeg)

什么都能做的时候，先决定不做什么

以前做 MVP 卡在“做出来”——要人、要排期、要预算，这些约束逼着你先把问题想明白再动手。现在有了 AI 的加持，这层约束没了，一句话就能生成一个能点的东西，半天的事。

下面是我现在走的一条流程，六个步骤，每一步都有对应的 skill、提示词，供大家参考。

## 第一步：先把要验证的东西写死

万事开头难。

可以先让 AI 帮我们整理访谈笔记和原始素材。给它最原始的信息，别给它结论。你一旦说“我觉得用户想要一个批量导出”，它就会顺着你编，一本正经地帮你论证。把录音转写、聊天记录、客服工单原样丢进去，让它自己找。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f6af766f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FibEdImMv0CQGITx0eCicPgKKiaZxC7DtVDxEibpoV2eEndZg3jLsn2rYDicKES1B1ZJnnCc9MUYgibDMsHIRhNS9RgODQZK5xicA9erIqwSCnxUicRg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

输出要求我列了五栏：目标用户、高频问题、第一版必须做、暂时不做、风险假设。

风险假设是必须的，常看到有人做完这一步，才发现自己最确定的那条假设，一条证据都没有。

成功标准要写到能被数据否定，比如“用户觉得好用”等于没写。写“80% 的内容不用人工再改”，后面才知道该往哪走，才知道什么时候该停。

用到的 skill：discover、discovery-interview、brainstorm，直接去skill商店或者Github 上搜就行，前两个把原始材料变成结构化证据，最后一个逼你多想几种可能。

提示词我一般是这么写的：

> 你是产品经理，请基于以下访谈笔记，帮我整理用户痛点与 MVP 范围，输出为“目标用户 / 高频问题 / 第一版必须做 / 暂时不做 / 风险假设”五栏。不要补充笔记里没有的信息，没有证据的地方标“待验证”。

## 第二步：决定这一版到底做成什么形态

跑通第一步，很多人就直接开写 PRD。

我是停一下，问自己：我现在到底要验证需求真不真，还是要验证 AI 能不能解。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c2dbb6c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQHrp9oTiagQxwXAibRXHiahm7JUr8a0ETMyHrrFSLOPk0vCWnaeteibQtwOOvbiaAQtukqQ0mholvqAsIShRV2OcMF5UbRfEd9wEL1I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

需求还没确认，你就去调模型、搭 RAG，最后发现用户根本不在乎——这种事我见过太多。

人工能顶就先人工顶，后台几个人手动处理，前端装得像自动的；Prompt 能试就先试 Prompt，写一段提示词先把答案跑出来给人看；等用户真的愿意为它花时间了，再谈写代码。

这一步我会让 AI 扮演最难缠的那个合伙人，把我刚写的东西拷问一遍。它问得越狠，后面返工越少；我自己想不到的反驳，它十分钟能列一屏。

用到的 skill：grill-me、red-team-prd、pre-mortem。grill-me 追问需求真伪，red-team-prd 挑逻辑漏洞，pre-mortem 假设项目已经失败、倒推原因。

提示词是：

> 你是这个产品最尖锐的反对者。针对下面这份假设，逐个追问：这个痛点真实吗、用户现在的替代方案是什么、如果做错了最可能错在哪一步。不要安慰我，直接给最坏的判断。

## 第三步：写一页 Spec，把不做什么写死

一页就够。问题是什么、目标是什么、非目标是什么、数据从哪来、什么算通过。

我写 Spec 的时候，功能清单可以粗糙，非目标清单必须精确。后面所有范围蔓延，都是从非目标没写清楚开始的。你没写“这版不做登录”，两周后就会有人问“为什么不能记住我的记录”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e121d9ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQHwy0hfPwHITlIn1Z5gh2lWaFAuaIsQKojcBB0cbEA4214SicgEuTEBjtmib7CDMlzDk1rs2llibiblk4YJw3vJudsrFbmZy9e7nj4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

这一步不用 AI 替我想，让它替我排版和挑刺。我先把乱七八糟的判断写进去，它负责整理成能交给别人的东西。

有个小技巧：让它在非目标没写清楚的时候直接问我，别让它自作主张补。AI 补全的“合理假设”，往往是后面最坑你的那部分。

用到的 skill：write-spec、write-prd，要出 Word 规格说明书就用 document-skills:docx。

提示词：

> 把下面这段想法整理成一页 Spec，按“问题 / 目标 / 非目标 / 数据源 / 验收口径”五段输出。非目标部分如果我没有写清楚，直接标出来问我，不要替我补。

## 第四步：让 AI 先吐一个能点的东西

Spec 落定，先要一个能点的骨架，半小时能出，丑不要紧，能点就行。

描述需求的时候别写“帮我做个报名网站”。这句话喂进去，出来的一定是个平庸的模板。

把四块说清楚：谁用、进来干什么、走哪些页面、有什么规矩。描述得越具体，它生成得越接近你要的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ff70879c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQHz0JfeQA19gwk7v06a5VFb1f5HkQO8JE8PYJSnzxP55ZFSlLaadNTofW8suRkptuJMXsicia0WLdVLguTe7zQOxsksJiaMYQwDS0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

骨架到手，自己先点一遍。能走通就往下走，走不通就回头改需求描述，别在骨架上硬修。

我早期的习惯是生成完就开始补丁式修改，改到第五轮整个结构已经烂了，最后推倒重来——那时间还不如花在第一次写清楚上。

用到的 skill：Claude Code 加 Figma MCP，或者秒悟 cli 这类能把原型直接部署成链接的。有个能点的链接，和有一份文档，找人验证时的反馈质量完全不一样。

提示词我给个完整的：

> 做一个活动报名 Web 应用。用户角色：访客、管理员。访客端：首页展示活动列表（名称、时间、地点、剩余名额），点进详情页看到介绍和报名表单（姓名、手机号、公司），提交后显示成功并减少名额。管理员端：独立登录页，登录后看到所有活动和每场报名清单，可新增和编辑活动。

## 第五步：把范围锁死，再往里填真东西

骨架能点了，AI 会忍不住给你加东西。第三步写下的非目标，到这步才真正开始起作用——你要一条条守住它。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9e5f197f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FibEdImMv0CQGbXN4hTia92ialf1icSJwBBpr0480LJWibu9gB3j7NcLSmCLTuQWDrcslTyv5IUuuPQdSgo7hC41uk3icgMe6LJMnPeQHDrRtf33EA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

我的硬规矩：页面不超过五个，只做一两条黄金路径，只连一个真实系统，其余全 Mock。

任何功能，如果它不能直接服务于某条验证路径，就先不做。

这条规矩要写进提示词里。

你不写，它就会“贴心”地帮你加上设置页、消息中心、数据看板——每个看起来都挺合理，合在一起你的验证重点就淹没了。

想跨会话接着干，把路线图和 backlog 落在文件里，别指望对话记忆。

聊到第20轮，前面定过的非目标它早就忘了。

复杂任务按里程碑切，阶段结束就压缩上下文，轻装上阵进下一阶段。

用到的 skill：planning-with-files 管跨会话的路线图和状态，grill-me 继续卡范围。

提示词：

> 只完成 X 和 Y 两个流程，不要额外设计其他功能模块，不要加设置页，不要加注册登录。按 PRD 构建。

## 第六步：拿给真人用，看行为不看评价

找五个人，比你随便找五十个有用。要找有这个痛点、愿意花时间、能代表目标用户的那种。

他们说什么我一般打个折扣，我看他们做了什么。愿不愿意留联系方式，愿不愿意转给同事，愿不愿意让你远程看着他用。这三个信号比问卷分数实在。用户说“挺好的”，转头再没打开过，这种事太常见了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c3200df&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQF7rUIfQBqt5YiaFeDSTgdMQfLVKVfJYIvNqsaWwSKN6A3ynTLxteibYbEuGm3y2PCwBnXdQhWW3uB2f7iaDbooia6hIIDkPudoLWs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

早期别急着埋点看大盘。样本太小，数字只会让你更迷茫。

你盯着一个 3% 的点击率猜半天，其实背后就两个人，其中一个还是你朋友。

用完的反馈让 AI 聚类，挑出三五个最该改的，回写进新的 Spec，下一轮就从这里开始。Spec 生成骨架，骨架跑出数据，数据改出新 Spec。这么转上两三轮，你手上的东西才不再是猜的。

用到的 skill：metrics-review 看数据，synthesize-research 把零散反馈聚成结论。

提示词：

> 把这些反馈按“影响面 / 出现频次 / 是否指向同一个假设”聚类，输出 3 到 5 个下一步最该改的点，并标注每个点会推翻原假设里的哪一条。

## 走完这六步

回头看，六步里真正花时间的是前三步——想清楚验证什么、这版做成什么形态、什么不做。

我现在判断一个 MVP 做没做成，不看它有没有上线，看它有没有让我改掉任何一个我原来的想法。结论是“这个方向不对”也算数：半天时间加一点调用费，换掉一个本来要烧三个月的错误决定，这买卖划算。

做到现在，我越来越觉得 MVP 是一场交易——用最小的成本，换一句真话。

做得越完整，来的人越会挑你的毛病；越粗糙，越有人肯告诉你他到底要不要这个东西。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=27445d82&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5OTEwNjI2MA%3D%3D%26mid%3D2651935529%26idx%3D3%26sn%3Db0e7262097b2e6fc272ac38c35adc01c)
