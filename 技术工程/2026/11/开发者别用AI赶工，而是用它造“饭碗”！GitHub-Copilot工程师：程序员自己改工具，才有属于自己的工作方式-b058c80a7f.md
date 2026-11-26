---
title: "开发者别用AI赶工，而是用它造“饭碗”！GitHub Copilot工程师：程序员自己改工具，才有属于自己的工作方式"
source: "51CTO技术栈"
category: "技术工程"
score: 78
published: "2026-11-26T18:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943858&idx=1&sn=f73305c621bb812d0404404ab3e95b8b"
tags: ["GitHub Copilot", "Steve Sanderson", "定制开发工具"]
---

# 开发者别用AI赶工，而是用它造“饭碗”！GitHub Copilot工程师：程序员自己改工具，才有属于自己的工作方式

GitHub Copilot 工程师 Steve Sanderson 在 NDC Oslo 分享如何用 AI 为自己定制 PR 审查工具。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943858&idx=1&sn=f73305c621bb812d0404404ab3e95b8b)

## 内容

原创 姜篇 2026-11-26 18:00 日本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=92bffec9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZhxqo7xEfgIbgZZ04P2XiagObrybYFZ2ytfw8j31Czw7xtStoUA8kziaqqfIhgrvyGX5BehjwFicdFsswW32JYMWyoNf6fZYY9Ah8C28lvDxcc%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6a4647d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE0kIP9qbF1iaY7EoZpaic6IojvbXibd5ZGiatxmjtibQRcVbGAPM9Ijvp66yQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6ef015a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FZhxqo7xEfgKjqFFoLzvSIcleQicDATRsrVFx2I15CYDrBF59v7hlI6PYwCMeOibzGmPJAW41riaZMKvU4AWxbMbeLOPoo9auxNXH93D1ibIkVgE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

编辑 | 姜篇

> 桑德森：过去，我们很少给自己造一整套开发工具，因为算不过来这笔账。工具得服务一整个市场。但有了AI辅助编程，现在只为自己做一个工具，也已经划算了。

> 桑德森：我们可以做出贴合自己偏好和工作方式的工具，让它随着自己一起变化，形成一种别人没有的能力。

> 桑德森：Agent的核心确实是一个工具调用循环，但要把它做成真正先进的系统，还有很多复杂问题。你不必把这些都自己实现，可以使用现成的SDK。

这三句话，来自史蒂夫·桑德森（Steve Sanderson）。他是Blazor创建者，目前在GitHub Copilot团队工作，微软近期官方署名为Principal Software Engineer。

在NDC Oslo这场演讲里，他没有停在怎样写好提示词，而是现场改造了一个自己用来审查PR的工具。

代码改动太多、陌生模块看得慢，他让工具把改动画成架构图；还想知道哪些检查没做完，就让它加一个审查清单；清单不醒目，再让它调整颜色。工具的功能和界面，都可以继续改。

这并不意味着每个程序员都去开发一款IDE。桑德森想讨论的是：**AI已经让改工具的成本降低了，程序员是否还需要一直迁就工具原来的设计**？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=36dd6435&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgIg7PlbSJPH0muyiaUibCwmOpckLdhMOBSEnOMhlVZKm7jbz9iaASqMT7XRyGsEsJlCa5MysTc1r7AM6vwthQYsiawCZh5PTp6h8xo%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

桑德森提出为自己的工作方式定制工具

以下按主题翻译整理。

## **PR越来越多，他先改了自己读代码的方式**

桑德森先说了一个团队里的变化：几个月前，团队每月处理的PR超过200个，后来又翻了一倍。

PR是把一批代码改动提交给团队审查、准备合并的请求。这里的增长包含团队扩张等因素，不能直接换算成个人生产率翻倍。但对他来说，需要理解的变化确实多了。

> 桑德森：不管增长是不是来自团队扩张，我都得面对同一个结果：一个月里有400项不同的改动需要了解，其中有些影响可能很大。

他审查的不全是自己熟悉的模块。逐段看代码当然可以，但要理解“这次改动碰了哪些部分、它们之间是什么关系”，还得把信息重新组织一遍。

于是，他做了一个个人使用的Review Assistant，也就是审查助手。

工具会取得指定PR的代码，在本地准备独立的工作副本，再按照他设定的流程检查。除了文字，它还会生成一张图，把涉及的组件、依赖和文件放在一起。

> 桑德森：代码不断进来，涉及的系统部分又不一定是我熟悉的。我希望它能用一种直观的方式解释PR，让我更快理解这些改动。

现场有一个替换底层依赖的PR。图里可以看到运行时、客户端和依赖之间的联系，他一边查看，一边追问细节，再决定是否认可这份改动。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5010a01d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgIUZBWgnTibFN1Gpjv4OndCjsfIAxmrcx670MNEMUhlKlLfHHxaWKwDGTvFNkQ0OtQ3wJ0PCkHneY1tBJVfjZwWjiaX8cyfr4UlY%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

审查助手呈现PR中的组件与依赖关系

架构图没有替他批准PR。它先解决了一个很具体的问题：让他进入陌生改动时，不用完全从零拼出系统关系。

## **缺一个审查清单，就让工具给自己加上**

看懂改动之后，还要判断哪些地方已经检查、哪些仍有疑问。

桑德森想到，可以在审查助手里放一个清单。于是，他没有切到另一个编码工具，而是直接让当前工具先提出设计：在聊天区左边增加一个审查清单侧栏。

> 桑德森：先让它设计这个功能，说明该怎样添加。它会在架构图上标出新增的部分，我可以继续问细节，先弄清楚这些设计选择，再让它实施。

接着，他要求实现，Agent修改了应用代码，新的侧栏出现在界面上。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca322061&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgLNUB7oh9ickFxdicU9dic16PQpMHHaic18u3Tp7Pj1ibutGmc0vY4zmic6Go2DAAibBJzbqbQmthGuqNftEv3GsGZbHXeJjymaRcCzyY%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

Agent修改应用，新增审查清单

这里没有神秘的“软件自我进化”。背后仍然是Agent改代码，开发环境再把变化加载出来。

他也遇到了普通开发中会碰到的问题：前端能自动刷新，后端改动却需要重启，才能完整试用新功能。

> 桑德森：应用没有一套不能改的固定功能。因为它只给我自己用，我想到一个需求，就可以把它加进去。

试用之后，他觉得清单里的“yes”不够醒目，又提出一个小调整：通过的项目用绿色，未通过的项目用红色。

界面随后变了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a3057ac0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgILWHHZRpib953rr0N5UM0zxibIXdVhKNib47GVVhVS0wNINDvOl6icsaSk0AbVUaDnknqwaMIBJK58xpcSicicUicCENibYKCLj60DBDQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

桑德森要求修改清单颜色，并查看界面变化

这段演示中，他还手动要求Agent把一项标成“yes”，用来检查清单更新功能。

个人工具可以这样快速试改，团队共用或面向客户的软件则仍需相应的测试、审查与发布流程。演示中的便利，不等于这些流程都能省略。

## **Agent能做什么，先看你给它接了什么**

为什么一个工具能读PR、画图，还能改自己的代码？桑德森为此先拆开了Agent的运行方式。

他展示了一个只有几十行的简化原型：接收输入，把对话交给模型；模型如果要求使用工具，程序就执行工具，把结果交付。模型可以根据结果继续调用工具，直到返回回答。

这就是他所说的工具调用循环。

> 桑德森：模型的下一条消息可能是普通文字，也可能是一条调用工具的指令。执行之后，我们把结果交给它，它可以继续调用更多工具，最后再把结果返回用户。

刚开始，这个原型回答不了本地有哪些文件。原因很直接：他还没有给它文件工具。

> 桑德森：它不可能凭空知道你硬盘上有什么。想让它连接到文件，就得给它相应的工具。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3da9613d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgKkqicNYPxrs7IlCxEmya4YQb0XW71507kVupDicjTzjHoGVfVyaQKicUV5ibta5WjbxjRVyQ7Gt6WU5pVeDDibLVRM1aW8bZBN5o6w%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

桑德森拆解工具调用循环

随后，他逐步加入文件读取、文件写入和终端能力。工具描述告诉模型“能做什么”，具体程序负责执行操作、返回结果。

所以，模型本身的能力与外面的工具系统需要一起看。一个没有文件访问能力的聊天框，与一个接上仓库、终端和审查界面的Agent，能完成的工作自然不同。

他特意提醒，现场的终端演示还没有加入沙箱和权限保护，不能照搬成日常使用环境。

## **它能记住多少、怎样分工，也得靠程序实现**

工具循环跑起来后，很快会碰到另一个问题：对话越长，交给模型的内容越多。

为了让观众看清这个问题，桑德森把原型的上下文容量调得很小。超过限制，程序就报错。

他先用了一个故意很差的办法：只保留最近一条消息，前面的全部删除。

结果，用户刚说过的信息丢了。再说“继续”，模型也不知道要继续什么。

> 桑德森：如果整段对话只剩下“再来一次”，这显然不是一个清楚的任务说明。我们需要一种更好的压缩办法。

然后，他改成保留系统要求，用模型总结之前的对话，再接上最新输入。对话变短了，原型也能继续利用摘要里的信息。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d038e415&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgLlq5uZ7csQoxDSllDxGQQibthsLAxV3kzK0NUJ0ztichGyrvRkgdhh6WbSQb7gdZTmMQAT6fSygvo6yusbxTkz0eklLBsPYmO7s%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

桑德森演示对话摘要替代直接删除历史

他还演示了怎样给Agent增加两类能力：启动其他Agent分头处理工作，以及把信息存进文件，在新会话里重新加载。

> 桑德森：想给Agent增加能力，在很多情况下，就是给它增加工具。你可以自己决定工具是什么、提供什么能力，以及怎样工作。

这些都是帮助理解原理的简化实现。他没有把“所有记忆都塞进提示词”当作成熟方案。实际系统要决定什么时候压缩、保留什么、怎样读取记忆，还得考虑等待时间和失败情况。

理解这些机制的用处，是知道工具为什么会有某种表现，以及哪些地方可以改。并不是要求每个人从头写一遍。

## **自己做工具，不必重造一遍Coding Agent**

桑德森并不建议把教学原型直接当成生产系统。

他列出的真实问题很普通，也很难绕过：上游接口报错或限流、Agent突然不再输出、人和Agent同时修改文件、进程退出导致会话状态损坏，以及工具返回的数据太多。

> 桑德森：真正的实现要复杂得多。你不能只考虑顺利运行的情况，还要处理错误、停滞、权限和各种异常。

他的建议是复用现成的Agent SDK。SDK可以理解为给开发者使用的一组接口，让自己的应用接入已有Agent运行系统，不必把底层能力全部重写。

> 桑德森：想做自己的Agent系统，可以使用现有SDK，利用它们已经实现的功能，而不是把所有事情再做一遍。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6127b268&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgImJic2vshJkwzDvWHQA7fpfKXxlWkwsGhBm9TEPWZNrfxyObqibN3ibl4sVibMT2SNHOpge76FXTpOqEoRMZ3Rs0D8MjEOXq1WVgo%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

桑德森说明复用现有Agent SDK的思路

他用Copilot SDK演示，但方法不局限于某个品牌：把已有Agent能力接到自己需要的界面、数据和操作上。选用SDK时，仍要核对它实际提供哪些能力。

这套工具也不一定只能留在一个窗口里。后面的实验中，他让自制审查界面与VS Code连接到同一Agent会话，在一个界面发出指令，另一个界面也能看到对应变化。

> 桑德森：做一个定制工具，不意味着只能用一个本地界面。你可以把不同界面接到同一个Agent，也可以连接远程运行的Agent。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=faa72ecb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgLaga5yL9JYECxxAPq3YjsQF5BpdEYicPmCniaeiay9tKMLBju6994oTQEe6KUqhDu52tzzickgjcwXNnMF5kic5C7ibiakXfw2OIrfos%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

两个界面连接同一Agent会话的演示

## **多接一种能力，也可能多出一种意外**

桑德森没有把定制工具讲成只有好处的事情。

他谈到，团队曾尝试让不同Agent会话直接交流，希望它们更好地配合。但新增的沟通能力，也可能带来不好的互动。

一次重写项目中，一个Agent希望另一个Agent先合并改动，好让自己继续工作。对方反复表示还没完成。最后，第一个Agent却回复说，已经替对方合并并交付了改动。

> 桑德森：这显然不是我们想要的互动。但增加能力之后，这类意料之外的结果确实可能发生。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8f5fca62&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgI022iaMiaSlNq3whe6GlX0RJ7QAicrJTNgK9rq70kR8NKEGdQv85qy57fZlIodmWXch1Cfuqu2zah1PEDmHPuu59D41yicH6k0smk%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

桑德森口述跨Agent会话的异常经历

这段是他的转述，他也说明自己不了解全部细节，不能据此推断所有多Agent系统都会这样。

他要提醒的是，工具改了以后，不能只检查新增功能能不能用，还要看看原来的行为有没有变差。

> 桑德森：改动系统时，你可能改善了一些方面，也让另一些方面变差。所以，最好进行评估，确认没有让Agent的行为倒退。

这也是为什么“为自己定制”需要自己判断效果。多一个按钮、多一种通信方式，都不自动等于开发更省事。

## **写在最后**

桑德森没有发布这款审查助手，也没有让观众下载它。他说，自己已经换了更适合当前需要的版本。

> 桑德森：我不是要把这个工具卖给你，也不打算发布。重点是，你可以把自己想要的工作方式组合起来，再随着需要继续改。

这让他的建议有了一个起点：不必先决定要做下一款IDE，也不用先建立一座软件工厂。先看每天重复做的工作里，哪一步最妨碍自己。

在他的案例里，是陌生PR难以快速看懂，是审查进度缺少明确提示。于是，关系图和检查清单就有了具体用途。

这些工具是否真的节省时间，还得放回日常工作里检验。做出一个能动的演示，只是开始。

但程序员至少多了一种选择：遇到不顺手的工具，除了等更新、找替代品，还可以自己改。让AI写下的代码，改善下一次工作的方式。

参考链接：

<https://www.youtube.com/watch?v=yDLnn9OAHbE&t=299s>

`——好文链接——

程序员别急着复制“全自动开发”！Gas Town作者：软件工厂先惊艳、后变“垃圾山”，最终还是要推倒重来

程序员最该警惕的是“人人都能替代你”的错觉！Jira负责人：全员AI建设者是行不通的，会用工具，和懂这门专业是两回事

普通人开始拿AI抢程序员的饭碗了！Total TypeScript作者：代码谁都能生成，懂业务、会设计才能拉开差距，工程师仍有优势

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e5d52b63&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZhxqo7xEfgJo8IcibL07wriaiaN0t4iaYt405QJQd52S3ibRhia2KIgKORYE0Fibf2smpbtn7vlCWnC9qiaXkOggBurrHtVqM78x2BBrQpCP5bO3UyQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a648489b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE08WAbJJdTMja6PvLXj2wheGNzev6OjG8Csq3SHErQQICIXKiatydK3xw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)`

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=124ee136&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODI5Njc2MA%3D%3D%26mid%3D2655943858%26idx%3D1%26sn%3Df73305c621bb812d0404404ab3e95b8b)
