---
title: "用AI接手老项目，就用这4大步骤，6大工具！（长文，收藏）"
source: "架构师之路"
category: "人工智能"
score: 72
published: "2026-11-28T11:46:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982111&idx=1&sn=90ffe8244c52c4d6f8f20ce05480af61"
tags: ["AI编程", "接手老项目", "代码Review"]
---

# 用AI接手老项目，就用这4大步骤，6大工具！（长文，收藏）

分享用AI接手无文档老项目的四步流程：建Wiki与代码地图、澄清需求、AI写换个AI查、测试验收。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651982111&idx=1&sn=90ffe8244c52c4d6f8f20ce05480af61)

## 内容

原创 58沈剑 2026-11-28 11:46 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6951088a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FO1HUibMqqHXecRticGDZeChHyXRtKtFWFGTZDabAtNeib61OicbfH6Aib6ICjh46KUJ40KjG3NqoZddRZJd8icicxjq955uIBPef23dl45bibmonxew%2F0%3Fwx_fmt%3Djpeg)

长文，慎入。

**昨晚直播《企业级AI编程，老项目接手全流程》，今天把纪要+PPT分享给大家。**

**继续直播AI相关的话题，欢迎预约。**

**【背景】**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4fc1138c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FO1HUibMqqHXeS4PsxLiaoibYd0cMiaNUOy6s7CdVBoNb3xZ7KH3JLxfRyh0ibOB6bj9qK8WEsfCQq77umO36Mfx3bI686XO7YLM2oXhumBC4JrRw%2F640%3Fwx_fmt%3Djpeg)

**刚接手一个项目，老员工离职，没有文档，没有交接，新需求却已经来了，怎么办？**

背景：

1. 一个商城项目，几十个模块，文档残缺，代码从哪读起心里都没底；

2. 产品第二天就提了个新需求，还追问：什么时候能上线？

项目还没看懂，需求已经催着做了，这就是企业AI编程的现状。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=18323cb5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FO1HUibMqqHXd6kicxRjYJARlQpGQdAH8ZdXcwFbS8Ly1iaQvbnic2wmprkbvwiaDHj404GiaSQAuxEEApEibSkKfQuLwV88h0b7S4eEicET5DGRusv4%2F640%3Fwx_fmt%3Djpeg)

**新需求是什么？**

在历史订单里加一个"再次购买"的入口，点一下，这笔订单的商品全部进购物车，确认之后继续结算。目标是省掉重新找商品、选规格、逐个加购的操作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9d6f4607&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfdNYXiaEqtSdsppdBneXQ2lOY05RQIfH8wHhUq8Fh2DhIG7gmfN1utrg91GM6zD9ba5giclRXo32uaJbxVWrzqdBRePKwsIpCKs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**初步看了一眼，系统大概长什么样？**

是一个电商系统，架构很典型：一套 Spring Boot 后端，同时驱动三端——微信小程序、Vue 移动商城、Vue 管理后台，存储是 MySQL。四大子系统、九大模块。这种规模，就是咱们日常说的"祖传项目"的标准身材：不大不小，刚好够我们接手时发懵。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0d3e91c2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdFXVNhUEfLgzibD3HlbYicwOfz9FZr8XREicTU6pbhkJLPFljcFAyKYdMv7De8JlBa5Tvrib8kS69TgIlLHEL6E2vEickicqclqiaib4c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**企业级AI编程，如何借助AI快速接手老项目，开发新需求？**

今天的主线，四大步骤：

第一步，了解项目资料：把项目 Wiki 和代码地图建起来；

第二步，明确需求与方案：把模糊需求问到能执行，把方案定下来；

第三步，代码实现与 Review：AI 写、换个 AI 查；

第四步，测试与验收：用例跑起来，人工兜底。

前一步保存的材料，继续作为下一步的输入——Wiki 喂给需求讨论，需求细节稿喂给方案，方案喂给实现和 Review，全部喂给测试。每一步都不是从头开始，这就是工程闭环。

**【第一步，了解项目资料】**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ed68213&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcg6Eia33KMJPpoG3d0SZ40UNORYicka5NJXCf6qHOeC3nTwcUCZnTqepbrEMd1GDyFp7SOmY8P4HzXFkfuJf2ZuA7uuoplr0jGw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这一步要干两件事：

**1. 建立项目wiki；**

**2. 建立代码地图；**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f8e6fd3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfPEqoWwLmSCic7R6TDTB7y93ovsqXOqZnicX28PTGPxzPCCxMQd6OcllpWwtDJBa8WzzNUiccCFgOqvWIa4K9fyruibwd82Wm0Uko%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**如何快速建立项目wiki？**

工具：zread。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=375d2f39&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXeDk5gqbfS79Ohv00pYj2pWS0xD3eERqgPgggfib56KU9WheYKgapeaDs5r2ja7JOvkMbyTb5q3kP5tQeeAVSqpClsTFUiaZ1tno%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e720df9d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcEw06yVicecXicdVw9rox9YBSU5gbXgUSw17fOicqcU64pVmibl8fmG7nhplbSyeEDtia4qAPFGAyynPJ7qQ1tFRxW6PwdUiamoQVqU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

谁用谁知道。三条命令：

1. npm install -g zread\_cli 装上；

2. zread generate，它扫描整个项目生成 Wiki；

3. zread browse，浏览器里看。

litemall 这个项目生成了 29 个主题——项目用途、模块分工、主要流程、数据关系都有了。Qoder 内置的 Repo Wiki 可以作为备选。生成的资料保存在项目里，随项目更新。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a1049de&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdVy2atpvts67c1uLR2ORibHbiaXod1xJWicdAz0s6GDdgvyy2AiaibsOdyAsoicthZZfMFpwia4yy1x8qxXyUhfWtIpl3FAvOGKiawsNc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**如何快速生成代码地图？**

工具：codemap。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=364f4c48&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXeQFf1ichcdghHyibFFqRSxpvjQTiaJusiaMiceia3aJbuILtxYaiarUPReegoiahdYEbOchYvLe3ib30lqy4GptXW3fWoG4AB4JaaiaFLYk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

代码地图生成六步走：

1. 先确认输入——已有的 Wiki 加当前源码；

2. 读项目 Wiki；

3. 提出功能清单；

4. 逐项追踪每个功能的入口和调用路径；

5. 写根索引 CODEMAP.md；

6. 再写每项功能的详页。

产出长上面这样：一个 CODEMAP.md 功能总目录，加 docs/code-map/ 目录下每个功能一页——比如"购物车维护"这页，功能边界与入口、主要流程与数据、关联功能与阅读顺序、还有哪些要运行确认的事项。

**【第二步，明确需求与方案】**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=376fc633&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfCwZpd4bJhxnBFqXZKkgIibnWibficNQEY9WGIYvZS2vdGm3JMdJvibyQxkqFQsm1jrWttla66Saia8UN97oPslq1YriaUAcgwynM9k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第二步要干两件事：

**1. 明确需求细节；**

**2. 明确方案细节；**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4988bdd1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdVqukvmMicia3Seic3VPO3Bic0b5z8RUhxCiaHXfibS69DkHH3HwAqiaibOh5wQdvFESaDhMSyiaFFo3ZX7VibNLl7onp1MEuZ7I0gmXgHg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**如何明确需求细节？**

工具：grill-me，不断追问用户，直到达成共识，把决策树的每个分支都拆清楚。

喂给grill-me的资料：原始需求稿、项目 Wiki、代码地图——第一步建的资料这就用上了。

它的工作方式很关键：不是上来就问，而是先查资料和代码，把事实摸清——订单数据里存了 goods\_id、规格、数量、价格，够不够重建购物车？现有的加购接口能不能复用？入口在列表页还是详情页？事实摸完，才抛出真正需要人拍板的问题，而且每题都附推荐答案和推荐理由。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51591d86&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXc8m2ykBXrpUXFlUBxia04XkNz6yrQ1vlmqc0rNSayAjUWg2tznvXRhHBZIMiaWTbsaoAdg3OT42RE3zJnuYAPLk1xhWicupq8Vd0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

grill-me反问了七个问题，最终生成了需求细节.md。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=22c5afae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdo4aT6G06mOSII1ztt95BQjlXYpM312iaHSmiaORuDRv3oUNuXucVE0YJEX1K93eiavIdNjcbibe82eziayicVUcUzlriarstgA9GYLA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**如何明确方案细节？**

工具：to-spec。

输入四样：需求细节稿、Wiki、代码地图、当前源码。

产出技术方案：

1. 主要改动清单；

2. 现有能力复用说明；

3. 关键数据与状态处理；

4. 验证安排。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ce04beb2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdMgYAnM8Id6PjhdtGbib6VgGJYU049XQnianQpFaX4YlhVgetnnh9zGOvxhxK9kqgVibJI08zMUKZ21riah8ywoPXXZJc0P79TTicI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

to-spec过程中，也会进行方案讨论，最终生成了技术方案.md。

**【第三步，代码实现与review】**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=888bedca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FO1HUibMqqHXcBef0bI2xDicibHjWVU86LNAYqzovjAYZeE19wvuKJynofuT6icLJaojXomygVCIhGJiaDvsRlny2OC2dZicSIzk9MNzCkuk0pKupI%2F640%3Fwx_fmt%3Djpeg)

第三步要干两件事：

**1. 编码实现；**

**2. 代码review；**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8c05b021&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfaYgP4yia7SczYCkA5PpOVSxwEfEohbckAX0VlmcZrhTTdQoZsa9MWZcHyv2UiavV9pJVVnHiaCs5xMp4PUwym9l1FwJKQFKdJDw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**编码实现用什么工具？**

工具：ponytail，implement。

左边 ponytail，控制不必要的改动。它的思路是：先读需求和相关代码，弄清这次真正要完成什么；优先用现成能力；再补必须自己写的；但必要的业务校验、权限安全、防数据丢失的处理必须保留。

右边 implement，按需求和方案推进实现：后端 rebuy 接口三层，前端 H5 加小程序共四处"再次购买"入口，完成摘要写清改了什么——从摘要就能定位改动。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=31e5634d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcIm9hqcp8MKcQtBYanicyTIKqw8Aj2ibZ3iaMzjzVnbcBUPrzpleSKNe1zse3J4AVhQlM5UFbqc9xTNznFK7e3jAhf29VchJn3fk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**代码review用什么工具？**

工具：code-review。

开新Agent，开新模型，开新会话——从需求、方案和实际代码重新开始，多一个检查视角。Anthropic 官方也建议：一个会话实现，另一个会话审查。

逐项核实之后，回原实现会话修复问题。看见没，AI 写代码，也需要"别人家的孩子"来检查。

**【第四步，测试与验收】**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9fbd728f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcKribnTLiaWjYYsfvXO4HcIPAsdAYdsu7YRAIqoLbkvbKbiaDSAOkga0ia7lL3JsHKPicpuAtpTx71CUM8IDial9bEsr8viaBfjx0aLM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

测试用例怎么整理？双向核对四个步骤。

第一，让 AI 读原测试用例，先摸清已有的测试覆盖了什么；

第二，回归原有用例，确认这次改动没破坏原有行为；

第三，按需求生成新用例——注意预期必须来自已确认的需求，不能拿"实现现在返回什么"当预期，那叫拿答案出考题；

第四，让 AI 对照已有测试找覆盖缺项，不够的继续补。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f8c9346&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FO1HUibMqqHXf74QZouf89zStWMWt0KtwjqJxU8Adh5dPtxibCAdic8MibVHjNdibyVRs9QictAPg6msSGWtlLTBRDiaaqyusiaGAWeNSTxIGkRLqXWs%2F640%3Fwx_fmt%3Djpeg)

最后一步，人工回归兜底。分工明确：自动化测服务层，业务逻辑、数据规则交给测试代码；但真实登录、页面提示、入口跳转、结算结果，必须人工在商城里实际操作核对。

毕竟，AI不为结果负责，人为结果负责，最终由人签字上线。

**【总结】**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc59d56f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FO1HUibMqqHXepYNgZ9EaEicpJvFacOS8TfMaibj0picz8ia0QdrhJLHQue3j0db5y0J86rm1FsP05PzUibPE4yADonn15v9ZpQ9Dw7EOLpicnp1aG4%2F640%3Fwx_fmt%3Djpeg)

祖传项目，借助AI接手，四大步骤：

**第一步，了解项目资料：把项目 Wiki 和代码地图建起来；**

**第二步，明确需求与方案：把模糊需求问到能执行，把方案定下来；**

**第三步，代码实现与 Review：AI 写、换个 AI 查；**

**第四步，测试与验收：用例跑起来，人工兜底。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=124be6f9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfWJSImAbRXsLR8VuRtsOFWcCwnR95lMpcyEsCT2WBywPwR1OqMlMib8wI0X5E9DdibhRtZtx78FbkicUN1C6QMrSiaFXqBURYl2kM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

工具链：

**1. 建认知用 Zread 和 codemap；**

**2. 需求与方案用 grill-me 和 to-spec；**

**3. 实现与审查用 ponytail、implement、code-review；**

**4. 测试直接复用TDD的能力；**

工具产物，必须全部沉淀在项目仓库里：**需求稿、细节稿、技术方案、Review 报告、测试用例、Wiki、代码地图。**

**课后作业（发布在星球）**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f25d97bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcDDanrY88okBQqZfKwSISETKeyXZzMxucibydM0RUtD4s7KqoN949icx3sFicPQ071RCgKf5RSHJPicKdUMSpGicwXDlBflaVAuNNI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**PPT资料（发布在星球）**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=abae8f58&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXet5qwfH8XIJSVgdqFJTJXZANMaibNQ4lmybsMiazmZtwg3NQTvRH2GGfLMD1U7cX81EWxFgdSoWnnjzicfCKUYQPBQduwl5yvUsI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**阅读原文获取。**

**===全文完===**

做了一个新项目，2个月（12.1-1.31），实操企业级AI编程，欢迎来玩。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=57e615e3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXeuuhr3mdHxu1WickwYVtBZculic2Ku3OuYmicSVHVnJe1riaOIg7zWLlwTtL19sjaXp87QicIDqBfXnk51LicbuIH7gRyosKwJyDIK8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D16)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=967dce78&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdj5Qh2IZxyMBXlc0QJJM8Cs4Pds3fs7QCicT9dSGRtXOVT7RL9rGLETHz8h9Nxh9Nl5EjLG4V6AfSGHO1rtrPhsbribricxXaQ8w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D17)

详见：

[企业级AI编程（2个月集训）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981885&idx=1&sn=4521017d78661f3e9723924621cc67ec&scene=21#wechat_redirect)

**下次直播：继续聊AI，欢迎来玩。**

欢迎预约，届时分享代码和PPT。

[阅读原文](https://t.zsxq.com/ef2CA)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3da85684&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODYxMDA5OQ%3D%3D%26mid%3D2651982111%26idx%3D1%26sn%3D90ffe8244c52c4d6f8f20ce05480af61)
