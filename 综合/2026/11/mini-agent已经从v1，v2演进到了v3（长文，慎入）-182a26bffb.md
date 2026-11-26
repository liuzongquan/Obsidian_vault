---
title: "mini-agent已经从v1，v2演进到了v3（长文，慎入）"
source: "架构师之路"
category: "综合"
score: 66
published: "2026-11-26T11:32:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20"
tags: ["mini-agent", "Agent架构", "直播纪要"]
---

# mini-agent已经从v1，v2演进到了v3（长文，慎入）

作者分享mini-agent从v1到v3的架构演进要点与直播资料，并预告企业级AI编程直播。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)

## 内容

原创 58沈剑 2026-11-26 11:32 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=56e3b7fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FO1HUibMqqHXdZVicZlWSeYgKoy32BwPibtIzadeZ0vnHM6pEmy6a09h3KuU4jyWPc3oYSyL4ys4icIUcLoq86ex9DLUY4nmMgADMI2A17S2C3CM%2F0%3Fwx_fmt%3Djpeg)

长文，慎入。

**昨晚直播《Agent原理与实践（2）》，今天发个纪要，文末把资料分享给大家。**

**本周直播企业级AI编程，欢迎预约，一起来玩。**

**【模块一：前篇回顾】**

**mini-agent第一版核心要素：**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=069477e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfMjXKXBe7Ana3GuenpqGnlBsrSic8LJwk8yDjwBlsYFOA43DEia9QCW3uNRauLLr6EpnyRws8AD4XribCT6SxTh6BnkudECuS5co%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**mini-agent第二版核心要素：**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5e6619aa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfATxr4gIh5BMxzZKRCpbSmwarNSDfEWfToIndx1IAnUef6LpvibgUhmalMboNok7zKc8QeO4SSF4YHaTMm3nO5lkhqMM8CL1P8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**mini-agent第二版核心架构：**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69981fa1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfkHMcic8074fEMuhG5LoxiaJIyFNk2WsvWCW2Q1uj5e5w89CaibF7JSzlkH9umbP1UpJUic34iaD7bk5CRNAwJrOYk8L3KDdbkHkcs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**今天核心参考资料：**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a7089c2f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXd6ZuINSVJCRiahjmPRoAibwR3nvXISJbGTAUGBYIQP5ZOQ9qmj5MCowsSuRR6NTdoX0zpol8vJBicIbXMUFvTjjnCx1EPyyyWCvk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**【模块二：核心知识】****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0c8b70a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcOjIuiap8boHj54UoqhbB0zeSuJdDq3SCrGnT8T1R8c6OMkZNb5ibpVuBgQfMjQu0ChXBf2ibDFzqqfKLAyDEawPrdmfW2joicoCQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**咱们的 mini-agent 到 v2，已经有模有样了：双层循环能跑、全量记忆接上了、超阈值会压缩、还有阶段闸门知道自己在哪一步。但大伙发现没有——目前它还是只能聊天。**

**要真正执行任务，它还缺两样东西：**

**第一，具体执行的能力，一双"手"；**

**第二，"怎么做"的方法，也就是 know-how。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=899ad28b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXe8KR46hnKrJaQa36tJweiawfjjYJz8ZTNu75iaukjvzZLhMvLRAmnUFIPwxnUm6uy2v7WJZjFiaMLSnrq3qhQLHTosFN2vLgztVk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**Agent要完成任务，必须配备工具。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=028bd336&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXeRbHJVIO5xCw15PtGMM1hxYOF32P77Y9yko7SeweZW2XZ9tNfcdGmuvB7jQE6VHMaiahcMS4BkJUNQEArKfnEDO9l4G2AdzgvY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**那工具不是越多越好。PI agent，一个非常极简的通用 Agent，默认只有 4 个工具：read、write、edit、bash。另外内置了 grep、find、ls 三个工具。就这 7 个，它能读代码、改代码、跑命令，干翻一堆花里胡哨的框架。**

**工具的设计有三个要点。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69b3ed33&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcwaMnBhvicTKsDmJlxibtt60GduTN7ticxt6YV36mjQJLJc1J4ocoj0ib31mJVtxR4Veiatm2DU40Gnb97iadxMIkef6Hbic1vorRHmw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**要点一：工具不是API的包装。**

**Anthropic 讲了个特别形象的例子：**

**bad case：通讯录 Agent，你给它一个 list\_contacts，一次返回一千条，让它自己翻（包装已有API）；**

**godd case：换个做法，search\_contacts，按名字搜，只返回匹配的那几条。**

**记住：工具不是 API 的包装，是按 Agent 干活的方式重新设计的接口。Anthropic 还有句话我特别喜欢：工具是确定性系统和非确定性 Agent 之间的契约。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=26351c31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfOAMfgUibAvU7zIQ6thTkTsuydb3usicOG5pHqm2s91o7GDNWtZfnJgCYdib4CWdiak99e9VV3SWeA5H7ucVTQvve8AiaDU4BUib920%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**要点二：工具设计四条原则。**

**第一，按工作流合并，不按 API 拆分，一个 schedule\_event，找空闲、定时间、建日程一次完成；工具对应的是"人做这件事的自然步骤"，不是数据库的表结构。**

**第二，边界要清晰——log\_search 和 jira\_search，一眼分清；名字含糊，Agent 会一个个试，这比没有工具更糟。**

**第三，返回人话——给 name，别甩个 uuid；Anthropic 实测，仅仅把 uuid 换成有语义的标识符，幻觉就显著减少。**

**第四，报错要可操作——"Error 403"模型看不懂，改成"没有权限，请先找管理员开权限"，它就知道下一步怎么办了。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dfdcb826&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXe7RdEBaia82Fved27x8NWwACiaBhRX5LBsqVQxK97PnuGGvR2jpuVsQrMcL0Sbicn6Z0jyUSTXjvutA68GUdXExuC25JptUn1YJ4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**要点三：工具描述，是工具设计最重要的部分。**

**工具的 description，其实就是提示词。模型选不选你的工具，全看它。怎么写？想象给新同事写工作简报：这工具干什么用、什么时候用、什么时候别用、参数是什么、返回什么。**

**Anthropic 有个实测数据很吓人：他们的多 Agent 系统，别的都没动，只重写了一遍工具描述，任务耗时直接降了 40%。这句话划重点：description 是写给模型看的，不是写给人看的。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e4386fd0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXezOpRCnFIPhnuZ50Og1OGHwmfEvgt9icHZ90ZmrSOUlCvF96ibjSETCTlyIG0cgSdxcibuE9ElRel07sImlLlX2h7s6kf879q5m0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**落到咱们自己的 sdd-site-agent，设计了哪些工具？**

**SDD 场景的个性化 Agent，一共需要5个工具。**

**左边三个通用工具：read\_file 读文件，只读；write\_file 写文件；run\_command 跑命令，白名单枚举，不在名单里的直接拒绝。**

**右边两个是 skill 的配套：load\_skill，模型点名才读某个 skill 的正文；read\_skill\_resource，被正文引用了才读资源。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f780fdd5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXctf3X5pzKOebwmayB0lHTnCYNQ1OO00fKsq6uoFVHosPicibBNAcW0mXHRVgLGJwgeQoqm8sTDlXSgFGZG2pRasuUs8Iggibu0H8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**手有了，说第二样：方法。光有手不会干活，咱们的SDD需求文档按什么格式写？代码按什么规范出？方案评审看什么点？这些 know-how，经验诀窍，放哪？全塞系统提示词？上下文会爆掉。对 Agent 而言，know-how 的答案是——skill。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd10b34d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcTQlUrg45VZdulX53qOePsYLjJvz9SlEGwgibkyqic0iaEg7eicqntCQgHFHSfS64LYFPI8JiaDEdOq1q3ll6mW9aVxIc1Vic95PFwA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**那 skill 到底是什么？**

**很多人第一反应是"一条保存下来的复杂提示词"，启示不是。它的本质是：一个文件夹，文件夹本身就是上下文工程。**

**Claude Code 团队的原话是：你应该把整个文件系统，看作一种上下文工程和渐进式披露。**

**渐进式披露，三层加载：**

**第一层元数据，常驻系统提示词，就一百来个 token，一个名字加一句什么时候用——模型凭它判断"这 skill 和我当前任务有关吗"；**

**第二层正文，SKILL.md，命中触发了才载入，建议控制在五千 token 以内；**

**第三层资源层，模板、清单、脚本，被正文引用了才读，这层容量实际上无上限。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=54d69a99&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdydcgPbfNylbPzCua2GslpxkVpfFNRGF757RVpeR0HIvjMFzOoaia6JMicKK4UicoRfFnYYMxs2ibNpGG8bwvKBPUm8Cw7sVuxuy4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**skill三层渐进式披露，先写哪一层？**

**第一层，description：正文写得再精彩，description 写砸了，这个 skill 就永远没有触发的机会。Anthropic 的原话：description 不是摘要，它是"什么时候该触发这个 skill"的说明。**

**description 撰写有三个要点：**

**1. 具体能力清单，动词开头；**

**2. 触发场景，当什么发生时用；**

**3. 用户关键词，用户嘴里会说出的词——模型的匹配是语义层面的，关键词直接缩短语义距离。**

**注意，这条原则和工具那条一模一样：description 是写给模型看的，不是写给人看的。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a5b23f23&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXejoZ1QicHsXIVKCknLnkV7tTjF9YrWPDmdoGLeyQ7L2UqSZvIZbzicdibWUusXhGnb8tSeElkaWFJ4PtBL3YWBLxlzGH03VLu9rk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**第二层，正文。一句话本质：正文是路由器，不是知识仓库，它的职责是路由分发，告诉 Agent 分几步做、每步去哪找细节。**

**第三层，细节层。模板见 templates，缺陷清单见 references，Agent用到再读取。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1cc0bec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdqtZeu5eIiaJf2lIoXqq4KIcNGdD6XLUHQhwGDRxMABicgvsvMo6zRncwWzl38v17Z9JOPvwTVnxh2oZic4wt8iadIWJaaIfqjLDs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**对应到我们的 sdd-site-agent，三份规范可以映射成三个 skill：**

**1. requirement-spec——撰写或评审需求文档时触发，资源层放需求模板加常见缺陷清单；**

**2. prototype-spec——画原型、做设计时触发，资源放原型模板和组件库；**

**3. architecture-spec——出技术方案、做架构设计时触发，资源放架构模板和决策清单。**

**每个 skill 都是同一套结构：触发器式的 description、精简主干、模板与清单的指针。**

**工具那边，read\_file 管"能读到"；skill 这边，管"写了什么、怎么用"。手有了，方法也有了，到这儿，咱们的 mini-agent 才算真正能干活了。**

**【模块三：代码解析】**

**mini-agent第三版核心要素：****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ffa568b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXesKFhYYKiahF7MX9o7QO74aJfXtDic1JNfEJ4pL3xz8oQFD0MYpHrXSmbsrUwfehZVCib7rib0IKpjc9XXRpfrdrM9v4jyE0zGUek%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**除了工具和skill，我们还加上了长期记忆memory.md。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d3fd723&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXegvx2FNP6Dk5R2e3PpCTrichqWCIGGCqibZKhsBZLpJibN1kBp9iabOo9kpfOyz3NuicftQkrIL6IJUfUlJllpRLpQXAY1uTH7RE2g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**第三版的架构图如上：**

**1. 真正能够感知，规划，行动，观察的内层循环；**

**2. 内层循环过程中可以使用工具，可以使用skill；**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=eaf30515&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXekDMBPVQfLW9R58kOlicRB4T8McV6uJRLJOnvRpRBibelq6t8wFSVJ7aRaprcR0I1jWFkX48GusTibtmon0gTa0YUw0rJ0cfVicIU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**工具，以及工具的调用轨迹，实现在tools.py中。**

**v3补齐了感知、规划、行动、观察，完整循环。而且每次工具调用都把轨迹打印出来——第几轮、调了什么、参数是什么。看轨迹找翻车，评估从轨迹开始。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd1cc839&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdaB08qkvpiazszHRJxJpwArNicNrKIfMZOIBqQtwMHXwauTSmoN7HUSJz4PHkticLha7OOEnaxVoVQdLU1XicZ1QBJQtQ3N7EJG80%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**skill，实现在skills\_loader.py中。**

**三层加载，渐进式披露全在这里：**

**（1）启动时扫一遍 skills 目录，只把每个 skill 的 frontmatter——名字加 description——拼进系统提示词，常驻但只占一百来个 token；**

**（2）模型点名要哪个，才去读那个 SKILL.md 正文；**

**（3）正文里引用的资源文件，再用 read\_skill\_resource 读。**

**skills 目录下三个规范：需求、原型、架构，每个一个文件夹，SKILL.md 主干加 resources 里的模板清单。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5f2bccd5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcxcHBrREIPA7qtiaibNshDDgGQM3EndKUkJYzOpRQ4NID5EDR33O2Vme2iaCd9602CWPic1Hic29cF9qD76TKc9hxtOicrI86FSOiaXw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**最后一块，v3还加入了外部记忆。**

**左边，v3 启动时检查 workspace 里的 memory.md，存在就读出来，拼进系统提示词的尾部。还会打印一行"读到了 memory.md，上次的记忆已载入"。这就是"外部记忆"的代码落地：长期信息放文件里，上下文按需取回。**

**右边，模型自维护：system.md 里写了 memory.md 的维护指令——重要事实要主动记进去；模型用 write\_file 自己写回，不用人管。下次启动，自动载入，它还记得。**

**【模块四：作业+资料分享】**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fc06012c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfJz88d4XyOiaEU7ibdoUznveFsjALuWfSfeiaEzTIib7V2rIicSwtfTiaevRzsUcSFe9qjia6hU9y4pR27L3bG8nmtlXxeCpUy9gIMwc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**全量文章：**

**1. “架构师之路”公众号，不含测试题。**

**2.****<https://shenjian.site/>****，含测试题。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=32c0ad27&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdql4yicPjsCCc5F8d0lhXyicyPRjkunViaKicO9gM4OP6lK33iaYFxEzic9jL4o5EVkNMW4GOrfU4tTDzHymaTAkxbnB5YGJQdYFCNM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**测试题示例：**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=15e3925d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdUl2hxViavMOSB0T182EujWG8CQc1gq0CdLUSHurxaf85HSvPIet38JUDRFEn3d6wh2VqaaQM0Rg1iarHSibdpovdvlMhvk7icLM4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=37f54453&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FO1HUibMqqHXf4JVUGQYucOt2pzo0qz1J1XICqVowR7rbufbgAMYLicKBibIYCbOaWeErXVfrCia0JzibJezQ76cMrwOMt57lJEhBvvd7jL0gKlyE%2F640%3Fwx_fmt%3Djpeg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982075&idx=1&sn=9764455d8ca358d288c0c34f5e880c20)**

**资料下载（发布在星球）**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8609e261&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXeZNNY3njicjzQiayKan116vSevQYnpcBTqSTLB7C0JZJjy6nKZZicmYROYedP8NUamNOnaO2ibz8toPJfnBr9fhHICOqCc6vfsR0E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**阅读原文获取。**

**===全文完===**

做了一个新项目，2个月（12.1-1.31），实操企业级AI编程，欢迎来玩。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=8cadae82&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXeuuhr3mdHxu1WickwYVtBZculic2Ku3OuYmicSVHVnJe1riaOIg7zWLlwTtL19sjaXp87QicIDqBfXnk51LicbuIH7gRyosKwJyDIK8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D16)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=81443edf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdj5Qh2IZxyMBXlc0QJJM8Cs4Pds3fs7QCicT9dSGRtXOVT7RL9rGLETHz8h9Nxh9Nl5EjLG4V6AfSGHO1rtrPhsbribricxXaQ8w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D17)

详见：

[企业级AI编程（2个月集训）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981885&idx=1&sn=4521017d78661f3e9723924621cc67ec&scene=21#wechat_redirect)

**下次直播：企业级AI编程。**

欢迎预约，届时分享资料和PPT。

[阅读原文](https://t.zsxq.com/RRHZw)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7820552c&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODYxMDA5OQ%3D%3D%26mid%3D2651982075%26idx%3D1%26sn%3D9764455d8ca358d288c0c34f5e880c20)
