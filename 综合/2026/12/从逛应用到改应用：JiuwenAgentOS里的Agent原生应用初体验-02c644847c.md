---
title: "从逛应用到改应用：JiuwenAgentOS里的Agent原生应用初体验"
source: "CSDN"
category: "综合"
score: 76
published: "2026-12-04T18:42:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839538&idx=2&sn=04b33747fa8d9d6f9f3c2bed867fe5ba"
tags: ["JiuwenAgentOS", "Harnessless", "Agent应用"]
---

# 从逛应用到改应用：JiuwenAgentOS里的Agent原生应用初体验

openJiuwen发布JiuwenAgentOS的Harnessless开发范式，作者实测用Coding Agent约27分钟生成并上架一个AI应用。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMDY1NDgyOQ==&mid=2247839538&idx=2&sn=04b33747fa8d9d6f9f3c2bed867fe5ba)

## 内容

CSDN 2026-12-04 18:42 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8cfe1be&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FS1iaf4GgGjEztvxgKRqH1TRNQWPPAueoiboeTKmguYB1vNCMOHcgdaNFvI0XXnbiaT872YCVKNSiap7mX6aSBFLA0ibV3eJJQbxuGVxiaUSNJsheU%2F0%3Fwx_fmt%3Djpeg)

应用开发者可以不再自建Harness，只管业务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2c5b48b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QuwjkSP1G6wEJHaJCLTONqlcQexqRgJcIICxofIOJs6B6tWBfibb7now%2F640%3Fwx_fmt%3Dpng)

前言：一个老问题的新答案

现在越来越多软件里都装了AI，可多数时候它只负责出主意：你问一句，它答一段，真到要办的事，还得回到原来的界面上自己动手。机器省下的话，又变成人的步骤。openJiuwen在发布稿里给这种形态下了一个很准的说法：把聊天窗口缝在旧流程旁边。对话多了一步，原来的工作一步也没少。

openJiuwen正式发布了JiuwenAgentOS的「Harnessless」开发范式。官方这次拿出来的参照物不是某个聊天助手，而是一串应用：可以信步闲逛的3D西部小镇《黄沙镇往事》、边拆边问的空间站模型、真人和Agent同桌的狼人杀牌局。它们的共同点是，Agent不在旁边的对话框里，而在业务流程里面。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=707abd26&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjExvf3bzWLWNqB2h6OSwTjS4QnEQCica6vDt34LsqvwvuzZ4fKAUNx0MEgIjico0icIjG9kO9twS1BjlnzN0AyX7eRKnCRN6m92ibQ8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

演示看过之后，我们的问题很直接：一个普通开发者，想让自己的应用也长出这种Agent能力，到底要付多少代价？我们在自己的电脑上装好JiuwenAgentOS的桌面端WorkSwarm，从当用户到当开发者，完整走了一遍。

结论先说：「说一句需求，出一个带AI的应用」成立。批准计划之后，Coding Agent实际干了大约27分钟，一个能运行、能上架的应用就摆进了应用市场；之后从卡片启动、点开使用、改一版再上架，全程都在同一个界面里闭环。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0d6be04&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QDyP5HTUOXsPlJWd79yygiasaqXicpN7ibIfqiak5WFpaxE1mGxxpfmMjiaA%2F640%3Fwx_fmt%3Dpng)

快速看懂Harnessless

Harnessless是JiuwenAgentOS给应用开发者的开发范式。要理解Harnessless，得先说Harness。让模型开口不难，难的是让它在业务里站稳。上下文谁来管、工具权限怎么划、任务怎么跑起来、多个Agent怎么一起干，这一套零件缺一样，Agent就落不了地。这套零件统称为Harness；假如每个应用都自己从头拼一遍，写一个业务功能就等于先造一遍引擎。

它的答案是Harnessless：这些通用机制平台已经装好并内置，应用只管自己的业务规则、界面和结果处理。落到实际使用上，是三句话：

* 应用登记进应用市场后，由市场分配端口、注入Gateway访问地址并启动进程；应用按接入约定提供启停、上报运行状态能力。
* 应用要用AI，不直接写死模型、provider或API地址，而是走Gateway的会话接口。建会话、发消息、中断、删除，默认模型策略和历史由平台复用。至于最终由单个Agent执行，还是多个Agent以蜂群方式协作，由平台决定，应用无需关心：单Agent时，平台维护会话上下文、统一处理模型和工具调用；蜂群时，平台还负责任务分工、调度、消息协同和结果汇总。
* 单Agent还是蜂群，接入方式是同一套。官方的话说，科普讲解、角色互动和团队协作，复用的是同一个Harness。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=50967c88&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEx0sBFpnrkTNsPC5aEVcybvmHg5jQzuJE5orefl6MNibuh7CATmhAej5Iibiaermib6micblGV8BLns30VyTqn6c9BTbY68mKoT6hcU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Harnessless能做到「不用你写」，底子是插件化、可扩展的架构。在JiuwenAgentOS里，应用市场本身就是一个扩展，和连接器、技能、插件一样，是可安装、可卸载的模块，由平台统一加载，再经Gateway对外提供能力。这带来两个很实际的好处：加能力不动核心——装一个连接器，不需要重启，回到对话框就能用；应用、技能和扩展各自独立演进——更新技能不影响应用，改应用通常刷新页面或重启这个应用就行，平台本身不用动。官方的说法是，Agent通过扩展机制不断获得新能力，Harnessless是把这条思路延伸到了应用开发。

所以Harnessless并不是「没有Harness」，而是Harness不用你写。开发者面对的只剩三个问题：应用要解决什么、页面怎么交互、业务规则怎么定。

那实际用起来是什么体验？往下看。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c02173a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0QtgZAx8xsoTReptvArfwbn9MvHGVfV98Qkl5PMRS6MCt2ljwLJwoQ%2F640%3Fwx_fmt%3Dpng)

上手：把JiuwenAgentOS装进电脑

环境很简单：一台Windows电脑，i5-14600KF、32GB内存；模型接的是智谱GLM的glm-5.3-flash，走云端API，没有本地算力。

安装包在官网和AtomGit的Release页都能拿到；Release页公布了SHA256，我们顺手在PowerShell里校验了一遍，与页面一致。安装程序是常见的Setup Wizard，默认选项一路下一步。从下载完成到看见首屏，不到十分钟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3322bc3a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEzEy1ohO0Lric9OFLKgyGwQaTOPWOFepkibfKu8eZWThoTKRudVGynt8XlcA7hk55oHkU5eyWI2hyrS8Swp36qRWkCOzRqX0vH4A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

首屏比想象中安静，没有强制的引导页。最左侧一列导航从上到下是任务、专家、技能、扩展、应用、RSI、设置、更新；第二栏顶部是一个「工作」下拉，里面是三个工作空间：工作、Code、设计。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ccdddd4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEzekU2aUo8xeTPCZt3IhEd0oK6zUyrTyx2AOXC8ERdB9yHWHK9I1AsAECLicdz4jibPSTI7RAV2qsvDMj6e6zKRAIibaTSvsXLXVY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

输入框下方挂着模式选择器、权限选择器和模型选择器。模型没配的时候，选择器里显示的是占位符。配模型在「设置→模型」：页面上方是「免费模型」，登录华为账号后可用；下方「自定义模型」点「添加模型」，提供商是一份预设列表，智谱GLM、阿里云百炼、Kimi、MiniMax、百度智能云都在，填完API Key才能拉取模型列表。我们接的是智谱GLM的glm-5.3-flash，点测试，弹出「连接测试通过」。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8044ec38&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEz1bY0eSKr7iaL47z0AyAiaDaWn6CJUZ2JNW2lAHiaO28oeHoBhE0IWGicR7KcJKxZMUTP4wPNcgyyscgwtlgicyQ311kLKPqE2UQgA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

界面速览：

配好模型的头二十分钟，我们顺手在界面里逛了一圈。「专家管理」里是一格一格的预置专家；「扩展」页分插件广场、连接器广场和我的扩展，连接器从高德地图、百度网盘到GitHub、AtomGit都有。我们装了一个Firecrawl网页采集，回到对话框，一句「搜一下今年国内开源的向量数据库，给我前十条结果和摘要，先别抓全文」，Agent自己加载了firecrawl技能、找到firecrawl\_search工具，返回10条结果、消耗2 credits，全程没有抓全文。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=666d9b32&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjExALMYYCq1wCH4icicFPIibDy8w5Qejx687ISq6ebkplWanp4KHR9waUtCAEjvymQZjLRrVzFovEPeW8kgbOZDdpcxwJibDQPFZUeY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这一段就是前面说的「加能力不动核心」：从连接器广场安装，到在对话里直接用它搜索，中间没有重启。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=064d4bfc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q3SAo8dibFicWvibnB5u4gdHLgb2AbA6UJ8VImKnyW92hibqZefwpDbPYAQ%2F640%3Fwx_fmt%3Dpng)

初见应用市场：第一次点开「应用」

「应用」是左侧导航里的独立入口，和「扩展」并列。页面很克制：顶部两个页签「全部应用」「运行中」，右上角一行「本机CPU·内存」的实时读数，其余就是应用卡片的地盘。这时的卡片区还是空的——应用市场自己不带应用，里面的东西要由开发者带进来。

接下来，我们就当一回开发者。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1f2214d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q0jqAkXB2hEohZkOqYzXVsmJtnNRQncYh54ZQOpcC5ZGSicYFgtBZP4w%2F640%3Fwx_fmt%3Dpng)

当开发者：把第一个应用做出来、上架

应用开发能力是平台内置的。在「工作」下拉里切到Code空间、选中项目目录，把需求直接交给Coding Agent：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=56b01694&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEyefibhWMDgQehxZXhicOlBljhqkIqjwjolY12ZaiaWHiaSMiaDmpaNreNc00QLeaZsz3n6m8QA5X5K0NMGrIZdIFE07eonRYmD4A3s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

提示词

```
Bash  
先读取内置能力目录（workswarm-builtin），使用其中的「WorkSwarm应用开发」能力，帮我开发一个「AI工具技巧」应用，要求：  
1.首页列出12条条目，每条有标题和一句话摘要；  
2.点开任意一条，页面上的小助手基于该条目标题当场补全一段150字左右的内容，流式显示，结果留在界面里；  
3.AI部分走WorkSwarm的Gateway会话接口，不要写死模型、provider或API地址；  
4.应用自带本地服务端（scripts/app_server.py），提供启动命令和健康检查入口；  
5.做好图标、名称和简介，功能验证通过后上架到应用市场。
```

先出计划，再动手。需求发出后，Agent先去读内置的应用开发说明，把技能约束、运行环境、发布方式逐项确认，再交出一份完整的《「AI工具技巧」应用开发与上架计划》，从技术选型写到验收标准，请求批准。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=98d68e9c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEyzSlfQvEqiczYDISOYSic0M5b2oQlTqPDBlSic5uPkEZiaW7MHxD90yribONssgssic4nR1rhLiaWxuph5sIOaWsQM1Nc981xTe2McpY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

批准之后才是写代码。我们选「计划已批准，请按计划开始执行」，会话从计划态切到执行态，右侧的进度面板把工作拆成六步：搭建前端骨架、实现服务端、Gateway联调探针并固化流式帧解析、浏览器功能验证、生命周期与健壮性验证、上架发布。前端骨架28秒写完，再过一分钟，一个纯标准库的Python服务端也写好了。验收时它派了一个browser\_agent子代理，用真实浏览器逐项检查，随后执行发布脚本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69e5e92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEzia0gY5TcRPia5usxkMwrSs8dHMlPfLTVw162gjFK1Ty0KruPKrfamv00L2g8QIhmc9sCAnJlQBAzXBdN3FRdjhMzKOqAiabwYgo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

首版一共5个文件、1230行。代码我们后来翻过一遍：服务端965行，没有一处写死模型或端点，Gateway地址只从环境变量里读；小助手的每一次讲解，都是服务端向Gateway新建一个只带角色说明的会话、发一条流式消息。这正是Harnessless落到代码里的样子——开发者写的是12条技巧的内容、一张卡片长什么样、点开之后显示什么。

回到应用市场刷新，卡片出现了：一枚灯泡图标，名称「AI工具技巧·AI Tips」，状态「未启动」，下面挂着编辑、启动、删除三个按钮。名称、简介、图标都来自应用页面自己的元信息，我们没有填过任何一张登记表。

从贴需求、批准计划，到写代码、验收、上架的完整过程：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=44efccae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QGHX4EaTS3AknUHvnayNiaLnANlsxF3g1JR5q9HIdppdNd8c8uyuC05w%2F640%3Fwx_fmt%3Dpng)

当用户：从应用卡片启动自己的应用

开发者做的第一个用户就是自己。回到「应用」页，点下卡片上的启动，状态从「启动中」走到「运行中」。

应用默认嵌在桌面端右侧的面板里，左半边仍是「应用」页的卡片，按钮变成了「打开/恢复应用」和停止。面板标题栏右上角有一行单独的资源读数：「页面CPU·内存」，本机的CPU和内存占用则在同一页的右上角。页面上还有一条提示：关闭面板不会停止应用，结束运行点「停止应用」。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d5ffcf61&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FS1iaf4GgGjEyDcRkmicichYIoOCMU3q2JslPrFhDQg4CHCq8RB9U09QOZmAv2V3Rdc0QiaR1zNr3RGRrQFu5p0ib3C8nHetLHKQ5dKfA5DdiaAbCg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

12张卡片排开：结构化提示词、角色设定法、少样本示例……点开任意一张，小助手的讲解一段段流式长出来，我们点的两条都在6到8秒内出完整段。生成过的卡片会标上「已有讲解·点击查看」，刷新不丢——这是应用自己存在浏览器本地的，不是模型的记忆。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=080471a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEzXic8FbJia4BaXbcuySjQBUz6uOozHzMZ4QwxFdvgYUMibic0K7ejhiaicgCVlBNdzb5zry5rUnqCapDXjMibAmYEJHHxt9ALe3pOtxU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

点停止，卡片显示「退出中」，几秒后回到「未启动」。启动、使用、停止、再启动，整条链路都在「应用」页里闭环。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a3932b5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06Q3hdXZlicTdZH0gDHXnpe9sZjuIdKFqdo93tKQ8icc5U5JcMkFHiadezlA%2F640%3Fwx_fmt%3Dpng)

在对话里实测蜂群：Leader与多个专业Agent

应用之外，我们用同一个问题试了平台的蜂群协作。需求是一份调研：「调研杭州近三年独立咖啡馆的开店与关店趋势，整理成一份带时间线的简报。要求：覆盖2023年至今的关键变化，区分连锁与独立店，给出至少3个数据来源，最终输出一份Markdown简报，包含时间线表格、趋势小结，以及3条给打算开店的人的建议。」

模式选择器里就是两个选项：单Agent模式和集群模式。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=25b81321&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEwEMENz6OHBX6VtMt8XDkGg7l9rBEmk12P0SB1Y45NzTRO6v5naiaB5hibI9zo3WGmx7u6GaYDAjXicOypPoeHiaRXhMfcibhLictZOw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

单Agent模式下，它先并行搜索，再逐轮补抓原文，1分44秒后交付一份10KB的简报，全程14次搜索、5次抓取。

切到集群模式，同一句话发出去，第一句回复变成了「我来组建一个调研小分队」。Leader先建团队，拉了两名成员——市场调研员和简报撰写员；接着在看板上建了一条两阶段的任务链：调研员先收集数据，撰写员的成稿任务挂在前置调研之后，数据齐了自动开工。

分工是真的分工。调研员认领任务后连做了26次搜索、13次抓取，把30多条按年整理的事件和15条来源写进一份21KB的调研笔记，落盘后交接；Leader先审笔记的质量，再放行成稿任务。撰写员只把笔记当数据源，读到一处门店数前后对不上，没有含糊过去，抓原文核实之后才落笔。最终简报18.5KB：20行的时间线表格、5段趋势小结、3条开店建议、22条参考来源，推断性判断都单独标了「推断」。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=01dbd5c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEwaoR1iaYB5o47sIiaKWB3IPtSic4BKc5sYicAicibuRyrk6x8W65EKmF6edNicntKgyGf4G080ZhJZzNavFzSKGLpibjGPITCicB356xib0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

右侧的「团队」面板把这一切摊开给你看：两名成员、各自的实时调用流水、每人「执行的任务」。全程8分钟，没有回头问过我们一个问题。

单Agent和集群怎么选，这一局给了很直观的参照：前者1分44秒出一份够用的简报；后者多花几分钟，换来的是22条来源、一处数据矛盾的主动核对，以及分工和审核的过程留痕。人在这两局里，都只说了一句话。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=80bf1c2b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QexHRPPicicjC0LwjYUEgCnYTGCicw5yldLVIgtvLGpjpDquEEtlSWRPlw%2F640%3Fwx_fmt%3Dpng)

再迭代一版：改需求、验证、上架新版

回到「应用」页，点卡片上的「编辑」。它没有打开别的什么编辑器，而是在Code空间里开了一个与这个应用绑定的会话，右侧直接带上应用预览页签，顶部有「打开应用预览」按钮。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=09b1254f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEwX4QGb0AF1S7UP2tjE404ia17LwaicABTOBHvuV0Ap5nhbDicjVnbdydU61MlngU6NibVj9kibvn2137hketibtkgExSP6ic8o7k3S10%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

改动需求同样是一句话：列表改成卡片布局、主色换成深绿色，每条加一个「收藏」按钮、状态存在本地，改完验证通过后重新上架。Agent先看了项目结构，重新确认了一遍发布流程，然后两分钟内改完：CSS主色换成深绿，图标背景同步，卡片右上角多了一个收藏星标。它又在本地起了验证服务，派browser\_agent做真实浏览器验证，7项全部通过，随后重新发布。从提出到上架新版，11分钟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cfa30afc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QMvYZNNicKF5V1BgZ5LoTNRbiagojUQULXmGZiaicBlYtJuXFU3EVZmLQBA%2F640%3Fwx_fmt%3Dpng)

体验之外：它为什么能这样跑

把使用中的几个环节对应回架构，就清楚它为什么能这样跑。

openJiuwen AgentOS的应用架构分三层。最上面是Gateway，它是应用管理和Agent调用的统一入口，负责鉴权、路由与事件回传；中间是AppMarket，处理应用登记、实例启停和状态监控；底下是内置的Agent Harness，单Agent路径复用会话上下文、模型和工具调用能力，多Agent路径进一步提供任务分工、调度、消息协同和结果汇总。应用保留自己的界面、规则和业务状态，通过Gateway调用所需的执行能力。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=939f631f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEx7Dgq5kXldUialarhemIho0U8iblKdx5rp53LsufIm6ibqJzEnRibEeXibtdeCGDKrwQzribicNzbCeVERpFMLiaicoYoXOzvvt8GbmE7E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

按官方接口图的标注，实心圈是已实现、空心圈是规划中：应用管理接口、状态监控接口，以及应用接入规范（启动、停止、状态上报、健康检查）都已提供；算力亲和、轨迹归因等能力接口画在空心圈里，属于后续规划。前面走过的每一步都落在实心圈上：一次发布提交的只有应用入口和来源会话，名称、简介和图标从应用页面自己的元信息里读；运行时由市场分配端口、签发状态令牌，应用按约定上报状态。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b050269f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAujX5kS5KQ6BaBUsy1RqR06QbKreI12jxywE9Fcb4n9W2nv8icAPkJWng0Wj9dY25bTfJpDgRasNPTQ%2F640%3Fwx_fmt%3Dpng)

亮点与展望

基于这一晚的使用，有三个亮点是站得住的。

①插件化可扩展，开发者只管业务。应用市场、连接器、技能都是可插拔的扩展，加能力不动核心；而我们的代码里没有一行碰模型：没有provider、没有API地址、没有密钥，Gateway地址只从环境变量读。会话怎么建、流式怎么收、模型用哪个，都是平台的事。

②单Agent与多Agent走同一套接入方式。应用里的小助手，是一个只带角色说明的单角色会话；对话框里的调研，是单Agent；切到集群模式，同一个Gateway后面多了Leader和两名成员的任务链。三者的接入方式是同一套，换的只是角色拓扑。

③应用从「项目」变成可管理的软件资产。上架之后，它有了卡片、运行状态和单独的资源读数；「编辑」入口和它绑定，重新发布不会丢掉这层绑定；启动、停止、复访都在同一个页面里。对一个团队来说，这意味着应用可以被找到、被再次使用，而不是躺在某个人的工程目录里。

往前看，官方给的路线图也很清楚。REA面向的是「让已有的应用快速Agent原生化」；算力亲和按官方的说法，已支持按会话生命周期预取、卸载和释放KV Cache，后续会延伸到昇腾集群和远端分布式部署；侧边栏的「CoRSI」则已经是一个完整的页面，以AI研发下一代AI为目标的递归自我改进系统，为JiuwenAgentOS提供持续演进能力，以 Artifact、Harness 与Model的协同演进为核心，可独立、组合灵活部署，让企业AI系统运行更快、成本更低、任务更准、经验更足。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8e6d74d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjExcduyocHQAJqsFZLRSlqpQMhDGGVGMS2PLtQUUmakJSLiblZMBPH5kuUycrub8xsnsAuZyLYvT0HhWp5pZq3pAnjibuMnjxAYQU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8f829976&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FS1iaf4GgGjEypF37247DVDicZUCicOibE4JuZu5xIKUY6VCJ913lJk0Ls3SR6erxLtNsFyZEBZZIHcED9mSdrWVEgrKjMxSAG8oNQlcjhichJOhQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5759f310&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPn4Sm0RsAugM4wicBhkFufxHVmeewMkWNBHsNWt2jq46c20G2Qku8r25CqURN2yAKfDxTCTbdxcZFSaMDHma28A%2F640%3Fwx_fmt%3Dpng)

结语：谁适合现在就装

一句话定位：JiuwenAgentOS把Agent的会话、工具、蜂群协作做成了平台内置的能力，应用开发者不再自建Harness，只管业务。

想做Agent原生应用的开发者，可以把它当成目前最短的一条路：一段需求、一次计划批准，半小时后手里就有一个能跑、能上架的应用。希望把内部工具资产化的团队，可以关注它的应用市场：已有的应用托管进来、新应用登记进来，启停、状态、资源占用在同一个入口里。

安装入口

* 下载：<https://openjiuwen.com/workswarm>
* Agentic Hub：agentichub.openjiuwen.com（技能广场入口，专家、专家团、技能、插件、连接器五类资产的上传与下载）
* 开源仓库：GitHub（openJiuwen-ai/jiuwenswarm）、AtomGit（openJiuwen/jiuwenswarm）

从逛应用到改应用，这条路已经能走通。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=5eb52e34&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMDY1NDgyOQ%3D%3D%26mid%3D2247839538%26idx%3D2%26sn%3D04b33747fa8d9d6f9f3c2bed867fe5ba)
