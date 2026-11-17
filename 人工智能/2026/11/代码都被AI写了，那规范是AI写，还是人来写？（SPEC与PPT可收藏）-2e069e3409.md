---
title: "代码都被AI写了，那规范是AI写，还是人来写？（SPEC与PPT可收藏）"
source: "架构师之路"
category: "人工智能"
score: 72
published: "2026-11-17T08:16:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981945&idx=1&sn=51d24fba628274caf933a1e098ecd4dc"
tags: ["SDD", "AI编程", "规范驱动"]
---

# 代码都被AI写了，那规范是AI写，还是人来写？（SPEC与PPT可收藏）

架构师之路分享AI驱动SDD企业级开发流程，讨论规范由AI写还是人写并附SPEC与PPT。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981945&idx=1&sn=51d24fba628274caf933a1e098ecd4dc)

## 内容

原创 58沈剑 2026-11-17 08:16 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=727d2c11&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FO1HUibMqqHXcqYROMXgzHn9XMmS8zeIKNN1zibS2vfIPTacJ6up7wNIRoQa0C925hHvSNBoaLWxdRQJLtubAuPlsZdtIQoAqWbyGXnLgt3spk%2F0%3Fwx_fmt%3Djpeg)

长文，慎入。

**昨晚直播《AI驱动SDD企业级开发全流程》，今天发个纪要，文末把SPEC和PPT分享给大家。**

**本周直播AI编程个人10倍提效，欢迎预约。**

**《AI驱动SDD企业级开发全流程》纪要。**

【1】AI工具提效后，古法编程时代的软件研发流程，存在什么问题？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=39cf17bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FO1HUibMqqHXetiaicrqGtrmENQdd6sO9R6Pribw3CGkWAa1uS9vTycdNEIG8S6X3ibMn13J2Nk6XsgcBLmEvBHBlU4NkpPxvPR4kt1vS1RKyDRxI%2F640%3Fwx_fmt%3Djpeg)

1. AI编码效率极高；

2. AI容易在缺乏约束的情况下自由发挥；

3. 人与人之间的沟通，成为了项目的主要矛盾；

AI并不是能力不行，而是AI的知识太广，幻觉太多，如果不加以约束与规范，产出质量的“方差”将特别大。

**【2】以上问题，如何破解？**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=97f76daa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXeudhFVomrl76Qib9icFOvHiaoHdoLpt3UKm85WJSq9IqRDNUCmOYia1zAWsn3VVAsClAT2kiaPPMbndOGRFTRzsVZxoib8KrFo40eEM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

SDD，Specification-Driven Development，规范驱动开发：

1. 流程上：从“人工驱动”，转向“规范驱动”；

2. 执行上：从“人执行”，转向“人定规范，AI执行，人兜底”；

**【3】**SDD规范驱动开发，全流程大致分为几个阶段？****

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=42522b0a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FO1HUibMqqHXeJVAOicOwKAlYwW7CHfYVeCfMr06vXZ46sX4CLIHJWqkKBkfxSwGGHibyhpXCLjXv3J8MlNxmicXFoqPIgtws4BHKTp7S1mR8J6A%2F640%3Fwx_fmt%3Djpeg)**

全流程大致分为四个阶段：

1. 需求约束（需求结构化）；

2. 设计约束（原型相关）；

3. 架构约束（技术相关，包含测试）；

4. 计划与执行；

**【4】需要哪些基线规范？如何体现规范驱动呢？**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c259c60&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfwm7HBHUqNibvPNuplfE7vbc9C9HmvsNk4Tdkwcib87yxkqX2gKQB97tqqA6icTtnOnctKNRhyn2ksjJuicxw8ogaof6XKGcff124%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第一个基线，prd.md，PRD模板母版。

传统PRD不适合，那是给人评审用的，充满自然语言歧义。需求基线prd.md，是给AI看的，它是规定"公司内所有PRD应该怎么写"的模板。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e0ee471a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfkzPibMJlJmF35bUZ3e8Cg64DXOsiaFOUc0iaE2It9RGVaIzgouXpCPFDf9JY0adzOX8MZmwqSxLLKfUHTtdGNuTbIBj66zz3CWk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第二个基线，design.md，设计约束规范。

因为AI没有设计直觉，它会过度设计，也会设计不足。

design.md就是对于特定产品，原型设计的"宪法"，它是可复用的公司级资产，对于同一个产品，设计约束规范应该是固定的，对于不同的产品，理论上设计约束规范应该是不一样的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ecf0a61&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdQAulc4h1F2xZKELIibAcb9RrecHib758Qr3sRPxADsnQeIPU8l20uamXkfS9YNnIS16a1GnMnxoDKnp4R2WwufKOeoDUlDma9w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第三个基线，arch.md，架构约束规范。

**1. 不同公司，不同产品，不同团队，不同技术栈，原则上约束不同；**

**2. 相同公司，相同产品，相同团队，相同技术栈，原则上约束相同；**

这个规范约束，不会因为你做需求a还是需求b而不同，这个东西，就是架构约束spec。

******【5】****产品，设计，架构三个基线是“宪法”，具体到执行的时候，是如何完成“执法”，如何完成规范到实例的映射，如何规范驱动的呢？**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=153113d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXedzDk0I2uOIcsfOibL588lIKgXwWwpz4RAmoIeJGKEicOqPJnPEicObom5PwHPF86qbqVSibn3jchX2c5krqu818DPQ9SB5bNicDgY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

如上图所示：

1. 左侧是基线约束与规范；

2. 中间是一个具体的需求；

3. 右侧是针对这个需求，规范实例化后的实际产品需求、需求原型、需求架构；

假设我们要做需求A，实例化的过程如何呢？

**步骤一：需求实例化。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=76d1a0a8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfbY656IX3SjibFe6AkHoxxqSD4bUDCKbwx7bpBrRuibGLNEdLOcR83f9QcBvCOziaa7ck2ssekMSfRrtTC3Mzibulg4SsIDS11xmw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**输入：prd.md模版 + 具体需求 + 人调优审核兜底**

**输出：prd-A.md，具体的需求文档。**

**有人会问，产品经理，设计师，架构师被蒸馏成基线之后，是不是就没用了？**

答案是否定的。AI不可能生成完全确定的prd-A，**必须人要在中间反复对话，调优，补充，审核，折衷，兜底。**

但这个过程，是人与AI的高效互动，而不是人与人之间的低效沟通与评审。

**步骤二：设计实例化。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e88e9348&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXeg5c1HGko1FbMhKGNZdfLOurs78fIfrT9Lv8LzNo4hOCLEx3oupz9iboAktictzQb425LriahI3NSFViamGyFKcLyCxsVKQVR6q7o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**输入：design.md（约束） + prd-A.md（需求） + 人调优审核兜底**

**输出：design-A.html，具体的设计原型。**

**如果有通用的设计实践，可以升级基线，公司与团队的基线，是需求与项目的底线，底线会在不断做需求，不断打磨项目的过程中逐步完善，底线逐步提升。**

**步骤三：技术架构实例化。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3b07b7e2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfPK5mHPBvUqZxCd48pYGrDnOJ4FY7f2Mrkh7DQbib2x8kVKdsBcZKl6GsbzChb7hkiacYbPy3KDMrXzCicljxsDYUsjD0KDwPNfM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**输入：arch.md（约束） + prd-A.md（需求） +design-A.html（原型）+ 人调优审核兜底**

**输出：arch-A.md，具体的技术与架构设计。**

**步骤四：生成执行计划。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b5db44be&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdcG0jibPe0ZmQVKsF8aiasAHuBIXDVfpR3YicAkToUvVtLIHBN5BPIEicNmPOiagZPm6HsVmlgxJ4JcPlOgkMAahrbMos8mtmZe08k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

进入PLAN模式，让AI读取【基线文档】【实例化文档】：

1. 实例化文档告诉AI"需求是什么"；

2. 约束基线文档告诉AI"边界在哪里"。

最后生成PLAN-A.md，包含对于这个具体需求的原子任务拆解、依赖管理、验收标准、风险回退。

注意，**PLAN-A.md也是需要人来调优审核兜底的，这个过程中可能涉及多次人与AI的对话互动。**

**步骤五：执行执行计划。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=653af2ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcEHfqiaZOK6f5lSRzCzpn6KOUibicjdwzOeGtw1EiaicoPfdEGjrb7FfjgPIgPKpNzlm1OGF7Bscyujajkwj0ph2RbaRBbFcjmaQhc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

接下来，进入CODE模式，真正把代码写出来。

当然，**最终得到的交付产品也是需要人来调优审核兜底的。毕竟，只有人能为结果负责。**

******【6】****SDD规范驱动开发，为什么能极大的提高产研效率？**

它极大地减少人与人之间的沟通与评审，要把沟通前置为规范沉淀。传统流程里，每个需求都要走一遍需求评审、设计评审、架构评审，这些沟通是重复的、低效的。

******【7】****SDD规范驱动开发，人的价值是什么？**岗位会消失么？

在企业级SDD开发流程过程中：

**1. 人的角色从写代码，变成定规范、定约束、反馈、审核、决策、兜底；**

2. 由于1，**仍然无法缺少产品经理，设计师，架构师等岗位**（除非，某一个岗位的判断力，能被另一个岗位吃下来，目前来看，最不可能被吃下来的，就是技术岗，因为产品和设计师根本无法做技术上的决策和判断）；

**【8】SDD，一幅图简单的总结？**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b236d574&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXfD8PsPLv42kicMmSQFnz3Az2YPuklJRjk6nnLMEo1wDdnobneXOlxWVb9sogoWNHyOX3AOB6MC0CsatU8kGshGFv7F3cIXG9PI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

SDD全流程，总结下来，就上面一张图：

**1. 通用层三个基线：prd模板、design约束、arch约束；**

**2. 实例化层三个产出：prd-A、design-A、arch-A；**

**3. 执行层两个模式：PLAN和CODE。**

几句话核心要诀：规范先行、人类决策、AI执行、人类兜底。

**【9】对于没有建立SDD流程，没有建立基线的公司，要怎么做？**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=28269424&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FO1HUibMqqHXd6PgBVUSicEgnd7zHT7EqfDSic5lPtD9JDeMr511H88fE5NkF5jichm9iap39Fk02iarSntslIePCCOjwL33AEsDXT0gEeo2b9dEuQ%2F640%3Fwx_fmt%3Djpeg)**

**1. 建立3个基线；**

**2. 梳理并跑通流程；**

**3. 做项目的过程中找到流程与基线的不足；**

**4. 持续迭代与优化，不断提升公司AI能力上限；**

**【10】课后作业（发布在星球）**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1cdaa74e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcf21RiaibrO8lyxNHoPPlGYibxoecZwxOqKq1QbkrGvTkFYwPJSkJaVvb8NPO5uBwnP1ribdrEScic9ZAG9ENjfaOcGbRiarMEn2MR8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)**

**【11】所有资料（发布在星球）**

**1. 三大约束基线（来源真实企业，已脱敏）；**

**2. 三大约束实例（**来源真实企业**，已脱敏****）；**

**3. 直播PPT；**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf576880&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdcfenFQFEicX8Gibcib3xKmib9G8Sb0XsmaXib6kfXpRZMQDGicEUcKick7C2BMRYv9KT2EIh4E09WEd1Fial5GaflUYJDNsnicZmRoq2c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**阅读原文获取。**

**===全文完===**

**企业里真正的AI编程是什么样的？**

AI研发工作台，SDD全流程，祖传代码AI接手，Human On The Loop，端到端的自动化，垂直Agent多智能体的编排，FDE新模式解决业务问题...

做了一个新项目，2个月（12.1-1.31），实操企业级AI编程，欢迎来玩。详见：

[企业级AI编程（2个月集训）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981885&idx=1&sn=4521017d78661f3e9723924621cc67ec&scene=21#wechat_redirect)

**下次直播：AI编程个人10倍提效。**

欢迎预约，届时分享资料和PPT。

[阅读原文](https://t.zsxq.com/SeNy0)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b88deeb8&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODYxMDA5OQ%3D%3D%26mid%3D2651981945%26idx%3D1%26sn%3D51d24fba628274caf933a1e098ecd4dc)
