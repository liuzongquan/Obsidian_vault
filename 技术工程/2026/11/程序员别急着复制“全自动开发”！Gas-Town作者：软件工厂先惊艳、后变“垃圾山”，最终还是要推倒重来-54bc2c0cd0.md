---
title: "程序员别急着复制“全自动开发”！Gas Town作者：软件工厂先惊艳、后变“垃圾山”，最终还是要推倒重来"
source: "51CTO技术栈"
category: "技术工程"
score: 82
published: "2026-11-25T18:06:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943844&idx=1&sn=90bad1325c95a343639b7fa7db3486ec"
tags: ["Steve Yegge", "Agent编排", "软件工厂"]
---

# 程序员别急着复制“全自动开发”！Gas Town作者：软件工厂先惊艳、后变“垃圾山”，最终还是要推倒重来

Steve Yegge讲述用Agent管理Agent的软件工厂实践，系统易膨胀成垃圾山需推倒重来。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943844&idx=1&sn=90bad1325c95a343639b7fa7db3486ec)

## 内容

原创 姜篇 2026-11-25 18:06 日本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d64bd971&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FZhxqo7xEfgKDkQGLQHybLSY777zxC14cCGVJ4TrKSdD1ZIdoG1EPFvlLwtj7Tx35W3YYPbskvjjwfDyZsgv46FX9hicYWW54MMJQy4RjfQAI%2F0%3Fwx_fmt%3Djpeg)

耶格：我反复遇到同一种情况：模型先做出一些很棒的东西，后来整个系统却变成一座垃圾山。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6a4647d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE0kIP9qbF1iaY7EoZpaic6IojvbXibd5ZGiatxmjtibQRcVbGAPM9Ijvp66yQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=48415f28&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FZhxqo7xEfgJAEc9r3iaLOMQqGic4IwSbPVpzSIfPd83ubFpkCTbcoYKXtKDO8ueLdTCh7rUkKEyxyZmThjHd6xIkk6YB4XsM2JiaS9SaIWgQqY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

编辑 | 姜篇

> 耶格：我反复遇到同一种情况：模型先做出一些很棒的东西，后来整个系统却变成一座垃圾山。我已经不得不把它推倒重来好几次了。

> 耶格：你说的每句话都会被记录下来，但这些记录只往里加，没有人清理。你不断改变主意，所有历史决定也就越堆越多。

> 耶格：在我自己的项目里，部署的Agent越多，需要的人也越多。管理员、会计、律师，连我自己，都成了工作推进的瓶颈。

这几句话，出自Beads和Gas Town的创建者史蒂夫·耶格（Steve Yegge）。他有约40年软件从业经历，曾在Amazon、Google和Sourcegraph工作，也参与过AI编程助手Cody的开发。

过去一年多，他一直在尝试让Agent管理Agent，并把这套“软件工厂”用到自己长期维护的游戏上：玩家提需求，Agent接活，有些工作不再需要经过他转交。

代码确实开始自动产出了，留下来的工作却比他预想的多。

玩家嫌更新太快；部分Agent一夜没有推进任务；一句临时提醒会被记成长期规则。限制越加越多，最后系统明明有大量待办，却找不到一件被允许去做的事。

**工厂能启动，不等于它能一直有序地运转**。耶格这场演讲讲的，就是启动之后的这些麻烦，以及他每天怎样处理它们。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f63dc3f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgJVeE2UticWiaKfwBiaZv89bAyKiaxqYUTriaF4icxuXL4YIOecSfnU90WlRMC5FQeuVDhwSVn2jKfb6aS8njibzpvkFU6KHJTsia3LOPE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

耶格回顾软件工厂的反复重建

下面根据演讲原文整理。

## **软件工厂不是多开几个Agent窗口**

耶格最初的想法很简单：让Claude去管理Claude。

但他前两次搭建编排系统的尝试都失败了。所谓编排，就是安排不同Agent接什么任务、怎样协作。他希望靠更复杂的系统补足模型能力，最后得到的却是难以处理的庞大系统。

> 耶格：我写了两个编排系统，想让大模型变得更聪明，去做代码审查之类的工程工作。结果完全失败了，我只是造出了巨大的单体系统。

后来，他决定不再只做“制造工厂的工具”，而是为一个实际产品搭工厂。

这个产品叫Wyvern，是他长期维护的一款角色扮演游戏，有玩家从2001年一直玩到现在。他为游戏搭建了Wheelhouse，让Agent参与持续开发，也进入玩家和管理员之间的日常沟通。

> 耶格：玩家会和我的工厂交流，工厂会和管理员交流。他们提出新功能，我甚至不在这个过程里。它就像一座实现愿望的工厂，他们正在一起建设游戏。

这里的“他们”有边界：耶格说的是一批长期参与、得到他信任的老玩家，不是任何陌生人都能随意指挥系统。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=717200ef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgKkjXPjHYlJtwxoV5coQuuO75M29icDw39xfn40JJE0K09kGqtibwkJ8ibiactMxS6RGtxrxFwMek4iaPeo29wHxz1gRdS6AFvVSrQw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

耶格介绍玩家、管理员和工厂的协作

这也让工厂有了一个可以检验的目标：它做出的东西，玩家究竟想不想要。

## **一天几十个新功能，玩家却要求慢一点**

玩家没有照单全收。

他们先拒绝了AI生成的美术，耶格随后找了人类画师。对于新功能，玩家的态度复杂一些：喜欢，但跟不上。

> 耶格：他们说，新功能确实不错，但这个速度让我们有点害怕。能不能给一份路线图？你得慢一点，改动太多了。

耶格回头检查，发现工厂每天产出约50到100个功能。

玩家提出的问题倒很明确：他们根本没时间逐个了解这些改动，更不用说认真体验、反馈。

> 耶格：他们连一天100个功能的介绍都看不过来，更别说试玩。我的工厂已经让用户应接不暇了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bd234752&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgJg0e6j5tvlAia7lkSS4Bg8FtGfWOCO9m03FZXtnKlHUBtGh0nORC3km5mwUHeicgohGt0icnph7aSOvGsgRgbJKE1JlibRVarpvJ8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

耶格转述玩家对更新速度的反馈

工厂接到需求就能继续做，产品却不能只靠不断增加改动来运营。哪些先做、哪些稍后再上，用户需要多久适应，这些决定并没有随着编码自动化一起消失。

## **“垃圾山”里，堆的不只是代码**

更难处理的积累，发生在工厂内部。

耶格发现，Agent会把他的日常表态记录成决定，写进Wiki或其他长期记录里。一次提醒、一项限制，都可能被后续任务继续引用。

> 耶格：你说的每句话都会变成规则。无论用Wiki还是别的东西，它们都会把你的话当成一次裁决，记下来。

单看每条记录，都有留下的理由。可耶格会改主意，系统也在变化，过去的决定并不总适合现在。

难点就在这里：记录一直增加，清理却没有跟上。接手任务的Agent既能读到新要求，也能读到旧限制，还要从中判断到底听谁的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=10e46ff5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgLsAnwmqv6fzmhIAc7ajYd0a6VoRsGicYm70TrsKpVc8oDzJIDnDY1HicyDgMSXJaejyUB3VT76qt7yWwOrz4tqMcdfoSPem05Q8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

耶格解释指令与历史记录的堆积

他试过安排一个Agent，专门寻找被遗漏的问题，包括停滞的工作。但一个负责检查的Agent，追不上其他Agent不断增加记录的速度。

> 耶格：一个不够。当每个Agent都把你说过的话写下来时，它面对的是整个不断扩大的垃圾堆。

因此，他仍然得主动删改记录，有时还会换一个模型来清理此前留下的内容。

这和“上下文窗口还不够长”是两回事。窗口更长，可以容纳更多文字，却不能替人决定哪些要求已经过期。

## **禁令越加越多，最后什么都做不了**

这些记录还会影响Agent敢不敢继续行动。

耶格讲过一次异常：工厂一夜没干出什么，他问为什么，得到的答复是没有事情可做。

可系统里明明还有约2000项待办，也有Agent和可用资源。

> 耶格：我批评工厂太多次，它给自己加了越来越多的限制，最后把自己围进了死角，没有一件事情还被允许去做。
>
> 耶格：它们订下这些规则，是为了确保坏事不会发生。结果，什么事都没发生。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=16b40fc4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgJDuYLFQ4Dm4GO1h8Ff7z8ud5agETIGN4W0n4PNUBLPuaCGo5cicypmOe9pH1bg298Wddr7DlnEZSibrcv3Jxh2wQexXKCaNBicicg%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

耶格讲述“限制过多”的故障

能从中看清的实际问题是：纠错不断留下新的禁令，旧规则却没有被统一梳理，工作就越来越难推进。

耶格后来更重视向新会话交代清楚角色、前一轮做了什么、现在应该继续什么。他认为，这有助于减少反复确认和防御性的行为。

对开发团队来说，这段经历最值得检查的，是自己的要求是否互相打架：当前任务究竟允许Agent做什么，过去加上的限制是否还有效。遇到停滞，继续补一句“不要再犯错”，未必能解决问题。

## **派出Agent之后，他每天先看工作停在哪里**

即便规则没有冲突，任务也可能停在流程里。

耶格把工作比作流动的水：有的任务在等待依赖，有的堵在审核处。多开几个Agent，并不会自动把堵塞清掉。

> 耶格：每天早上，我都会检查工厂。这里好像停住了，四个Agent昨晚什么都没做；另一批又跑得太快，需要慢下来，等待人工检查。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=85af42da&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgKfeVzL6oc6qSpFnxARO92xIY5uAibB7R3ibXRY2eJcibP8e6ZBNfuNCOPkomTU540JrQza57NPTbniadl2ksFCnsPcy3NZ4sRnibeE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

耶格介绍每天检查工厂的工作

所以，他首先需要一种方式，把工作及其关系记录下来：什么任务正在进行，什么任务等着前一步完成，哪里需要人介入。

Beads在他的系统里承担了这类任务跟踪工作。这里的重点不是必须用哪款工具，而是人要能看见工作实际推进到了哪里。

> 耶格：你得对工作进行分层，也得安排它流向哪里。工作管理本身，成了你必须持续去做的一件事。

Agent在线，不等于任务在推进；代码已经生成，也不等于接下来的人已经准备好处理它。

## **运行成本高，不能总靠加Agent解决**

还有一个问题，他反复提到：燃料。

在耶格的说法里，Token就是燃料。多做推理、多启动Agent，都要消耗它。

> 耶格：想让Agent更聪明一点，在事情上多花些时间？要燃料。想再启动一些Agent来做额外工作？也要燃料。每个问题都涉及燃料。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fea0a6e6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgIicaWtG8cNUwiaUCJ4DiaowwDXb7xIjjeAdLFlIqf92AXmORJNMMAWcOaeLVbNot2w9gkylQk1k6STUuicgpBDhFmoj6fg6tsFY78%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

耶格谈软件工厂的运行成本

他自述，每月推理开支约5000美元，云计算还要另花约5000美元，而游戏当时的月收入不到1万美元。

这套实验大量使用订阅账户，不能把他的开支直接视为普通企业通过API运行同规模系统的价格。耶格自己也承认，按API费用计算，这种玩法对很多公司会过于昂贵。

当工厂继续索要更多资源时，他没有一直加账户，而是要求它开始关注运行效率。

这也解释了为什么他要同时检查任务流转：如果问题出在等待、重复工作或互相冲突的指令上，多加Agent只会让同一个问题花掉更多预算。

## **写在最后**

演讲接近结束，耶格把软件工厂分成两层。

下面一层是合并队列、持续集成与部署、代码审查和执行循环。这些是让改动进入软件的具体流程。

上面一层，则取决于使用它的人：角色怎样分工，任务怎样安排，规则怎样传达，以及这套工厂究竟要交付什么。

> 耶格：大家运行工厂的方式都不一样。有的人用它做研究，我有自己的用法，其他人也有各自的做法。

因此，他最后的建议没有停在“继续造更好的工厂”。

> 耶格：别只盯着SaaS和工具。去做游戏，做电影，做那些人们可以体验、觉得有意思的东西。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3638831d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgJ4AVEoibHJ1x0yuYOtUq55NTUqqiaRFSmTicPzuqC7WF4Ahv2nK9uK5Zy4lF9RtaicjbTUHK0jDaZUMeAFpQjA3YTzKEZjB9ccO6E%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

耶格以实际产品作为演讲落点

Wyvern的玩家需要一款好玩的游戏，不需要替他证明软件工厂先进。他们会拒绝不喜欢的美术，也会要求更新慢一点。

程序员决定要不要搭一座工厂时，也可以先问同样具体的问题：它在替谁做事，怎样知道做得对，出了问题由谁处理。

这些还没想清楚，多接几个Agent，往往只是多出几个需要照看的工作窗口。

参考链接：

https://www.youtube.com/watch?v=SRhXgeNluIk

`——好文链接——

程序员最该警惕的是“人人都能替代你”的错觉！Jira负责人：全员AI建设者是行不通的，会用工具，和懂这门专业是两回事

普通人开始拿AI抢程序员的饭碗了！Total TypeScript作者：代码谁都能生成，懂业务、会设计才能拉开差距，工程师仍有优势

程序员的AI工具正在给工作添乱！Instagram掌门人反对追逐Token用量：别把工具使用量，当成生产力

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e5d52b63&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZhxqo7xEfgJo8IcibL07wriaiaN0t4iaYt405QJQd52S3ibRhia2KIgKORYE0Fibf2smpbtn7vlCWnC9qiaXkOggBurrHtVqM78x2BBrQpCP5bO3UyQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a648489b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE08WAbJJdTMja6PvLXj2wheGNzev6OjG8Csq3SHErQQICIXKiatydK3xw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)`

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=c2a181b6&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODI5Njc2MA%3D%3D%26mid%3D2655943844%26idx%3D1%26sn%3D90bad1325c95a343639b7fa7db3486ec)
