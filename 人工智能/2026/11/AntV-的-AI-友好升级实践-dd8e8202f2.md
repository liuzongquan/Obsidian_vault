---
title: "AntV 的 AI 友好升级实践"
source: "数据可视化 AntV"
category: "人工智能"
score: 70
published: "2026-11-26T19:22:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3NTU4OTc3OA==&mid=2247501687&idx=1&sn=a4fab31ee65a4fa56c78baf14178ae4f"
tags: ["AntV", "llms.txt", "Agent友好"]
---

# AntV 的 AI 友好升级实践

AntV 从文档导出、示例运行与任务指引等方面做 AI 友好升级，方便 Agent 读取与调用。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3NTU4OTc3OA==&mid=2247501687&idx=1&sn=a4fab31ee65a4fa56c78baf14178ae4f)

## 内容

原创 福晋 2026-11-26 19:22 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ffc13141&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlbtM8g9o1t6QR1eHIcYmD0duLWibX8t2fwIxpj6qtOW7Bk8qqALZ5J573IpTqichWQxh9qtODYlUeS2GE3Ey5FCGNOwJ4PAQQN7hO6IjOqJDA%2F0%3Fwx_fmt%3Djpeg)

AntV 从文档、示例、Skills 与检索等方面进行 AI 友好升级，让 AI 更容易获取知识、理解图表并完成可视化开发，通过真实任务评测验证升级效果。

AI 时代，开发者使用可视化工具的方式，正在发生变化。

过去，我们打开官网，搜索 API，找到一个接近需求的示例，复制到项目里，再逐步调整数据和样式。现在，越来越多的任务从一句话开始：“用 G2 展示各渠道的月度销售趋势，支持筛选，并标出异常月份。”

这句话背后的工作并没有减少。选择图表、理解数据、查询 API、处理版本差异、编写代码、运行验证，每一步仍然需要完成。变化在于，AI 开始参与这些步骤，文档和示例也多了一类使用者：替开发者查资料、写代码和调用工具的 Agent。

这给开源工具提出了一个具体问题：**我们为人准备的文档、示例与 API，能否被 AI 正确获取，并用于完成真实任务？**

---

围绕这个问题，AntV 从官网内容、示例运行、任务指引和工具调用几个层面进行了 AI 友好升级。

## 社区实践：从内容可读到任务可用

在《Making agent-friendly pages with content negotiation》一文中，Vercel 介绍了通过 HTTP 内容协商，为浏览器提供 HTML、为 Agent 提供 Markdown 的做法。页面仍然保留适合人阅读的界面，Agent 则可以直接获得正文、标题、链接和代码，减少导航、样式及脚本等无关内容的干扰。

Mintlify 在《What is llms.txt? Breaking down the skepticism》中讨论了另一个环节：通过 `llms.txt` 为 Agent 提供内容索引，让它知道有哪些资料、应该去哪里读取。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f3c2720b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t6g3qJg2OK8HibByL0qNnGFIsQbxMWWdAopHnZJSWCAhR0mxxAaMdO456r358s6go6rX68JHQVeJic4utib3focdQcFN7v5PhxnCc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

索引还需要出现在 Agent 能够发现的位置。Mintlify 的《Docs URL Benchmark》发现，去掉 HTML 导航后的纯 Markdown，可能让 Agent 失去继续查找的路径；在页面中加入 `llms.txt` 链接后，无效 URL 请求明显减少。其测试中，各种格式的回答准确率都维持在较高水平，改善主要体现在检索效率与成本。

任务指引也存在类似的问题。在 《We gave agents better instructions》 中，Mintlify 提供了获取最新任务指南的命令，但 Agent 最初并未主动调用。加入明确的入口提示，再围绕失败任务修改指引后，结果才得到改善。Vercel 的 AGENTS.md 评测 同样说明，技能是否被触发、文档是否与项目版本匹配，会影响最终表现。

这些实践让我们看到，AI 友好涉及一条连续的使用路径：资料能否被发现，内容能否完整读取，指引能否在正确的时机出现，最终实现能否得到验证。

对于 AntV，这条路径还多了一层要求：可视化知识大量存在于可运行示例中。AI 需要理解的既有文字，也有数据、代码、依赖，以及代码运行后产生的图形和交互。

## 文档改造：让 AI 完整读取文档与示例

人在浏览器里看见一张图表，通常会认为这个示例已经完整地存在于页面中。但对于只读取 HTTP 内容的工具，情况可能不同：它拿到的可能是一个空容器、一段组件引用，或者等待 JavaScript 执行的页面结构。

尤其是文档中的交互式 Demo。如果导出 Markdown 时只保留一个组件标签，AI 虽然读到了“这里有示例”，却没有读到实现示例的代码。

AntV 的改造从内容导出入手。给文档和示例提供对应的 Markdown 地址，将内联 Demo 和引用的示例源码展开为代码块，把卡片转为带说明的链接，并为无法用纯文本表达的交互内容保留原页面入口。

以 G2 为例，开发者可以直接访问：

* 资料索引：查找文档与示例。
* 快速上手 Markdown：读取安装、初始化和绘图代码。
* 基础折线图 Markdown：获取示例源码和运行页面链接。

这些入口各有用途。Agent 可以先读取索引，再按任务选择相关页面；需要整体导入或离线处理时，再使用全文内容。这样的组织方式保留了按需获取知识的空间，避免每次提问都装入整站文档。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7dddc852&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t7z82odWJCF3J75XPJCC3Oka0hwZJdn7Mt9upXt4jyEO6n5iamnogcia0TvoNnDdzctRPg3z4SKiahBV4rvPmRnOtkC86Xu4XhpEc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 示例升级：用 Spec 清晰表达图表结构

过去，G2 示例主要通过链式 API 配置图表，数据、编码、样式和交互分散在多次方法调用中。AI 阅读或修改复杂示例时，需要追踪这些调用作用于哪个节点，再还原完整的图表结构；跨示例复用时，还要处理不同写法之间的差异。

为此，G2 将示例全面升级为 Spec 写法，用结构化对象集中描述图表，让数据与视觉编码的关系、多个图层的组合以及交互配置更直接地呈现出来，并同步统一文档中的示例表达。

AI 可以围绕明确的配置位置理解和修改图表，例如替换数据、调整编码或增加图层；不同示例也能以统一结构被检索、组合和复用。开发者则更容易检查 AI 修改了哪些配置，以及这些修改是否符合需求。

```
chart.options({  
type: 'interval',  
data: [  
    { channel: '线上', revenue: 120 },  
    { channel: '门店', revenue: 90 },  
  ],  
encode: {  
x: 'channel',  
y: 'revenue',  
  },  
});
```

## 开发支持：用 Skills 与检索提供任务指引

文档和示例可以被读取之后，AI 仍然需要判断：当前任务应该选择什么图表、采用哪个版本的用法，以及哪些配置约束必须遵守。

为此，AntV 通过 Chart Visualization Skills 将图表选择、产品用法和常见错误整理为面向任务的技能，供支持 Skills 的 AI 编码工具使用。包括 G2、G6、X6、GPT-Vis 等产品的技能，覆盖产品使用方式、常见约束和实现建议。

在支持相应技能机制的工具中，可以按项目说明安装：

```
npx skills add antvis/chart-visualization-skills
```

同时提供 HTTP、CLI 和 API 上下文检索入口，例如，可以通过 HTTP 查询 G2 堆叠柱形图相关资料：

```
curl 'https://sive.antv.antgroup.com/api/v1/context/retrieve?query=bar+chart+stacked&library=g2'
```

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=611c9320&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t57HHQYHj10re9bLmJic0MlGDCvgQOKklDDF5Bog4FhiaZXRulqia35SCQ3INEgibJTquHQEYsmeuMGx2bEECanzKQgxayiaM1hwQQE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 效果验证：用真实任务评估图表生成质量

文档和示例更容易读取，最终能否让 AI 更好地完成图表开发？以 G2 为对象，在保持模型、读取工具、任务和执行预算一致的条件下，对比使用新旧官网资料生成代码的结果。

评测使用 **Kimi-K2.5**，开启思考模式。包含 **48 道题、199 项验收要求**，任务包括生成图表、示例改造和 GitHub 上真实用户 Issue 等。从首页、图表介绍、文档和图表示例四类入口出发，覆盖对比、趋势、统计分布、层级关系等图形，以及比例尺、标签、图例和部分交互要求。

模型通过 HTTP 读取官网内容，每次生成最多读取 12 次网页，每次读取正文上限为 24,000 字符，生成限时 300 秒。执行完成后，由人工逐项检查图形、数据表达和交互等是否符合要求。

整体完全通过率 79.17% ，相比旧站点提升 **25%** ；检查项通过率 84.42% ，提升 18.59%；平均单次生成耗时降低 **15S**；网页平均读取次数降低 1.31 次；Token 消耗也明显下降。

**检查项通过率**衡量全部验收要求的完成情况，每个检查项权重相同；**整题完全通过率**只统计所有检查项均通过的题目。图表能够显示，不代表整题通过；比例尺、数据处理或交互行为不符合要求，仍会被记录为未完成。

我们还补充了不提供官网资料、也不开放网页读取工具的生成实验。仅靠模型已有知识生成代码，最终通过率仅为 **31.26%**。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9fc2e48d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t7gRSxiaY4JVJKAUEzj7s2tAQjn7yqUt4PXtr7KIav8lRZl2Q5PyDAVrJ1b6jHNIGqALCAZK7Hhc0yYQnllPCkrnNyjMugIxkjo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 最后

欢迎在你的可视化任务中，试试 AntV 新版文档、示例和 Skills。如果遇到资料读取不完整、生成代码无法运行，或图表效果不符合预期等问题，欢迎在本文评论区交流，或向对应产品的 GitHub 仓库提交 Issue。

1. <https://antv.antgroup.com/>

2. <https://github.com/antvis>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4210f395&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3NTU4OTc3OA%3D%3D%26mid%3D2247501687%26idx%3D1%26sn%3Da4fab31ee65a4fa56c78baf14178ae4f)
