---
title: "分享我花2000块让Codex打磨出的AI产品PRD模版"
source: "人人都是产品经理"
category: "人工智能"
score: 72
published: "2026-10-24T14:33:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651933482&idx=3&sn=7e7b55a42198107340635d55e2d92de6"
tags: ["Codex", "PRD模板", "AI产品"]
---

# 分享我花2000块让Codex打磨出的AI产品PRD模版

作者分享用Codex打磨的AI产品PRD模板，强调AI功能需写清上下文、校验与失败恢复。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651933482&idx=3&sn=7e7b55a42198107340635d55e2d92de6)

## 内容

张佳 2026-10-24 14:33 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a10593a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FibEdImMv0CQGF6p9CmfftafVSZB4Z5v37pHqhQjBWic32RCiciaUYjA5hAuzLXwibutYgRwIcDvxhibdbAekEe4VTmpF5xeJmjhrb4I124EX5RZGg%2F0%3Fwx_fmt%3Djpeg)

为什么有了 demo 还要写 PRD、模板新增了什么、拿开源项目 FoloUP 套一遍每个模块

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=77e2e64a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZiagoC6Lz4X7ozEbFuN1why1ia8ZhfmKLBnbUZvXUGJwYr7ia92qzfrDxPIDSciaP1JUuZ0qqNl14w2WnbiaFbAiay9f4mIicxgVzoLf8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D0)

哈哈哈，开玩笑，先说一下这两千块：

早上起床吃饭的时候给 Codex 安排迭代一轮这个 AI 产品的 PRD 模板，

预估吃个早饭的功夫就搞完了，不耽误九点半出门坐 11:00 的火车

然后，这哥们，屁大点事在那墨迹，我寻思干一半了，稍等一会干完再出门

直到 9:45 发现它才开始输出交付，直接合上电脑狂奔去火车站然后，差 3 分钟……

只能改下一趟商务舱痛失 2000 块……

虽然没花 2000 块的 Token，但这个模板对此刻在做 AI 产品的产品经理来说，依然值得读一遍：产品里加了 AI，PRD 是不是也得多写什么。

## 都直接 Vibe-Coding 出 demo 了，为什么还要写 PRD？

产品 demo 方便了演示，但它不是好的协作载体。

大量信息被压缩、混淆在代码里。为什么这么设计、边界在哪、出错了怎么办，散落在组件、接口和状态处理中。

设计和研发拿到代码，依然要反复找 PM 确认各项设计，协作成本反而更大了。

PRD 是这些信息的解压缩+展开模式。

写的过程也是把场景、边界、分工想清楚的过程，这一步不建议省掉。

## 这套 AI 产品的 PRD 模版，主要增加了什么

对照传统 PRD，这套模板多出来的东西集中在三个地方。

第一个是为什么引入 AI 的论述。

评审时一定会被问：这一步凭什么交给模型？传统程序为啥不行？

所以最好在产品概述阶段就写清：用户任务中的哪一步需要什么能力、LLM 带来什么价值、出错影响谁来兜底，并且逐项做一遍可行性判断——输入弹性、规则可表达性、重复程度、容错空间、资料可得性、延迟与成本。

第二个是功能需求部分拆成两类写。

不含 AI 的功能照常写字段、流程、异常，但多一栏：它给模型供不供上下文、供的是什么、什么时候供。含 AI 的功能则要在一张卡里写齐上下文构造、提示词、输出解析、失败与恢复、黄金样本，随功能一起评审。

第三个是测评和非功能需求。

模型有不确定性，同一个输入不同表达、甚至相同表达，结果都可能不一样。测评集的构造方式、重复次数、判定口径全要重写。交互上也变了，每加一个 AI 节点，等待至少多几秒，链路一长一次交互可能要一分钟，这些都要提前设计。

这套模板不只适合 Agent 类产品。把 LLM 当一项技术嵌进业务流程的常规产品——客服、审核、报表、调研——同样适用，因为要解决的问题一样：模型上下文从哪来、输出怎么校验、失败了怎么办。

## 以 FoloUP 为例，套一遍这套模板

FoloUP 是一个开源的 AI 语音面试平台（Repo：github.com/FoloUp/FoloUp）。招聘方贴一份职位描述，系统生成面试题，把链接发给候选人；候选人随时和 AI 面试官完成一场语音面试；面试结束，系统出评估报告，HR 复核后做判断。

出题用 LLM 生成结构化 JSON，语音面试接的是 Retell，评估从通话转写里按维度打分。

我让 Agent 读了一遍它的代码，假想回到这款产品开始设计的时点，用我们的模板写几个典型模块作为模版具体应用的示例。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ebdee47b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM0M2LxLjvZjQJlDFC8CibebuvGny0h4MgFp01peCBJmF8qYbTMEAL414tS0Bicia1icCYuA8ljxqe8bjhq6nJibBR8TicAJ6N2skGavfeLeJc02eM%2F640%3Ffrom%3Dappmsg%23imgIndex%3D1)

### 01.2 为什么需要 LLM：出题、面试、评估三步的论证

这个模块的功能是立项依据：说服评审这三步值得交给模型，也标出每一步的兜底责任人。

它的上游是需求背景里的用户任务拆解，下游是 05 章的功能立项——这里的每一行，后面都对应一张 AI 功能卡。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5ab96ea2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZhe9rzLcibMLibKe95hojo8uUicoJnibGibZsqlfHA28XDlo8JibibKcOibbAuDypVwpdZiafHraVrKsaxicXRGos0n59qtbbv0lnQWiaNU94%2F640%3Ffrom%3Dappmsg%23imgIndex%3D2)

可行性判断写在这一章的末尾。FoloUP 三项结论是高，容错空间和规则可表达性两项一般，所以给评估这步加了程序校验加 HR 复核。任一项不成立，对应功能就退回程序或人工。

### 03.2 人机分工：谁执行，谁确认

这个模块把每个关键动作分给人、程序、AI。

FoloUP 里 AI 相当于一位可并发的面试官实习生：面试过程独立执行，评估结果必须有人复核。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=96649c47&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZiaT5n73IbgznEEMmywDmeq17Iw7aLZ6cGC3h8mTZCr1gcGerZOY4LYQuYuJQzvJLichV8lyZmQ0mGSmXAg0biaQ9fm7AwUGqAuH0%2F640%3Ffrom%3Dappmsg%23imgIndex%3D3)

这张表的位置在用户旅程之前。

表里“用户何时确认”那一列，决定了 04 章旅程里确认点画在哪；“程序必须检查什么”那一列，是 05 章输出解析卡里校验规则的来源。

转写到评估这条 AI 交付给 AI 的链路，也在这一章写清契约。

### 05.2 资料供给卡：不用模型的功能，也要为模型服务

F01 职位描述解析本身不调用模型，只是粘贴文本、传 PDF、抽正文。按老写法，它就是个普通导入功能。

放进这套模板，它多了一个身份：F02 出题功能的上下文来源。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dabf56ab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM0M2LxLjvZiazDjSrNj1UlTRz4rhibSkRqXNr1Skbs52JzOhEh3RS48jq4zMr2OEypUuNwZG7fKKkOUpsqic2fibTia5TS5zl85RKhg3f1UQEXYE%2F640%3Ffrom%3Dappmsg%23imgIndex%3D4)

所以它的验收样本里有“解析文本可编辑，且 F02 读到的是编辑后版本”。

上游是用户的材料，下游是模型的输入，普通功能的输出质量直接决定 AI 功能的表现。

### 05.3 AI 功能卡：上下文构造与最小可行上下文

出题功能的完整卡里，上下文构造是核心。JD 全文、考察目标、题数三样资料怎么选、什么时候读、缺了怎么办，都要落到表里。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=98b38430&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM0M2LxLjvZh56ojLDuJVmibS2722djqzhicc2ZCKpIdhapr7pBh4dyMicOo6zperzvicTOqjfdCJlZ5CoXyOYynngzTzyREiaicnOlfwoo38olqLc%2F640%3Ffrom%3Dappmsg%23imgIndex%3D5)

这一块还约束了两个东西。

一是最小可行上下文：目标、题数、JD 文本缺一不可，缺了就不调模型，直接告诉用户缺什么。资料不足就开工，出题一定跑偏。

二是工程位置：每类资料落在 system、user、assistant、tools 哪个位置。模型能看到的只有这几处，PRD 里不要设计 API 之外的参数。

上下游关系在图里也标了：它的参考资料来自 F01，它的输出进入分享和语音面试环节，题目清单同时是面试和评估两个功能的输入。

### 05.3 AI 功能卡：输出契约与黄金样本

评估功能的下游是程序和 HR 页面，不是直接甩给用户一段话。所以输出要给结构契约：字段、类型、取值范围、条目数量，程序按 Schema 校验，不合格就重试，重试不过只交付原始转写。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ccd53f6e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM0M2LxLjvZhSfia6X6ogCkJHoucGFp1rA2Pc9qruVRdicnqmgaOibkJ0x73tEO2HpqIM7ACaULjmrsNyFuv9aVPYlvZNgSllVzl22icI8anI8g0%2F640%3Ffrom%3Dappmsg%23imgIndex%3D6)

黄金样本和功能卡放在一起评审。四条样本里，G-F04-03 那种“两题超时没问到”的近邻样本最能看出设计有没有漏洞：模型必须标 Not Asked，不能编一个回答出来。这条规则来自 03 章“程序必须检查什么”，在这里变成可验收的样本。

## 改好的模板

模板已上传为飞书文档，供大家参考：<https://bytesmore.feishu.cn/docx/IzxIdpOVToDRDJxVqhSctUtyn6f>

## AI 产品经理技能特训课程

过去三年一直在持续迭代的、帮助产品经理快速转型能够上手 AI 项目的课程。

经过 3 年 + 9 轮迭代，包含了过去 3 年 AI 产品一路进化过来的所有必备技能。

不管你是要做公司的 AI 赋能规划还是要转岗成为一名大模型行业从业者，它都能以更快的速度帮你补齐：

1. 开篇建立全局认知，包括整个 AI 行业的生态图景、AI 业务类型和 AI 岗位职责，像你第一轮刷 JD 一样，**先找到明确的方向**

2. 4 节课极速带你入门**但是非常扎实**的掌握大模型的底层原理，确保你跟面试官聊基本认知的时候不露怯（其实学完你会站到比大部分人更高的认知维度）。

3. 放心，原理都是浅显易懂的（只要你会玩狼人杀就能听懂）。但是这些知识基建非常重要，**“速成”但不是“催熟”的**，我会确保你面试的时候问到“为什么这么设计提示词”时，也能对答如流。

4. 课程的核心章节用 13 节课讲透了`提示词工程`、`RAG知识库`、`Dify`、`微调`四个实战必学技能

5. 前面说到的 Vibe Coding 技能，课程也有讲，只不过比你想象中的要快：只要 4 节课，你就能开发以一个自己的 MCP 出来！

6. 紧接着是从需求到产品设计上线的全流程串讲：面试最容易被问到的“这个场景怎么用 AI 赋能”我有一整节课专门教你如何拆解

7. 最后一章是 3 节手把手教你筛 JD、改简历、准备面试的内容，还提供了 100 道 AI 面试真题的解析

详细的课程大纲和学习计划，可以联系班主任获得。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f107a137&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM0M2LxLjvZia3UTPnnkuYwQHrNibhmfpzuOdViboHw5yCnH8TzQH7NLicbNib3yHoltSPX9BHhHSEvW20ZXH2FApicNSdqma7ydvMj9Tey6yIylzQ%2F640%3Ffrom%3Dappmsg%23imgIndex%3D7)

这套课程还提供了实训项目带教，帮你补齐没有项目经验的短板，每月两场直播带教，以下是过去一年直播过的项目(均有回放)：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=008cb82e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FM0M2LxLjvZhjUhhKJhZhK7Z1ibLshicyCLxXiaewwzSL6I0ib3xqH0BT3pNgz0DhOJAOA3jLkQzFxwR9Jrof8mmkIEr1RLG9NQGgxIL1pP5z55w%2F640%3Ffrom%3Dappmsg%23imgIndex%3D8)

↓ 上下滑动查看

这些项目是已经被大量同学验证有效的，可以被写进简历，大大增加你的面试机会和通过率！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bc3749fb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM0M2LxLjvZh7vBjsdm0UGkvTyfsFia8sRjFEZAPbHnFR34QibWmLZ0ebkQfSe1Ar2dD6loYZiaHiaJ69yudA0q3l2U2V9nbUXFsFB7oT6Va79wA%2F640%3Ffrom%3Dappmsg%23imgIndex%3D9)

更多实战安排和成功学员案例，联系班主任了解~

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=72d038b9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM0M2LxLjvZia3UTPnnkuYwQHrNibhmfpzuOdViboHw5yCnH8TzQH7NLicbNib3yHoltSPX9BHhHSEvW20ZXH2FApicNSdqma7ydvMj9Tey6yIylzQ%2F640%3Ffrom%3Dappmsg%23imgIndex%3D10)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=9c486d90&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5OTEwNjI2MA%3D%3D%26mid%3D2651933482%26idx%3D3%26sn%3D7e7b55a42198107340635d55e2d92de6)
