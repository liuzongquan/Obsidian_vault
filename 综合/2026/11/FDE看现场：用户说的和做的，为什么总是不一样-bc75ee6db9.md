---
title: "FDE看现场：用户说的和做的，为什么总是不一样"
source: "人人都是产品经理"
category: "综合"
score: 63
published: "2026-11-20T12:32:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651934676&idx=3&sn=726d3ddeaf7a0b992fdc155b132c89ae"
tags: ["FDE", "现场观察", "AI落地"]
---

# FDE看现场：用户说的和做的，为什么总是不一样

前沿部署工程师复盘企业AI项目落地，指出访谈流程与现场实际操作存在差异，强调实地观察的价值。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651934676&idx=3&sn=726d3ddeaf7a0b992fdc155b132c89ae)

## 内容

原创 利平 2026-11-20 12:32 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8a63b178&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQEoUVWXibsfhWa3Ny63Ry7439dicwJRgbhsCmb3l0TV19pSB0hQEH8ibwpFqKx1BraBNKcuficLuvqLKibVeicgNYVzQqOibH6cf5WRm8%2F0%3Fwx_fmt%3Djpeg)

访谈问不出的流程，现场能看到

> ❝
>
> 用户跟你说的流程和实际操作的流程，往往不是一回事。FDE进场第一周在现场看到的常规操作、异常处理、工具组合、协作方式和人的因素，比后面三个月的访谈和分析都要值钱。

去年在一个大型企业做AI项目，刚进场那周，和业务方开了三场会，HR、IT、一线操作员都坐过。他们跟我说流程是这样的：员工提交申请→审批→系统录入→通知发放，文档里写得清清楚楚。

但第一次去现场，我在工作台坐了一下午，看到的完全是另一回事。

早上10点，一个员工走到HR姐姐桌前，递了张纸。HR没看系统，直接拉开抽屉翻纸质申请单。翻了五分钟，找到了上周的一张。员工在纸上改了个数字，HR就签了字——整个过程没打开过电脑。

我当时就懵了，这不按流程走啊。

后来才明白，系统在三年前上线，但审批权限一直有问题。某个人权限设了一半就离职了，新来的人没人教怎么改，就只能回到纸质操作。现在每周都有一堆纸质单据堆在那儿，系统里的数据其实已经对不上了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1371a21f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FibEdImMv0CQH7zT7sG5YguI0xRLVR4WfEUo5cccolS5KgAvh71YjAPanNar6Ox0InwXEEbdaNBS7xTickZfqAEHN3icA5JudHNiaJA2ekZMewxE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这就是为什么我会认真对待现场观察的原因。

## 01访谈说不出来的东西

在之前的项目里，我做过N次访谈（标配技能，对吧？）。拿着提纲，问用户现在怎么做的，有什么痛点，想要什么样的解决方案。用户回答得很仔细，笔记记得也很满。但真正上线以后，还是会发现一些意料之外的问题。

问题在哪呢？用户说的是他们“以为”自己在做的事。

一个很现实的例子：有个流程，用户跟我说是这样的：第一步做A，第二步做B，第三步做C，线性的，逻辑清楚。但我去现场看，发现他们经常是先做B，然后根据B的结果决定要不要做A，C有时候放在最后，有时候穿插在中间。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecb887b2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FibEdImMv0CQH9utYKricgn4Zh7TZeWNXQTgbyyIxdic1h6UsLkGUU6oiczTHlRw2YIQIl43UqZVQYdwmEOPv9jcVibjwdq8GjszJmQBYQSVIQicTk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

为啥？

因为系统的限制：B必须先跑起来生成数据，他们才能判断A值不值得投入。

用户没有故意隐瞒，这是因为工作了两年，这个“异常”已经变成了他们的日常，他们根本没意识到这已经不是文档里的流程了，而且会默认为我也会知道。

还有一种情况：用户会告诉你他们用了五个系统。但实际操作的时候，他们用了七个，其中两个是非正式的——某个部门自己搭的小工具，或者一个Excel宏命令。这两个工具在企业里没有编制，甚至IT部门都不一定知道，但一线人员离不开它。

这些东西，问多仔细都问不出来，因为用户自己都没把它当回事。

## 02现场看什么

在客户现场待久了，我发现我在看的东西其实就那几类：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=212bd1a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FibEdImMv0CQEcKPEwIUbw1rQ8bMYgQaB9ABAdicUtCLLVC0Gpg0Xj7NVlCmNAasc1YE9TiaGNU7Dc9B93jW6qOKHOAfBFwczObZQgwfdkZvgRY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**第一类是常规流程**

不是看他们说的流程，是看他们实际操作的步骤。

我会拿个笔记本在他们边上坐着，记他们每一步按了什么按钮，用了什么数据，产生了什么结果。特别要注意的是，他们会在某些地方停顿——这个停顿往往意味着有规则或限制。比如，他们在某个环节停下来，打开一个文件夹找资料，这就说明系统里没有这个资料，他们得手工补。

**第二类是异常**

没有流程能完全按计划走，现实中总是有意外。

某个数据格式不对、某个审批人不在、某个字段系统里填不了——关键是看他们怎么处理这些意外。

有的时候他们有正式的处理方法，有的时候他们就是“先这样处理，等某个人回来再改”，其实根本没有解决方案，申请就卡在那儿不动了。

**第三类是工具组合**

他们用什么工具完成工作。

不仅仅是软件系统，还有纸、Excel、那个部门专用的小系统。更重要的是，这些工具之间怎么配合。

某个数据要从A系统复制到B系统，这个复制的过程有时候是自动的，有时候是手工的。一个流程可能需要六个系统联动，但其实有两个系统的数据是手工对接的。

**第四类是协作**

职场上的大多数工作都不是一个人完成的，可能要好几个部门参与；中间的等待时间、沟通成本、来回确认的次数，这些在访谈里根本体现不出来。

我记得有个流程，表面上看只需要两天。实际上，因为要等部门领导的审核，两天经常拖成两周。

**第五类是人**

某些工作流程不是因为系统或规则，而是因为那个人。

有的流程是某个老员工凭经验走出来的捷径，有的瓶颈是因为某个审批人特别谨慎，如果这个人离职了，流程立刻就变。这种信息对产品设计很重要。

## 03从观察到确认

现场看到的东西，再回来就要验证。

一般我会整理出来，制作一份“实际流程”的文档。逐步的、包含所有细节的操作流程。包括每一步用什么工具、可能遇到什么异常、异常怎么处理等等。然后我会拿着这份文档回到客户那儿，和一线人员一起过。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=135f8c2e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FibEdImMv0CQEZrfn6GLCcicg7p3QmIeoJeBA2l6KJTcib2UV1m0fhxR8j7oTfhxia84dnAcHtfkVeNjjhJnznibpAvKJuGIiaygPHvzhVGgmHTDMc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个步骤很关键。

我不是问他们“你们是不是这样做的”，而是说“我看到你们这样操作，对吗”，指着具体的步骤。

通常这个时候，他们会纠正我。

“这一步不是这样，是那样。”

“这个异常我们经常碰到，但还有另一个异常你没看到。”

“这个系统现在其实用得不多了，我们都用那边的工具。”

这样反复确认两三轮，就能得到一份比较完整的实际流程图。然后，我会制作第二份文档：实际流程和文档流程的对照，哪些地方不一样，为什么不一样——有的是系统限制，有的是规则限制，有的是人的选择。

这份对照表，是后面设计产品的基础。

我不是去解决用户提出来的需求，而是去解决现实流程和理想流程之间的卡点。这两个东西往往是不同的。

## 04这对需求有什么改变

我见过很多项目一上线就碰到问题，最根本的原因就是需求定义偏了。不是因为需求分析的工作量不够，而是问的问题本身就错了。

现场观察改变的是，我不再问“你想要什么”，而是先看“你现在怎么做”。然后在这个基础上，再问“你为什么这样做”和“如果要改进，应该怎么改”。

这样定义出来的需求，至少是基于现实的。

有的时候，用户自己都没想清楚要什么，但一旦你把他现在的流程讲出来，他立刻就知道问题在哪儿了。

有个例子：客户说要做一个协作平台。但我去现场看了以后发现，他们的核心问题其实就是五个系统之间的数据对接，整个“协作”的问题，其实就是数据不同步导致的。需求瞬间就清晰了。

另一个项目，客户说要提高审批效率，访谈的时候我也是这么记的。但现场观察以后，我发现真正的问题不是审批流程，而是数据收集环节。一线需要花一周时间从各个地方收集信息，然后才能提交审批，数据收集快了，审批自然就快了。

这两个例子都说明一个事：**看现场，你能发现用户自己还没意识到的真实需求。**

我现在的做法就是这样。每个新项目进场，除了访谈，我都会抽出时间在现场待几天。这几天的观察，往往比后面三个月的分析都要值钱——因为它告诉我真实的起点在哪儿。

从这个起点出发定义的需求，后面的设计、开发、测试就都会少走很多弯路。用户也会更有信心，因为他们感觉被真正理解了，而不是被问卷调查理解了。

本文来自作者：利平

[![](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651934676&idx=3&sn=726d3ddeaf7a0b992fdc155b132c89ae)](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651933026&idx=1&sn=acab036d80203b82f37c181aba9d9de7&scene=21#wechat_redirect)[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=84375d24&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQFGvviajPyg5DDmlDO6uSE0GeMbQD3K3R1PBzCtvsZ3fLJF66lUhTndMgDOlq69aicvdSH53mXPuj1WJPplgUUFbDwE9lEHHp4kg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651930756&idx=1&sn=62f5d5717ed43d9d8067360d71a1b1cb&scene=21#wechat_redirect)

[![](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651934676&idx=3&sn=726d3ddeaf7a0b992fdc155b132c89ae)](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651933350&idx=1&sn=4c1520210227449f9db0fd848f1663a0&scene=21#wechat_redirect)[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bd7e5e82&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FibEdImMv0CQHZ0VtpObf0tUMPwbVZ7pdYPJZz6cbQvmrRLjZrXekSJswu5ibyAvaQeXf3blosJwFicq9Jia8ic4s6picmPWcwb2ic36h7BiaBibe7sFs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651931652&idx=1&sn=3d7cb4bc4565569d9463b3d4411dc771&scene=21#wechat_redirect)

[![](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651934676&idx=3&sn=726d3ddeaf7a0b992fdc155b132c89ae)](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651933706&idx=1&sn=aa09e7ea8c7bc4d35e261f81c26721bc&scene=21#wechat_redirect)[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0d74f7ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FibEdImMv0CQEGcnjwuI827S4NsBsGX1qCMYExXkPmmykATkpB2mIObGr6RQ9SuwSZ6VQia3mYyRcqib2g0aeMURRtdiaWTZByGGZibbeWrDEmb7o%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MjM5OTEwNjI2MA==&mid=2651932080&idx=3&sn=ecc14e0456bdfe4ce99bb6e4035c16e3&scene=21#wechat_redirect)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=96d00306&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5OTEwNjI2MA%3D%3D%26mid%3D2651934676%26idx%3D3%26sn%3D726d3ddeaf7a0b992fdc155b132c89ae)
