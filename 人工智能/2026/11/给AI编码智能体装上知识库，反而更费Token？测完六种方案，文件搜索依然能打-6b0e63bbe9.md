---
title: "给AI编码智能体装上知识库，反而更费Token？测完六种方案，文件搜索依然能打"
source: "InfoQ 中文"
category: "人工智能"
score: 78
published: "2026-11-28T10:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298131&idx=3&sn=82ba55f2c25ed366311de44bf8186b3e"
tags: ["编码智能体", "语义检索", "SWE-bench"]
---

# 给AI编码智能体装上知识库，反而更费Token？测完六种方案，文件搜索依然能打

JioHotstar 用 SWE-bench 和 CodeScaleBench 测试六种 AI 编码智能体代码检索方案，发现按任务特性选择检索方式更关键。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298131&idx=3&sn=82ba55f2c25ed366311de44bf8186b3e)

## 内容

InfoQ 2026-11-28 10:15 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2a249402&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNia7KkA3w6lmaC5gIytMz7vetjh6fyjHEibremibkUicIj3j1mlhH4dtu6EwCYPdcpxSqfWicZybeJ3zgbiaOicTDjsx6jsQ7SZ6tGiaoI%2F0%3Fwx_fmt%3Djpeg)

JioHotstar 对 AI 编码智能体的知识库方案展开基准测试。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 ｜ Leela Kumili

译者 ｜ 田橙

JioHotstar 评估了 六种帮助 AI 编码智能体理解大型代码库的方案。结果显示，在目标明确的工程任务中，结构化代码搜索表现良好；面对需求模糊的任务时，语义检索则更有帮助。评估还发现，增加检索层并不能稳定提升任务完成率，也不一定能够减少 Token 消耗。

JioHotstar 高级资深工程师 Abhishek Bansal 对比了文件系统工具、Sourcebot、Graphify、CocoIndex Code、Repowise，以及一套内部开发的检索增强生成（RAG）管线。团队使用 SWE-bench 和 CodeScaleBench 的部分数据集评估这些方案，同时针对 JioHotstar 的代码库构建了一套自定义问答测试框架。实验采用 Claude Sonnet 作为解题模型，并衡量任务准确率、Token 消耗、智能体交互轮数和工具易用性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=65cc92ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgrpMXWrY7UOHnRcDgDfWyI6S6kjGfpbMVw1g6SeE6GaC1TOQIxDR0fw5tQrSIkpkssRB1uhiaoua17oXt7ToPKue0k8SuUqVMg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

JioHotstar 用于评估 AI 编码智能体代码检索方案的基准测试设置。（来源：JioHotstar 博客文章）

文件系统基线方案依赖本地检出的代码仓库以及标准的搜索和文件操作，在目标明确的任务中依然具备竞争力。Sourcebot 提供索引文本搜索、符号定义与引用查询以及文件读取等能力，在难度更高的 SWE-bench Verified 任务中表现优于基线方案，成本也更低。但在较简单的 SWE-bench Lite 任务中，检索通常只会增加额外开销，并不能稳定改善结果。

CodeScaleBench 呈现出了不同的规律。当智能体需要理解模糊的问题描述，并将其对应到无法通过精确文本或符号搜索直接发现的实现细节时，语义检索更有帮助。这些发现表明，检索方案应该根据任务特点进行选择，而不应被视为可以相互替换的通用解决方案。

报告还强调了工具设计的重要性。相比需要进一步验证的高层抽象，智能体往往更倾向于使用开发者熟悉的操作，例如搜索文本、读取文件和定位符号。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3757c905&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNgQOCia00mEhdyM1I4RQzk85mAeO1ETdcnpTwcAZC9KxttYOh53FqfUKtsefznV4zBicyhXqVMxia7F0roicVdBYEeQBUCEWiayyibHI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

不同编码智能体知识库方案中各类工具的调用情况。（来源：JioHotstar 博客文章）

Siddharth Vaithinathan 在一篇 讨论该研究的 LinkedIn 帖子 中提出了一个更宏观的架构问题：

> 编码智能体是否不仅应该理解代码，还应该理解创造这些代码的公司？他认为，仅对代码仓库建立索引，无法捕捉架构决策背后的原因、塑造这些决策的约束条件，以及工程团队从过往事故中吸取的经验。

Vaithinathan 建议将智能体的知识范围从代码和文档进一步扩展到架构、约束、决策、决策依据、事故及其结果。这些上下文可以帮助智能体在提出修改建议之前评估现有设计选择，尤其是在那些架构决策深受历史运维经验影响的系统中。

Tarun Bhargava 提出了一个与基准测试结果解读密切相关的问题，特别是在评估只采用有限数据子集和概率模型的情况下：

> 同一套配置多次运行后的成本与准确率数据呢？

JioHotstar 的评估并未找出一种能够在所有任务中表现最佳的检索方案。JioHotstar 建议保留文件系统工具作为基线，在目标明确、以代码为中心的问题中使用结构化搜索，在需求模糊或涉及多个模块的任务中使用语义索引。JioHotstar 工程团队还强调，除了任务准确率，还应衡量工具调用轨迹，以判断检索是否减少了不必要的探索。研究结果进一步说明，检索能力需要同时匹配具体的编程任务以及智能体浏览代码库的方式。

原文链接：

<https://www.infoq.com/news/2026/11/jiohotstar-codingagent-retrieval/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[“笑死，谷歌亲自教你怎么蒸馏 Gemini”](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298080&idx=1&sn=0a25a4129175ea6c6b8d2d78df8e2112&scene=21#wechat_redirect)

[这下，OpenAI 真有两个“Tibo”了！](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651298014&idx=1&sn=e484112861cdf3a2393a8958233689de&scene=21#wechat_redirect)

[全球线上老系统不用再维护了，一年内全得用AI重写？一位写代码二十多年的千亿公司CEO最新判断](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297991&idx=1&sn=820c454c3c147a051e63eb11ef7d693c&scene=21#wechat_redirect)

[被中国网友扒出“偷数据”，7.7 万星开源AI编程神器创始人当场破防：今晚就闭源！](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297977&idx=1&sn=f289f53c8fe1139932839cf210c7b251&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=23e01128&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)

[阅读原文](https://www.infoq.cn/article/Ql4GGMIEqA3bI2W2lh7h)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b7ec99be&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651298131%26idx%3D3%26sn%3D82ba55f2c25ed366311de44bf8186b3e)
