---
title: "如今程序员面试，为什么都问Agent？（代码，架构图，提示词，PPT都分享）"
source: "架构师之路"
category: "综合"
score: 72
published: "2026-11-19T12:27:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac"
tags: ["Agent架构", "Token成本", "上下文腐烂"]
---

# 如今程序员面试，为什么都问Agent？（代码，架构图，提示词，PPT都分享）

架构师之路发布 Agent 原理与实践直播纪要，讲解大模型无记忆、token 成本、上下文腐烂与 Agent 架构设计要点。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)

## 内容

原创 58沈剑 2026-11-19 12:27 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f22af32c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FO1HUibMqqHXc8JqfQslian9au3Fe1XJtsNRd2uWuhyxdRK0zHkwqPkNIuzZ07BdR8qkBEqJ3zSWAanObIJnRia4qhW9kRoXepK7tWLHCLv3Q7g%2F0%3Fwx_fmt%3Djpeg)

长文，慎入。

**昨晚直播《Agent原理与实践（1）》，今天发个纪要，文末把资料分享给大家。**

**本周直播AI编程个人10倍提效，欢迎预约。**

**《Agent原理与实践（1）》纪要。**

**【模块一：基础知识】**

**知识点一：大模型没有记忆。**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f85d3970&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXca2dKh4nhicOtMDnfgULnKMJQSWULrjSV9SKLic2YQ9dDlibfyS19DUDBRAjRv132jshfJxKGPX6icIF8wUm6Viby4Pmv85EPkZqlc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**知识点二：token是最小单位，token就是钱。**

**表达相同的意思，中文存储空间小，但token消耗多。****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9a7067b3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcQjo3D8CphPPibxur5icaDRdXJg7GuMFcttiae5GVdgCpFQq2nQxEUXwpkHbQ56HEsQj2kvX6sZpmZOLdX8nHv5iaoiccWjJ8RMiano%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**如果说普通聊天token消耗是1，Agent消耗就是4，多Agent消耗就是15（上下文要复制很多份）。**

**多Agent确实能提速，但站在成本的角度，未必好（token就是钱）。**

**知识点三：为什么模型会遗忘。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bf20398d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXelVaPW4PjtSpmUatcaKl1UjPNnqCgVib6ocD8EB1FjNrKPNx01EmCg6R6ib8FN2Y6JE4VIw3BDtfSDECT0VLaUwkj11v7kPI8S0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**硬限制：上线文有限。**

**软限制：上下文腐烂。**

**注意力机制决定了，性能随着token的增加，平方级下降。**

**小结**

**Agent架构设计，重点就是考虑：![](https://wechat2rss.bestblogs.dev/img-proxy/?k=af201850&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcFn45HazlQwYxSeepHIrKibMeeia9xQujKVbwB2SUnWicfKmib7unf4XAVG1X0SS8EPhPQbntr3SFZxIIr0r7mjbD2icRSagdRvR3c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**1. 记忆怎么设计？**

**2. token怎么节省？**

**3. 上下文放哪些东西？**

**知识点四：幻觉是由大模型的机制决定的。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=942d3aa3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfTgicpZ2iaq3aeBCdPxRAmaIRo55ibckrFZPpweLtqohT66PlxF46MxDWWmvEBCLyRl0RYrUBvCOTwmWuNmH8X1eibSfF5ACgH9zE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**1. 训练阶段，只看到概率；**

**2. 评估阶段，瞎猜评分更高。**

**知识点五：如何尽可能的降低幻觉？![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c431d32d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdT1xiaVhcycrEt6wRk5lWBUpCp5B1EM2ClJRDN38ah1FvnFicsBQiblJU5sia0qlKTMOSWgX0hEU7B2vh11tat6W7t18icgGonNP28%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**1. 提示词提醒，效果有限；**

**2. 根本方法，是要做验证（大模型说什么不算，Agent进行验证才行）**

**知识点六：什么样的任务适合交给大模型？**

**判断标准就一句话：是否能够被低成本验证。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=998f6b19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXeQ6J9Fjoy1xe7eicjnsO1PxiaA3rZFI4nCficLRxs21e2fh7ia9RKR7kIDx96JWHsibjMPQdjyl6afK5b2SP3Xbq2FGAT3dg8AqtXI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**例如：写代码，做翻译，改文章。**

**为什么编码Agent最先火起来？**

**小结：关于“幻觉”，对Agent设计的启示？![](https://wechat2rss.bestblogs.dev/img-proxy/?k=48c798cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXds3GuC50nt6QHbHdDgrThYIiaEcPeaTS9dnH5sibfwcgWicMGkQIrIciczciaZujGG30dso9o9E8ldfSBcwzY7U2W1yV5FQu8SKQiag%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**1. 不要想着消灭幻觉，这不可能；**

**2. 降低幻觉，核心是验证（Agent里要有验证步骤，例如SDD的spec验证，TDD的test case验证）；**

**3. 能低成本验证的业务场景，才适合用垂直Agent来解决；**

**知识点七：上下文不够的问题，怎么解决？**

**核心解法：按需加载（下一讲会更细致的讲）。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d7155a73&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdf0N33ia4Ar2MdibR3lzH6DTLyKWuvYdOauVricaBwOlOzYJ6Hl6pvibUDCB6pX8iaqD3HZnX1GRYcibVWjsjeFkewJyB58z7KA8hzM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**skill的渐进式披露，就是典型。**

**MCP没有渐进式披露，非常消耗token。**

**知识点八：上下文的处理方法1，丢弃。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=336b7578&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdFYNdL3TWYibrSibmQWML26DyQDONxl79BmXvYHpHHg9tqhEXB4hChhzjk2fzMca1IpzHQ0cObSWjHB09H9zibBdFLSMP57Oc0UQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**丢弃最久的，简单粗暴，不推荐。**

**知识点九：上下文的处理方法2，压缩。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=81dcbc9b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXesQAEzwJvicVsLInlpicPWaF36d9TxSbwfpUtomSovaQgwJavIoxcY9VUZyelwR2cwcqdJibsdWic5tkicAj5PIibNOwZiccIo00XFVc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**留哪一些？**

**1. 关键决策及理由；**

**2. 未完成事项及状态；**

**3. 中间结论；**

**丢哪一些？**

**1. 工具原始输出；**

**2. 琐碎的过程；**

**3. 客套话；**

**这三招能降低99%的token消耗。**

**知识点十：上下文的处理方法3，落盘。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=293e6f2b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcwLdH7FEF71ySxsP5lnfIPS1SksWIKIfxk4e8AwAMVyGjDiaRxXVUI1GIvLicibeUMFTd4SgGiaJ1KuUBGtwqYwhypmFk8an7LNdI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**记忆，todo，handoff都可以沉淀为md文件。**

**RAG只是实现方式，并且也很消耗token。**

**小结：记忆的常见设计方法？![](https://wechat2rss.bestblogs.dev/img-proxy/?k=72c2cfce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXeHkBZD9H4WWiakYggHCtTOcVbvbibhme2jFwayJPW3zAIUrnbOqp8geuJYELzibrB7HGOuEjvlKdxOk1072diajAsBUcicYlQ1FPico%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**1. 长期记忆：落盘；**

**2. 短期记忆：内存；**

**3. 定期压缩；**

**知识点十一：工作流与Agent的异同是什么？![](https://wechat2rss.bestblogs.dev/img-proxy/?k=92f48a15&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXficePIMRmjAD7Havyaia57Aq5QcsU0VAD4bwpkoT9MVt2Tv5dDvSGS8N8ricaiazZyBSSvW1WMdJB4NJcrgTzr2CJK8pk746AhXXU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**既定流程，没有不可预测分支，适合用工作流解决（控制流：代码）；**

**难以穷举，需要大模型临时判断，适合用Agent解决（控制流：大模型）；**

**知识点十二：Agent架构的核心，是一个二重循环。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1cff86bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcCEMLtc7UcI3sHmtzrbjGKumM4p4slOEp2n1BGmmRMaooxNTaFUsPRMGObJHbqibVMLKGp1TygzsH5RAKAkepZhG6pdZN97nrs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1f0a51d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcAX3Taxo6wLOUnHSF0AAYL0kIp2VyMBXb3PmZ7oLwuicXSsLM0ORLL1iapD4lzVCwldibzGxSynlWhCcickLFUibHEK1bugYfPz4nU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**外层循环：用户输入与agent输出的循环；**

**内存循环：agent不断规划，行动，评估，直到完成任务的循环；**

**【模块二：代码解析】**

**第一版mini-agent架构：****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ad7afa41&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXcCibGjqKlWTcF8Tiaic20KTNAk7gnok756FO5iaH9xHemffPTicJF0lXE4ib5ic6KgFsgLYOYMCeyNHLO0k6UcGRJTxBhTuo1Jrxjt6Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**它实现了什么呢？![](https://wechat2rss.bestblogs.dev/img-proxy/?k=919a1472&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXePtSC0Afc9U3tYVkH7jBeG2CLKvs1LQOVVxUx0pseIw3J9euc0ePb3mWQ5R3JYBqDz1mLibibd2RetNnUJLiaYujBficM7E5PK3Cw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**1. 配置读取，大模型连接；![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd94faca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfiaKzv6c6Wa4qMfOhQGUNO2a0xOiaqynoica14Gt2TiaPW74lu5HaBdau7OgTwUia9SdqvuWq8ibKy4mwicUAjaeibNDwzFHPbfqCGvcY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**2. 一重循环：用户输入，系统输出；**

**3. 二重循环：大模型输入，大模型输出（此时还没有多轮）；**

**4. 系统提示词；**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=785163e5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXc6icdfo71iarI1Y8rCd5FzkVBTBrE7gvIFfhYXmMwTic3l1cIIIJ4Eia5u8ianSIA0KdAlgMiacpIQKBpS4S7A7TZuN3bLiaRAdZ0MUk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**5. 全量记忆；**

**第二版mini-agent架构：**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=604417f8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXfsLOCdmA9QUick2JibnTW8qmcEYxxaPSb9TNsPYekGeic3lq9zmUic0LibcOCZicFBLWAsF4UAYFuPuDp5zohbyW4JmUIczPsCfhPF0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**它实现了什么呢？![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b921757b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdNZSVR9DUrrtzxdZZD4m1UDqicwzje5eicJMOupypQXzG25rtLRfHgJSvE0qLqXB00KDPULpPDnonJuw0pG17LRCLpFsTPssTtQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**1. 垂直业务场景（sdd-site-agent），并且以外部记忆驱动业务往下走；**

**2. 按需注入系统提示词（需求，设计原型，技术架构，PLAN，CODE等不同阶段注入的系统提示词不同）；**

**3. 上下文压缩；**

**但目前，还没有实现工具与skill。**

**sdd业务和上下文压缩是这么做的：**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7fa05bfd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FO1HUibMqqHXdkKIV37eD5BOCRe0aLXUKNRxpCKHOjzflh9wecnqDuNvaFAiam5sKMJ4x5Rwic7UaS4JsKfBV0VPXstib9sicmkcO7F8T8FIM9Iso%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**【模块三：作业+资料分享】**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d1419572&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdeJYx00Vx7lKs6Pmk7WBoV31eiaSk8QvTBEsuHoGKB2nOMJZygjyYIaZhxib9CbF53XtX4HdKVDYODZs0gkOcpibicXicSy7KsRthw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**全量文章：**

**1. “架构师之路”公众号，不含测试题。**

**2. <https://shenjian.site/，含测试题。>**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=294f5aa6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXcjK4BowXtP7Y476XJl1iakku1QIBThaG4jTSRxjA1AibmUr9oaIVdS8g7j00mRyicMYiayZExLN6vh1Xxo3mFYLadDAkICibGtguWU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

**测试题示例：**

**![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3793e40f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXe87mFTngj5gj9mswyDymc6K2DJMsdocSDBwVvibRMkLbSZfnCuQ4jbwHLaFoEicpict8lH9PVdfFDOC9F6B8QwvpC6wBJibK5U2tU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981982&idx=1&sn=39ed52a9f329a98e9e7da3ce35dd81ac)**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a148fd76&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXdQjicmjJUuxiaamd99HE3ep6AQvOFwicsXDEjrsVegfoyO6rr0QCCySdATeq2SyAHKQiaN7nOO6IVBCDF77xQGwWj4U6l2shOdelI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**资料下载（发布在星球）**

**1. 直播PPT；**

**2. v1和v2版本架构图；**

**3. v1和v2版本生成提示词；**

**4. v1和v2版本的源码；**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d838e478&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FO1HUibMqqHXftuwSjEhIR0CdAQUFxkib3I4fCF224QGDJ67HfhhNfPNsdwtKhhAy1khDmic48756ko9psaft64Hkbal3XeicJyIEdbJKKa9By9w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**阅读原文获取。**

**===全文完===**

**企业里真正的AI编程是什么样的？**

AI研发工作台，SDD全流程，祖传代码AI接手，Human On The Loop，端到端的自动化，垂直Agent多智能体的编排，FDE新模式解决业务问题...

做了一个新项目，2个月（12.1-1.31），实操企业级AI编程，欢迎来玩。详见：

[企业级AI编程（2个月集训）](https://mp.weixin.qq.com/s?__biz=MjM5ODYxMDA5OQ==&mid=2651981885&idx=1&sn=4521017d78661f3e9723924621cc67ec&scene=21#wechat_redirect)

**下次直播：AI编程个人10倍提效。**

欢迎预约，届时分享资料和PPT。

[阅读原文](https://t.zsxq.com/MfvE7)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=07597c2b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODYxMDA5OQ%3D%3D%26mid%3D2651981982%26idx%3D1%26sn%3D39ed52a9f329a98e9e7da3ce35dd81ac)
