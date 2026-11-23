---
title: "普通人开始拿AI抢程序员的饭碗了！Total TypeScript作者：代码谁都能生成，懂业务、会设计才能拉开差距，工程师仍有优势"
source: "51CTO技术栈"
category: "技术工程"
score: 73
published: "2026-11-23T18:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943818&idx=1&sn=eabd60e85592e2376d90473e72852038"
tags: ["Matt Pocock", "Total TypeScript", "AI编程"]
---

# 普通人开始拿AI抢程序员的饭碗了！Total TypeScript作者：代码谁都能生成，懂业务、会设计才能拉开差距，工程师仍有优势

Total TypeScript作者Matt Pocock在访谈中表示AI擅长完成眼前编码任务但不负责长期设计，工程师靠懂业务和设计仍具优势。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODI5Njc2MA==&mid=2655943818&idx=1&sn=eabd60e85592e2376d90473e72852038)

## 内容

原创 姜篇 2026-11-23 18:00 日本

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb896d2c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FZhxqo7xEfgLJae231jJDLAKXTaHQVEtrygk71DkbaonGZ6gl4adeVIY9P4qM24XtSicLslVibq1Cx6GGYjJjtoYBJHI5azRAnTQ5NU98Dd0MA%2F0%3Fwx_fmt%3Djpeg)

马特·波考克：AI很擅长解决眼前的编程问题，但它通常不会替你考虑，这次修改会给项目的以后带来什么

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6a4647d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE0kIP9qbF1iaY7EoZpaic6IojvbXibd5ZGiatxmjtibQRcVbGAPM9Ijvp66yQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4cc9c72d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FZhxqo7xEfgJpVT4giacgibbKrYXUMBMpKgjoFWNJMGibgIic8Bpd2WzUcYus5zx1CEWZAyZjtx89JBvFmOWTCkVZmGX9dEeVu8MqeaiaKtLvpGrs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

编辑 | 姜篇

> 马特·波考克：编程和软件工程没有人们想象的那么神秘。你可以学习、犯错，再逐渐熟练，现在还有Agent帮你。

> 马特·波考克：AI很擅长解决眼前的编程任务，但不会自动替你照顾项目的长期发展。把实现交给它，人就更需要关心设计和代码库的状态。

> 马特·波考克：工程师现在往往仍能做出更好的产品，因为他们懂相关领域，知道该提出什么要求，也知道怎样把要求说清楚。

不会写代码的人，也开始用AI做软件了。程序员的优势，还剩多少？

主持人Chuck，就是这场变化中的一个具体例子。他并非软件工程师出身，却已经借助AI做出了应用。功能能不断加，代码也能不断生成，但他越来越清楚地感觉到：**自己能把东西做出来，却未必知道怎样把它做好。**

带着这些问题，他找到了马特·波考克。

备注：马特·波考克是Total TypeScript作者，也是一名开发者教育者。他创建了Grill Me、Wayfinder等AI编程Skills。

马特没有劝他先停下来，把所有编程知识补完。他甚至认为，编程本来就没有外界想象的那么神秘：可以学习，可以犯错，再逐渐熟练，现在还有Agent分担实现工作。

但他也划出了一条界线：**代码生成得快，不代表软件就设计得好。**

一个Agent可以认真完成今天的要求，却留下重复的逻辑、含糊的概念和越来越难修改的结构。

这些问题才令人头疼。程序员如果也只盯着“功能能不能跑”，那完全没有任何竞争力。

在这场两个多小时的访谈中，马特打开自己的项目，展示了他怎样处理这些问题：先让Agent读代码、追问需求，统一项目里各个概念的含义，记录重要的设计选择，再让类型检查和测试参与验收。

这给开发者提供了一个问题：**当实现可以交出去，你能不能判断该做什么、怎样组织，以及做完以后是否可靠？**

以下根据访谈翻译整理。

## **写出一个功能，已经没有过去那么难了**

主持人并非软件工程师出身，但现在也能借助AI做应用。他兴奋的同时还有些不安：工具能不断生成代码，自己却不知道项目做得好不好，甚至不清楚怎样把本机上的应用交给别人使用。

他问马特，这些内容是不是可以学会？马特的回答颇为轻松。

> 马特·波考克：过去亲戚听说我是程序员，常觉得我一定特别聪明，能弄懂那么多东西。但这些是可以学的。先开始，再逐渐熟练，过程中会犯错，也有工具帮你。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b0d7d53&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgKWscnmjsCtdrUjjHjeBy25p2XwiaJmHCJtN7fY6x5JhsmgYmMbZxRfB5jDmREvXF5xwkQeq4qPDSVWOvsnhC9icbLUE1YvYN5kE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*马特谈编程学习与工具降低门槛*

过去需要先学会一些语法、框架和操作，才能开始验证想法；现在，Agent可以分担其中的实现工作，让更多人先动手。

能做出初版内容，但是后续还有许多问题。该保留哪些功能、用什么方式组织项目、用户提出新要求后怎样调整，这些仍需要学习和判断。

主持人正是卡在这里：他已经拿到了做东西的工具，却还缺一套把事情做好的方法。

## **AI能解决今天的问题，却未必照顾下一次修改**

马特把开发工作分成两层。

“战术性编程”处理眼前任务：把功能实现出来，解决当前错误。“战略性编程”还要注重长期：代码应该怎样组织，这次修改会不会让后面的开发更麻烦。

> 马特·波考克：过去我们通常同时考虑这两层。现在AI很擅长处理短期实现，但对长期设计做得不好。它接受一个任务，往往就围绕怎样完成这个任务来工作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f655221&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgIVKg2f10tcVFuj9GGKP045ktvygkkjS1BWBZsgicB6uLr22M3Hic6dW3u626j88OickVIvLIyXTvShRuw7JdZqx5RG0UvL8WhpuQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*马特解释当前Agent擅长的工作与需要人关注的部分*

这里的“长期”不一定是规划几年后的大架构。

一个功能应该放进已有模块，还是另写一套？同一条规则能否共用？今天图省事绕开的接口，会不会让下一次修改同时牵动好几个地方？这些都是日常开发中的设计决定。

马特认为，完成一道任务比较容易检查，设计的代价却可能几个月后才出现。模型这次交了作业，不代表它已经替团队处理了未来的维护成本。

这是他对当前Agent的判断，事实上，他后面展示的做法，就是让工具参与这些讨论，同时由人明确目标和约束。

## **只管继续加功能，Agent的工作环境也会变差**

马特批评的Vibe Coding有明确含义：不看代码、不思考代码，只管让AI继续做。它不等于所有AI辅助开发。

> 马特·波考克：如果你只用这种方式，代码会逐渐变差。Agent只想着解决现在的问题，而代码库又是它工作的环境。环境越来越乱，后面的任务也会在这样的环境里继续做。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=81811e42&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgJ6lRn46qtJHPaRibUne5sznAyJIT0cu2K1jHX0wRJD5Ind4URib70DDfeTODRWb9vwAThHiaP6LBrH6V0c8q94IwOjYIfu8sD6VA%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*马特谈代码库质量怎样影响后续Agent工作*

这并不意味着AI每次生成的代码都有问题。问题在于，一项项修改看起来都能完成要求，累积起来却未必形成清楚的结构。重复的逻辑、含糊的概念、互相牵连的模块，会让后来的人和Agent都更难判断从哪里下手。

马特希望有人持续整理项目。不能因为今天加功能更快，就默认软件以后也会一直好修改。

他并不要求开发者盯住每一次文件操作。但哪些部分怎样联系、重要规则放在哪里，不能一直无人过问。

## **程序员该交出去的是琐碎实现，不是对项目的理解**

听到这些批评，主持人追问：开发者究竟应不应该积极使用AI？马特的态度很明确，他支持使用。

> 马特·波考克：过去大量时间花在眼前的实现上。现在Agent可以分担这些工作，我更愿意把精力用在怎样让团队开发得更好、怎样改善项目上。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e60ff9b8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgKNqwIOxHhtI1yjEHtaKCD2UZmKO3T8TQqAwibdiboDfzz8fniazeU0ZcOW9NIBvB2lrFXQJYibjJiagvpVbj4rXdoyw1vlBwLSghib0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*马特解释自己为什么支持把短期实现交给AI*

所以，他的建议不是“为了保持基本功，每一行还得自己写”，也不是“以后只要当监工”。开发者仍要参与需求和设计，只是不必亲手完成所有实现。

他对好代码库的判断很直接：容易继续修改，而且改一处，不容易意外破坏别处。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=40a133f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgJt4sAvSYo30SydYWZ002Rpt9ncQHka5EGueSZkWYH3XzjTFegyia8L559niccyE58LfeicXYKgCFqa5jI3obPePicdRYHBalc0O20%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*马特谈代码库质量的判断标准*

这也不要求每个人突然成为架构师。判断自己的改动会影响谁，发现两段代码其实在表达同一个规则，或者指出一套接口越来越难用，都是普通开发者可以承担的工作。

把实现交出去后，这些判断更需要被明确做出来，而不是指望Agent顺便全部照顾到。

## **懂业务的人，才知道该让AI做什么**

访谈中，马特打开自己用于制作课程和视频的软件，准备整理提词器。Agent首先要理解项目里的概念。

他展示了一份术语表：课程里有章节，章节里有课时，课程还有不同版本。这些词有约定的含义，不能随手互换。

> 马特·波考克：和Agent合作，使用什么语言很重要。我把应用里的概念逐渐定义下来，它就能使用我们已经约定好的词，而不是每次重新猜。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ebb9068e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgIthxOAYiajO80sSFbiazicrtbrLASoyibyMwvH75Tyo33fg5ngic9KyAgpyNNPJfiaAXqECt6IP9kAavmVBXia2RiceF4CteCDjeCTHD8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*马特展示课程、章节和版本等概念的定义*

他把这个做法联系到领域驱动设计。先不用被名字绊住：在这里，重点是弄清业务里有哪些东西、彼此有什么关系，再让代码表达这些约定。

如果开发者说的“版本”和Agent理解的不是同一件事，后面实现得再快，也可能改错范围。懂相关领域的工程师，能更早发现这种偏差，知道哪些问题必须追问，哪些限制不能省略。

这也是马特认为工程师仍有优势的原因。知道语法是一种能力；知道用户到底在要求什么、这个要求与现有业务是否冲突，又是另一种能力。

## **别靠一条提示词管到底，给Agent一套工作流程**

马特展示的流程，不是写一篇足够长的提示词，然后等待成品。

他先让Agent读代码和文档，再向自己提问。这次的要求只是“提词器有点乱，有些东西不再使用”，Agent便开始确认：录制时屏幕上有什么，内容从哪里来，哪些地方真的需要整理。

> 马特·波考克：很多人低估了自己与Agent之间的沟通差距。你觉得要求已经很清楚，它却未必理解。让它提问，先对齐再开工，结果会更接近你真正想要的东西。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5f9ac268&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FZhxqo7xEfgJsBSSDicYKlaxZJjzsnUa24PDtlefMF5X71WpuInX5h9BjewCvXoic9UZe3rc0KFw6QtWAwsobJd6ZXonXtoqfc5ib5M1cYxbKrc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*Agent结合代码库向马特追问提词器的需求*

这个流程叫“grill with docs”。可以把它理解成带着项目资料连续追问。代码里能查明的情况，先查；需要使用者决定的事情，再问人。

讨论中的重要选择也要留下记录。马特用ADR，也就是架构决策记录，保存当前代码不容易表达的背景。

> 马特·波考克：代码告诉你现在采用了什么方案，却不一定告诉你过去为什么这样选。没有一点历史记录，Agent可能反复走回以前已经走错的路。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ab44d2f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgJ9OxZNgQezicFNibiaXp9MGiabGGXOsopMbKBJvhxWIdLxujrlrbmMSjq5gTlQmCvoVu8PsjqOwUEjCIfgMdhJjItUMO9ic0qAurbE%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*马特解释设计背景为何需要单独记录*

完成修改以后，还要让Agent接受检查。类型检查发现某些数据和接口使用不一致，测试运行代码、核对预期行为，Lint工具检查项目不允许的调用和写法。

> 马特·波考克：要让Agent获得足够的反馈，知道自己哪里做错了。好的工作环境里，这些检查应该帮助它验证自己的修改，而不是所有问题都等人来发现。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a37ffe17&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZhxqo7xEfgLEe4DUjOmMV3oWHVXa4IhlehXoCwTCUdnlib9klrOnq0I62LaEBPQXIcy2lhT4oYicFxUKu3icHTQ7VztztbFSJX5dyIqGZn1LnA%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

*马特谈类型检查等工具怎样提供及时反馈*

但检查也有质量之分。马特提醒，Agent容易快速写出测试，却不一定测中了重要行为。如果测试只是把实现重复一遍，代码稍微换个组织方式，测试也要全部重写，维护负担仍然很重。

他更希望模块对外有清楚的入口，测试核对这个入口承诺的行为，而不是绑死每一处内部实现。这样重构内部代码时，团队才有依据判断原有功能有没有被破坏。

谈到能否减少人工审查，他还补充了适用范围：自己目前在做个人软件，并非医疗或金融系统。高风险、难撤回的修改，仍要投入更严格的验证。

## **写在最后**

这场访谈并没有给出一条“从此不用懂代码”的捷径。马特支持使用AI，也反复强调开发者得关心项目，只是关心的事情不再全挤在逐行实现上。

从需求有没有说清，到业务概念是否一致，再到设计背景、模块边界和结果检查，这些工作一直存在。AI让一部分实现更容易交出去，也让这些原本容易被省略的工作变得显眼。

程序员可以少写一些代码。但自己正在做什么产品、为什么这样设计、出问题怎样发现，仍得有人说得清楚。

参考链接：

<https://www.youtube.com/watch?v=mU8WKII1gpk>

`——好文链接——

程序员的AI工具正在给工作添乱！Instagram掌门人反对追逐Token用量：别把工具使用量，当成生产力

开发者不应该只学AI！谷歌前高管：别只盯着Vibe Coding，机会藏在旧产品里

IDE还没到退场的时候！纳德拉谈AI冲击：模型能力一跃升，开发工具就得跟着变

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e5d52b63&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZhxqo7xEfgJo8IcibL07wriaiaN0t4iaYt405QJQd52S3ibRhia2KIgKORYE0Fibf2smpbtn7vlCWnC9qiaXkOggBurrHtVqM78x2BBrQpCP5bO3UyQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a648489b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FMOwlO0INfQoIDJ0nx1IhNibpIpYLrpUE08WAbJJdTMja6PvLXj2wheGNzev6OjG8Csq3SHErQQICIXKiatydK3xw%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)`

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=08f2d6e0&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODI5Njc2MA%3D%3D%26mid%3D2655943818%26idx%3D1%26sn%3Deabd60e85592e2376d90473e72852038)
