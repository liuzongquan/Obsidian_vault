---
title: "Anthropic公开内部代码审查最佳实践"
source: "PaperAgent"
category: "人工智能"
score: 78
published: "2026-10-17T14:17:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512717&idx=2&sn=a1abfabd57c32b9bc3da19c96cf4aa4d"
tags: ["Claude Code", "AI代码审查", "回滚率"]
---

# Anthropic公开内部代码审查最佳实践

Anthropic公开内部代码审查最佳实践：AI完成约九成代码编写，回滚比例下降超40%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512717&idx=2&sn=a1abfabd57c32b9bc3da19c96cf4aa4d)

## 内容

PaperAgent 2026-10-17 14:17 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac251326&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBjWMM5LCftx0qP91J2KARXkQU2UHZ9edJ3E0U8z3PnnRHBTB8AEmibEA8DunsWOmE6oEDdicVGMfbhPOiavUz7TkmmhtwjrOjANI%2F0%3Fwx_fmt%3Djpeg)

Claude 写了 **Claude Code** 约九成的代码，那还有人在读代码吗？出了事谁来兜底？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d3645a16&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwAfISGLGW3eVunDicicbqpQmLeDcx8micSJIuRGYrqlADtbUUDbPODgqUWkYe0ORT386YZeL5DOzgcApCMJHBDoH6K9xMVA1HjQ20%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Claude Code 团队发文公开了自己的答案。[清华：LLM竟也有惯性思维](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512683&idx=2&sn=1d518e072c0c96a6ab553a4160d145a9&scene=21#wechat_redirect)

今年 6 月到 9 月，合入 Claude Code 代码库的 PR 翻了一倍多，被回滚的比例反而降了超过**40**%。他们没有取消 **review**，而是把大部分的「读」交给了**AI**，把人的注意力留给真正需要人的地方。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9437e55d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBvSKUbqPhWUz43heF3Z1hnQJ7oyov8P4QRW5U2ibeNUNna7xYiczE9iabGUphEIh2VyTFLpEe18kG9gDoGMRicPVqZx4cV4CtkFLk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 一次变更的一生

*大部分路径是自动的，人的注意力只去风险所在的地方。*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=84aa0acb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAWjjaaFNTQEicicVeYarib73XaIsO4MGM8HmxtgN1IqqPZVicQ5FT7pRwO4LGt3dgJw1CcqdgxibibNeD7Wac88nCc4IMicbYsBD5L0M%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

一个变更从工程师的电脑（或者 Slack 里的一个 Claude 会话）出发，要过好几道关卡：

* **PR 之前**：Claude 先跑测试、构建和 linter，再由一个全新上下文的子 agent 复审 diff。
* **PR 之上**：必需 CI、Claude 代码评审、独立的安全评审，再加一道按风险分级的人工审批。
* **合入时**：合并队列在最新 main 上重跑全部检查，防止两个各自通过的 PR 合在一起炸掉主干。
* **合入后**：功能开关先给内部员工用，latest 通道先行，stable 通道跟在后面，出问题随时回滚。

## 七层防线，层层补漏

*每层抓住一些问题、漏掉另一些，没几样能穿透全部，剩下的交给回滚。*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8b72cb0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCfdf4iatFs8XsthLCjvicKicnLY58u1FxbkFoGHAszwe04icbyO9MJz35v855uk780EksHchPHZcF6Tp6LDxaJicmoX7W0WPFQsAs8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这套体系的精髓是「层」而不是「门」。几个值得单独说的设计：

**评审标准写在文件里。**`CLAUDE.md` 告诉 Claude 项目的栈、约定和目标，每次评审都会加载；`REVIEW.md` 由代码 owner 书写，说清楚自己那片代码「出事长什么样」，要求评审给出文件和行号作为证据，而不是凭名字猜。

**AI 评审的结论要过投票关。** 多个 agent 并行找 bug，另一组 agent 对每条发现投票，足够多认为是真问题才会发布。纯风格、清理类的意见直接丢弃——这些过滤策略都是在自家 PR 上 A/B 测过的。效果：引入 AI 评审后，收到实质性评审意见的 PR 比例从 16% 升到 54%。

**人工审批按风险分级，而且级别由变更决定，不由作者决定。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e9d83b3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwClhJboMeMaeL2AAHAtC05AYCwseDic15iaeI0RtmVovDtNbEAvP7odbDKXMKV7DiaSzoQOIoNe52mClqudibxvwX4RAFIUW6uSyvs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 事故就是评测集

*评测集随每次事故增长，评审器的任何改动都要对着全集打分。*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ad92ed56&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAPPTKCmVcd0IKdFm7EpL6HFqiaWDkd5y3ugFhc3dMiarDuqeEsxUV9WCF8M0gCCjnUiasoDTuThzIASMfwYxXiaHbhKdhT9cWq6vY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

评审器怎么越变越好？团队把历史上引发事故的 PR 连同修复和回滚收集起来，请熟悉代码的工程师确认每个 bug，建成评测集，评审器每天对着它跑分。改 prompt、换工具、升级模型，都先看分数涨没涨。

噪声的度量同样务实：按作者对每条评论的实际反应分类——修了、说误报、说是有意为之、说无所谓。他们的书面优先级是「先抓真 bug，再减评审轮数」。噪声在 agent 当作者时代价更高：人看到一个吹毛求疵的意见挥挥手就过了，agent 会老老实实再提交一个 commit，又触发一轮评审。

## 评审必须收敛

一个极端案例：某个 CLI 的 PR 一夜之间被 agent 作者和 agent 评审互相拉扯了 50 多轮。git blame 一查，评审反复标记的代码里约 59% 从第一轮起就存在——它不是每轮发现新 bug，而是每轮多翻出来几个旧账。

*收敛改动前后，内部 PR 的评审轮数对比。*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b64352a7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDT5IKPSDMBbBusQx7ibpCkNSbmwqjkojJib3G1VdxBx6j6uZh2pkqC5mHQAwERWEOc63Etm2keN5glDNJYAJ0Zee9L0aFH5vr90%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

团队给评审加了收敛机制：三轮封顶、之后只复审新 diff、按 bug 类别整体修、不重复已发布的发现。效果立竿见影：

## 人留在环中的五个位置

*五类决策留给人，其余全部交给自动检查。*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6de5f19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAOyu1Sxgxh1MCTaL4KLGQ54QGBbRWXicqQwY7FE6gGH9qgTfANCZrpLBfqJhOdT0EtvXrPZwZSibg4CqTjFxSBR1xtGmn3gIlhw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

把高级工程师从深度工作里拽出来抓一个低级错误，代价远高于一次自动评审。人的位置收缩到五处：

* **要不要做这件事**：方向、品味和范围，机器给不了。
* **高风险代码**：计费、自动更新、CI 工作流。
* **架构**：会成为别人模仿对象的范式。
* **读证据**：测试输出、跑了什么命令、截图、评审发现——说不出检查会漏什么，就别随手批准。
* **对结果负责**：每一个上线的变更都有一个具体的人兜底，不管代码是谁敲的。

## 没人再背整个代码库

*没人脑子里装着完整的 Claude Code，也不需要。*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=34e69a92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAtyBK1mDyZGMxDL4NdyibVPkg2GqiaTxaMdfAcyV4zS6O3mUNVMDRzeGkcMxqun926rDVgyHwibdVc8fn05GvfKoslNHD5XBMmHw%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

Review 的第二个传统职能是帮团队建立对代码库的共同理解。机器做了大部分阅读之后，这个职能怎么续？Anthropic 的答案是按需生成：想懂哪块代码，让 Claude 给那一小块写一篇 explainer，几分钟拿到，反映的是代码今天的样子。有人更进一步，让 Claude 建一个可视化小工具，按自己喜欢的学习方式来讲。

逐行读一个改文案的 PR 几乎学不到东西，而一篇针对你正要改动的模块的讲解，能学到很多。

```
https://claude.dev/blog/solving-code-review-at-anthropic/
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7a956429&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512717%26idx%3D2%26sn%3Da1abfabd57c32b9bc3da19c96cf4aa4d)
