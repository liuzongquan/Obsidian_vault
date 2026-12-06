---
title: "DSH必装的10个插件，你不会还在用通用Agent开发代码吧？（第一讲，长文，收藏）"
source: "架构师之路"
category: "技术工程"
score: 70
published: "2026-12-06T12:22:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982236&idx=1&sn=711f552ba87333647cf1f8e1b327cbf5"
tags: ["DeepSeek Harness", "插件", "研发工作台"]
---

# DSH必装的10个插件，你不会还在用通用Agent开发代码吧？（第一讲，长文，收藏）

架构师之路分享基于DeepSeek Harness搭建企业研发工作台的插件体系与选型建议。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982236&idx=1&sn=711f552ba87333647cf1f8e1b327cbf5)

## 内容

原创 58沈剑 2026-12-06 12:22 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fcaa1d1e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FO1HUibMqqHXdxKHUv8iaNp5wSrWM1kkAD6LzKzMyBHG8BRp3r3ywNia8de4kCoPj5MwBJDXuU0miaNkUBNYIQZp0ibzthu207uf4gNPSvypOgn70%2F0%3Fwx_fmt%3Djpeg)

长文，收藏。

60天企业级AI编程，第一讲《用DeepSeek Harness 搭建研发工作台》，纪要请查收。

【0】

企业级AI编程，研发工作台包含哪些内容？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9b2f2773&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcBS2aaD0mD6z4PwvTbyBPMVKoZ8Qw9ibhAWAic5Sk8uBk85S4Ak0lle0JCnF8CCK7yYcgibwhrg2Tu4LiaRrqOibicxmBCTgibbEhgFU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

1. 研发工作台，底座；

2. 研发工作台，插件体系；

3. 个人与团队网关；

4. 研发工作台，SuperAgent；

【1】

研发工作台底座，需要具备哪些能力？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c6e448d4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXftmwdX1Ya498eOAspibqsg8ibZ4tKaMtb9zx1Ujw9whZhNnRZpqgTOEqOgrtwHl5LDnnu28mOIg3vdo5iaVmDgpVD32ovZnATicKk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

1. 服务能力；

2. 工具能力；

3. UI能力；

4. 配置能力；

5. Loop能力；

Agent工具选型，有什么系统性建议？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=47101547&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdoAmLiby5IT0j5PAtJyX1ESSv4J7AXsH9ibl9DB3yHurjWYXzIwlBLBQwbMNdU1iazy3Mx2SIiatibgibg6a1CQw5WZyu1PlugCWuWg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

不是一定要用DSH，不同的处境，选型不一样。

底座，为什么选DeepSeek Harness？

手把手带你认识DSH。

画外音：训练营有新人，因此课程介绍得比较详细。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2864f03&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcctUt8XD8rUtNNICWbhsEChPH7E0MrZMzoIZ2rMdFz5rveRzVuvhoIUhuHx9lMMSSmH4vzj01EYUjG3huJbQmwDWsk4yj0qN4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

花两分钟认识下主界面。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c1859ae3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfthYyqWg3qebruLJyGA0G3pg3wPoodyOG4XF7wgBzFH2lZmBxLhj7rPBhmkBKh1QkJLMXhwT419LDRW8UBC5y9s71oia1ytNwA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

比较重要的一个配置，是Agent预设：

1. 普通打工人，标准模式；

2. 程序员批量处理，PTC模式；

3. 模型测试，极简模式；

4. 程序员自定义改造DSH，创造模式；

PTC模式为什么适合批量处理的程序员？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5f873dc0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXciaiaeZgaAaxp3JEISGXp7JDTqtfjkeQVjROX90uarGy1WJWLVLaVB5tKxeTZvvSQOnClibzlDp8fRtkoO6Uiah39kukqqO97oYiaU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3281fa6d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfkm1wcbp65ecab5WnQ9VNk77Wo4zNys6WsjDzaDMw5l6PUZhPmggYjVsTYNpRJFc71N5PfNIB3n2k8KzWyibcicobfibiaM58jNd0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

1. 中间是代码，而不是命令；

2. 特别节省token；

3. 左边是流水，右边是详情；

4. 一行，是一次run\_code；

5. 点开就能看代码和结果（顺着代码，就能知道Agent干了什么）；

【2】

研发工作台插件体系，为什么DSH再适合不过？

DSH的思路就是：一切皆插件，自定义非常高，非常适合程序员做研发工作台。

DSH第一个要安装的插件是什么？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0bd8d7a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfbiaeD28zdGkPtaHQoVy0YngePfGcTdnbfSmP8m3oxTAlMptfYlkSbCjA4wXa4CHROM0lAsGOc0abLLhucdnvlsibxVUmQjzB98%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

插件市场插件：dshmarket。

插件市场里这么多插件，怎么判断哪个插件靠谱？

那还用问？看下载量，标星数。

额，我还是新手，有什么插件建议？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a35dbdd4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXeuv2eeYia9OnB64dhhnjmMrwDDxjpmicv7y8GkKDdaw0ceRzIyXsqMVg6sm9fkkp1hZQPdyhsiawPva7nUGcACzWLcHic9wBiaEyQo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第零个插件，官方的全家桶dsh-web-all。

终端，浏览器，用量统计，会话归档，消息编排... 等程序员常用功能一次配齐。而且还能按需开启。

我是资深程序员，想定制企业级AI编程，研发工作台，有什么推荐的插件吗？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=783aca61&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfrufbicBk31VLd7kfcOria8ic2DahFCj9nOUPhrl5UX2EB0NxibukKwK5BymBTfuQUvUho2h8v6OooeFy2YRH2ysqXeWZlHggwN8w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第一个：DSH-better-sidebar。

侧栏UI，文件预览，终端，git... 还能注册自己的Tab。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ecf18093&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXe8Eu1d8icUT4IJrrlrpjsKjLXch31PlzEhHIjWMz7wolog5hIOyTCHUicTVXrVOCFaEROiaRtAWzx5lyoGjUXjxvjEM9aXwpOGlU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第二个：dsh-context。

上下文信息细分，上下文可视化：

1. 用了多少Token，预算还剩多少；

2. 什么时候用多了，哪里用多了；

3. 系统提示词，文件访问，工具调用... Token用在了哪里，指导我们优化；

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f9ea2049&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfMXIkZAFON6fKqqMQsFRicmFfQ4w6kvWN0mn1FXGcwYJIfsX8diauichibjlUNrYly8ibjQ5C89icOJCAIsXPldtlt5gOFbYq7kP35w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第三个，记忆插件：个人可以装dsh-memory-evolve，多个Agent共用记忆可以用mnemonic。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=21a5c2eb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXczDbyNlk4xUD8MYxOnUPibU35CUJujkmliaAYdFkPafuQaNRSicFOfkHLD082zd9rsesic02RreyzY91qUNQIZj8GZhDQ0BiaqicXibE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第四个，上下文压缩：billion-context。

传统上下文压缩存在的问题，压缩后，LLM侧缓存失效。长会话为什么耗费token，问题就在这里。

billion-context实施增量压缩：

1. 原有的摘要原样保留；

2. 只压缩新增历史，旧的内容依然能够命中缓存；

程序员做需求，写代码，基本跑的都是长任务，这个插件必装！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6e10117e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcE4VVgdLzk3vL7wvo87OwcHjnSZhm4fLWZib91yhgVpnFBh8oSibJ8tnPhaibHePcicPrI2dMfibibkBVBqoZlZqqicnOUXcLY0QDuYI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第五个，会话迁移：dsh-agent-session-import。

项目开发到一半，要休假，怎么办？把需求，编码，测试等上下文导出，交给其他同事。企业级AI编程，大团队复杂项目，必备。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=682f3ce5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfP8Nicv6Z2ELXHD4WsjgW7cxUOLFyDsMs0D9c53cS1KNJhaqo4ibbCJrFAic7ZiaKYp80tNIeHic1u08wgQ3srib5QDP0dLvky2Wmia8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第六个，office操作：dsh-univer-office。

1. 能够看到Agent对ppt，excel，word的实时改动；

2. 我们还能介入协助修改；

3. 输出直接可打开的文件；

整个office的操作全部白盒了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f7a4a038&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfV27f9iasyWvM7TKUqPPLYOarmmMgETDZdWeKtPiaE0MHCoX7nY3qweVibnfUUITcmXf1ibLEI8uSQ1Qs4JlugyZWycgfc7llUwpg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第七个，浏览器控制：browser-skill。

不在后台操作headless，在前台操作浏览器窗口，看得见整个执行过程，随时能介入，随时能接手，随时能叫停。

画外音：腾讯官方出品，我一直用，还给官方提过issue。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1f0d6b50&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdCE7JCIssfNok6kRwO75ugFciaPVEuElvGiccnfLKsnEC4pkypzykFy7Vicib6NxYibFKicFtibAnWICd5hB6HTMWN94SnVv9mib6EVFY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第八个，图片生成：dsh-image-gen。

不用切网站，不用另存为：

1. 提示词进，图片出，不用再复制链接，到处粘贴；

2. 图片直接生成在会话里；

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a1531f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcmythErZx3LzT8mDGGTwJiaGs6PH8YQF1oicR7dlOQicn4T4GthibicK1ZxBYY4L64wa8QzFWfO1TjSQZiaHQLQpXdZ0glAOCsKPMIk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第九个，dsh-im。

把DSH接入IM，主流渠道都支持，扫个码就通了，不占公网，不用自己搭机器人服务，不用复杂的后台配置。

【3】

研发工作台，个人与团队网关，怎么搭建？

首先，网关解决什么问题？

1. 多Agent，团队，共用API key和coding plan；

2. 多模型接入；

3. 快速的模型切换；

4. 10人团队，用5个coding plan；

5. 多人共用，谁用了多少，用在哪里，数据统计；

常见企业三大实践。

实践一，Magpie：所有套餐，一池通用；

实践二，CLIProxyAPI：把订阅变成API Key；

实践三，New\_API：团队记账；

画外音：这里截图太多，不一一赘述了，大家直接看老师的直播回放与PPT吧。

【4】

研发工作台，怎么让任务自动往前走？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8b40ecd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdhuiajPjicP4KTxqgJ1XIv9rqibia3zvxrNCjuhwsxdYRDgSs7fx9MD2HNvYJM5aiaTqZHzHMBichoNnBiczwwn5MmKNoSwDjjOicicdias%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

企业级AI编程的瓶颈，不是AI，是人：

1. 一个会话，只能干一件事；

2. 多个会话，会碰到三堵墙；

3. 效率上限，是我们的注意力；

如何来解决？

思路：SuperAgent。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=498067b1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXePpSzOH9zqJMPKUV9icQsjNzNd2d0HriaCUPgYnvvyiahMQs5X2Pefibt6kmQb4KiblsMBaGVEP4R0qB0XNtlU35QJJr38KM6kAjCo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

dsh-superagent-prototype，你值得拥有。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=61da2eae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdI3zklMEQgBHpvLWsnLFeTVCSX2OXFTo8SOfX7eCFvhyk0oZHuiaDo0ibDfxIRqia4bAyre2QLe9Dru95MJFtKJDbTEhzWH0ROz4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

superagent为什么这么帅气？

1. 双层架构：一层分派，一层执行，交互类长任务不会被堵住；

2. 事件驱动：事件来了就执行（例如：线上error日志修复），不需要人工介入；

3. 异步通信：IM，邮件，PR，CI都是入口，不占用工作线程；

4. 存储与计算分离：环境拆开，换机器任务照样接着跑；

5. 外部 watchdog：卡死或挂掉，重启就好；

有没有实际案例？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a5c70702&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfxFfCgpn8icnar3hiaC190ZsUVr42zWGxUKicr3mKA1ayiaIvtUkNkQsEfnxbt67L6GbCgGCjD1Cs3ASoqxYePQpBI3s3KJFw555A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

给SuperAgent一个账号，让他监听一个仓库，有人提issue，就自动修复。

【max】

企业级AI编程，研发工作台包含哪些内容？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9b2f2773&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcBS2aaD0mD6z4PwvTbyBPMVKoZ8Qw9ibhAWAic5Sk8uBk85S4Ak0lle0JCnF8CCK7yYcgibwhrg2Tu4LiaRrqOibicxmBCTgibbEhgFU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

1. 底座；

2. 插件体系；

3. 个人与团队网关；

4. SuperAgent；

【第一讲作业】

1. 用DSH搭建自己的研发工作台；

2. 找一个场景，尝试SuperAgent模式（选做）；

【直播回放+PPT】

见训练营群公告。

===全文完===

欢迎参与：《60天企业级AI编程训练营（二期）》。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=8cadae82&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXeuuhr3mdHxu1WickwYVtBZculic2Ku3OuYmicSVHVnJe1riaOIg7zWLlwTtL19sjaXp87QicIDqBfXnk51LicbuIH7gRyosKwJyDIK8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D16)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982236&idx=1&sn=711f552ba87333647cf1f8e1b327cbf5)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=81443edf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdj5Qh2IZxyMBXlc0QJJM8Cs4Pds3fs7QCicT9dSGRtXOVT7RL9rGLETHz8h9Nxh9Nl5EjLG4V6AfSGHO1rtrPhsbribricxXaQ8w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D17)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dec99622&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXe8ic1dqmnxPcKzlRsWGANribzO1cPVCdTckxFH1Nne4bicR2lbESlHoxPh9IYDznHqpeJO0lPe6leiaCJK2icmw8lAtkt5vXBxbglo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

详见：《[60天，冲刺一下企业级AI编程！](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982173&idx=1&sn=436df322579c5052aa17e82ffd62b23d&scene=21#wechat_redirect)》

画外音：还有少量名额，小助理24小时内对接。

下周预告

第二讲：《企业级SDD研发全流程+Loop工程》

第三讲：《从0到1全链路交付+屎山代码如何用AI接手》

[阅读原文](https://mp.weixin.qq.com/s/9U0k6Xv3t_szx08g9TNiag#rd)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=a26c6079&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODYxMDA5OQ%3D%3D%26mid%3D2651982236%26idx%3D1%26sn%3D711f552ba87333647cf1f8e1b327cbf5)
