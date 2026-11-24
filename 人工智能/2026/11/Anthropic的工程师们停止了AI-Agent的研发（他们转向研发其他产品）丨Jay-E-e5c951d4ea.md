---
title: "Anthropic的工程师们停止了AI Agent的研发（他们转向研发其他产品）丨Jay E"
source: "晚点再听LaterCast"
category: "人工智能"
score: 72
published: "2026-11-24T20:40:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247489620&idx=1&sn=7eb8da4f423e459c8e44558a0dee924b"
tags: ["Agent Skills", "Anthropic", "技能复用"]
---

# Anthropic的工程师们停止了AI Agent的研发（他们转向研发其他产品）丨Jay E

播客总结称Anthropic工程师主张少建专用Agent，转而沉淀可复用Skills并给出创建方法。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247489620&idx=1&sn=7eb8da4f423e459c8e44558a0dee924b)

## 内容

原创 Capihom 2026-11-24 20:40 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c7228040&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUNwPtic6UWKaLvnnPCIcgbWKEkJKb1uUOK5973yt6VJrJATOyh9U3VS134ScoJAVo8PHtJmN74ndtwcpGqBvoVOzXAQurlFCAlpWnoVjaSDE%2F0%3Fwx_fmt%3Djpeg)

不再为每个任务单独搭一个Agent，转而积累可复用的Skills。Jay讲如何从真实交付创建技能、用录屏教流程，以及何时该测试不使用技能的效果。

每天挑选一期硅谷AI科技值得关注的播客，让你与前沿同频。如果你现在没空可以收藏进 晚点再听LaterCast，在通勤、走路或做家务时一篇篇轻松听完

"缺少的通常是你自己的专业经验，而这正是 Skills 能补上的东西。"

"先把工作做一遍，再把它变成技能。"

"一个 Skill 可以大到一座资料库，也可以小到一句话。"

每遇到一种新任务，就建一个新 Agent，分别配置身份、记忆和指令，真的会让工作更轻松吗？

RoboNuggets 的 Jay 在这期视频中，引用 Anthropic 工程师的思路提出另一种做法：用一个能力较通用的助手，搭配可复用的 Skills，把精力花在积累工作经验上。他随后展示了几种创建、使用和检验技能的方法，也提醒，技能不是写得越多、规定得越细就越好。

这里的“少造 Agent”，针对的是为相近任务重复搭建专用助手，并不是宣布多智能体分工已经没有价值。

## 先分清：你缺一个助手，还是缺一套工作经验

Jay 用电脑作类比：模型像芯片，Agent 的执行框架像操作系统，Skills 则像安装上去的应用。需要一种新能力，未必要再买一台电脑，也可以给现有系统添一个应用。

一个通用 Agent 可能已经能处理不同领域的任务，但不知道你的客户背景、交付标准和习惯。与其再起一个新名字、重新配置一套助手，不如把这些专业经验整理成可调用的技能。

Skill 在形式上通常是一个文件夹，核心是 SKILL.md。开头的名称和描述，帮助 Agent 判断什么时候该使用它；正文说明怎样完成工作，旁边还可以放例子、模板或脚本。真正值得积累的，是完成任务需要的知识和判断，而不是助手的数量。

例如，写方案不仅需要“你是一位顾问”的角色设定，还需要知道一份合格方案包含什么、怎样组织内容、哪些表达符合你的业务。名称和描述就像工具箱的标签，写得不清楚，助手可能根本不会在合适的时候打开它。

Skills 已采用开放格式，因而具有跨工具复用的潜力。但格式相同，不代表引用的软件、脚本和权限在另一个工具中都能直接使用，迁移时仍要核对实际依赖。

## 最有效的起点：一起做对一次，再沉淀下来

视频把创建技能分成几个层次。最基础的一种，是请 AI 按 Skill Creator 的方法生成技能。例如，让它把客户电话记录转成一页提案，再提供自己过去最好的提案，帮助它理解布局和语气。

这适合你已经知道流程和交付标准的任务。更常见的情况是，要求并没有一次说清，真正重要的判断，是在修改过程中才显现出来。

Jay 更推荐先和助手一起完成一遍工作，提前告诉它留意过程中的做法与纠正，最后再整理成技能。他给出的提示思路是：

"我们先一起做一遍这项任务。请留意我们的做法和每次纠正，因为结束时，我希望你使用 Skill Creator 把这段过程整理成一个技能。"

随后，像带新人一样，一边做、一边指出哪里不符合要求。结束时，提取有效的步骤、例子和判断依据；第二次遇到新的边界情况，再继续修订。

先用真实交付检验流程，再把有效经验写进技能，比凭空列一长串步骤更可靠。 Jay 用自己制作视频动画的流程举例：动画需要反复做，他便把反馈逐步沉淀到 animate 技能中，让不同视频保持较一致的设计。

这里重要的不是把聊天记录全部保存，而是弄清哪些经验值得复用。一个偶然的修改，不必自动变成以后每次都必须执行的规则。

![Jay 的示例提示：先一起完成任务，保留过程中的纠正，再用 Skill Creator 整理为技能。](https://wechat2rss.bestblogs.dev/img-proxy/?k=8b4691af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FUNwPtic6UWKbbP2hNtu3N9OCyOMayqQibT2pebDwqV5vRHgAJYficribpRn7MApXE9fa935Wdy4ttUGL1HO1jxbFXGO3cQKH4WTxrWB7bT7Hiaia0%2F640%3Ffrom%3Dappmsg)

Jay 的示例提示：先一起完成任务，保留过程中的纠正，再用 Skill Creator 整理为技能。

## 难以描述的操作，可以先演示给它看

有些任务的困难在界面上：按钮在哪里，先选什么，为什么这里要停一下？长篇解释可能不如亲自操作一次。

Jay 演示了 Claude 桌面端的“Record a skill”：开始录制，完成任务，同时讲清自己点了什么、为什么这样做，再结束录制，让 Claude 根据过程提出技能草案，检查后保存。

例如，每周要从没有连接器的供应商网站取资料，就可以先演示一遍操作。这个例子解决的是“怎样把流程教给助手”，不等于录完以后，每个网站都能稳定自动运行。

录屏能把难以用文字说明的过程变得可观察，但生成的技能仍需要用实际任务验证。 登录、页面变化和可用工具，都会影响后续执行。

按 Claude 的官方说明，这项录制能力位于 Mac 桌面端的 Cowork，受套餐和功能可用性限制；它不是所有 Claude 界面里都必然存在的按钮。

## Skill 不一定是一份操作手册

视频中很有用的一点，是把 Skill 从“按顺序执行的步骤”里解放出来。Jay 展示了几种用途不同的技能。

一种是资料索引：把客户资料、购买记录、沟通历史等信息的入口组织起来。需要写客户沟通内容时，助手先找到相关背景，而不是每次从零猜测。它更像一张查找资料的地图，底层信息能不能访问，仍取决于实际的数据连接。

另一种是交付物规范：把品牌颜色、字体、布局和示例集中保存。Jay 说，他的视频配套 PDF 就靠这类技能统一设计。它不只是要求“做得好看”，而是让助手知道“我们的东西应该是什么样”。

还有一种是定义：用很短的说明约定一个词的含义。例如，他用 wildcard 技能表达自己希望获得更大胆、出乎预料的想法，不必每次重新解释。技能也可以只是几行提问要求，帮助人逐步审视一个计划。

技能的长度，应由它承担的工作决定：流程、资料入口、设计规范和概念定义，并不需要写成同一种模板。

这也解释了为什么复用现成技能有价值。可以先从官方或可信目录里找，再让助手结合自己的工作推荐和调整。目录中的安装量能说明流行程度，却不能代替检查内容、脚本和依赖。借来一个技能之后，还要验证它是否适合自己的资料、业务和交付要求。

## 技能越成熟，越值得偶尔不用它试一次

视频最后一个层次有些反直觉：有时，应该让模型在不调用原技能的情况下做一次同样的任务。

Jay 转述 Claude Code 团队关于精简指令的经验，认为旧模型需要的详细限制，到了新模型上未必仍有帮助。他没有建议观众直接把所有文件删掉，而是提出更容易比较的办法：同一个任务，分别在使用和不使用原技能的情况下运行，看结果有什么不同。

"你的操作流程，可能建立在旧的认知，以及当时模型能做到什么之上。"

他用动画继续举例：技能能保留已经认可的设计，但偶尔放宽风格限制，也可能得到自己从未想到的新方案。如果旧步骤把新模型牢牢锁在过去的做法里，经验就会变成束缚。

保留一个技能的理由，应该是它仍能改善真实结果，而不是它曾经花了很多时间才写出来。 比较时既看是否符合必要要求，也看是否减少返工、有没有更好的办法；若不用技能反而更好，就值得检查哪些约束已经过时。

因此，这期内容最终指向的并非“尽可能多装技能”。更实用的路线是：从重复工作出发，把有效经验组织起来，复用、验证，再随着工具能力变化继续调整。

![旧流程可能只反映编写时的能力上限。Jay 建议用同一任务比较调用与不调用技能的结果。](https://wechat2rss.bestblogs.dev/img-proxy/?k=a175112a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FUNwPtic6UWKYI74qIgZQicO4Cm0ZLRlSDgr7cX09Fz8AwAFLticQ2QKrmMNjmdeWVswQFV7kh0hesN9wr0JwoahfRRrM1U7bvDDKnlIyKqq1rU%2F640%3Ffrom%3Dappmsg)

旧流程可能只反映编写时的能力上限。Jay 建议用同一任务比较调用与不调用技能的结果。

## 写在最后

可以先挑一件你经常返工的任务，和助手认真完成一次，把好结果、关键修改和判断依据留下来。下次再做时，检查这份技能是否真的让交付更稳定、让你少费心。 不必先建一个庞大的技能库，也不用追求管理多少个 Agent；让一项真实工作逐渐变好，就是值得继续积累的起点。

内容来源："Anthropic's Engineers Stopped Building AI Agents (Here's What They Build Instead)"丨Jay E | RoboNuggets（嘉宾：Jay（独白））

原视频：<https://www.youtube.com/watch?v=IMSYKloMFrE>

相关文章

* [《Claude Code 实战：如何用一个工具支撑整个小团队丨Aakash Gupta》](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247485646&idx=1&sn=cf7fce1f981449dd556c30bbc55eb0da&chksm=f51d3031c26ab927b4982ba4b3c497f5050d2cce583adf3377e6c327bf98e1a805da45cfe785&scene=21#wechat_redirect)
* [《Amplitude创始人：为什么未来是全自动软件开发？丨Delphi》](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247485399&idx=1&sn=2b759eacb461c57e4272f2b2bb55b5b8&chksm=f51d3f28c26ab63e2806d5c633087bc8bf1a4338d0c570cd6743ba6dde50490abe425d9b3e69&scene=21#wechat_redirect)
* [《史上增长最快产品：ChatGPT团队如何运作丨Lenny’s Podcast》](https://mp.weixin.qq.com/s?__biz=MzcxMDA5NTI0OA==&mid=2247484577&idx=1&sn=11ce6c5d92c1cd734250cbac563507c1&chksm=f51d3c5ec26ab548a128c823b0c1f9366108997d898f4c79876230dce415b2fa9aa843ca13c4&scene=21#wechat_redirect)

如果你现在没空，可以收藏进晚点再听，通勤、走路或做家务时一次性听完⇣

⇣ 关注我，每天为你更新硅谷最新的 AI 创业／科技播客总结，让你与前沿保持同频 ⇣

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f8182111&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzcxMDA5NTI0OA%3D%3D%26mid%3D2247489620%26idx%3D1%26sn%3D7eb8da4f423e459c8e44558a0dee924b)
