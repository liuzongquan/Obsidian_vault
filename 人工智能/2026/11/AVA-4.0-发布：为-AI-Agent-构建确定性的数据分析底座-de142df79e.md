---
title: "AVA 4.0 发布：为 AI Agent 构建确定性的数据分析底座"
source: "数据可视化 AntV"
category: "人工智能"
score: 72
published: "2026-11-30T16:31:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3NTU4OTc3OA==&mid=2247501741&idx=1&sn=f5cce02f366a004ee580ac8a9b7a2555"
tags: ["AVA 4.0", "业务语义层", "Text-to-SQL"]
---

# AVA 4.0 发布：为 AI Agent 构建确定性的数据分析底座

AntV发布AVA 4.0，面向AI Agent提供数据语义层与多引擎计算，解决Text-to-SQL口径漂移问题。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3NTU4OTc3OA==&mid=2247501741&idx=1&sn=f5cce02f366a004ee580ac8a9b7a2555)

## 内容

原创 半璇 2026-11-30 16:31 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2e422d7d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlbtM8g9o1t6EMeLmeFAt4vicOfpgR5xRqictZxdFVVNOFMsBicxYW1YOGIP8ORD3tOuS32y0GcTNWXTjk1iadkFQB8FXXYw0mhucoiaR1FMiaGfjY%2F0%3Fwx_fmt%3Djpeg)

AVA 4.0正式发布。在 3.0 规则洞察与图表推荐的基础上，它全面演进为面向 JavaScript 应用与 AI Agent 的开源数据分析框架，统一整合数据语义、多引擎计算与可视化表达，为智能分析提供可接入、可编排、可审计的工程确定性。

当数据分析从固定看板走向 AI Agent 主导的多步探索，行业的焦点已超越“大模型能不能写 SQL”，转向如何在复杂业务中实现**口径一致、计算可靠与过程可验证**。

**围绕这一命题，AVA 4.0****正式发布**。在 3.0 规则洞察与图表推荐的基础上，它全面演进为面向 JavaScript 应用与 AI Agent 的开源数据分析框架，统一**整合数据语义、多引擎计算与可视化表达**，为智能分析提供可接入、可编排、可审计的工程确定性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c894b5ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t4FUhs7THbHWMtzp70CiahIicdAX2p2QAybQtxOH60YHUmOrLjW8K11hVUKMuH9nh9c7QFibm19pMAu15UCdmxYXCRKdznfb07cmk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 核心升级速览 (What’s New)

#### **业务语义层：解决 Text-to-SQL 的“口径漂移”难题**

大模型懂语法，却无法凭空推断企业的业务规则。AVA 4.0 构建了统一的数据上下文模型，将表结构、统计画像与可复用的业务语义层（Semantic Layer）独立沉淀，实现人机对齐，从源头保障多轮推理的口径一致与结果可复现。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=95d3e5a4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t6ccFjTUqx6lPnJeqanhib5iagNXnzYHlNvCcXjCr8WEW4poBua1v7cIrUu2Up1hwu4kbTdUcUGvmoNAE0micLZHuL3yicvVRpeibcs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b8681f7b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t4pGYOGSibPkiaLatVo8IkxF8V0B6ByF6JMA1XDIV3VrY3tMSzHDLWpjiblLbbAoib1Gmia5DVCZI6ur3iaNa5FvAicpkAQibPiaSBRuGmE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

#### **计算与推理分离：面向真实数据源的混合执行体系**

在异构数据源与海量明细面前，将原始数据塞进上下文窗口既不经济也不可靠。AVA 4.0 打通多源数据接入，支持 **DuckDB、Python、JavaScript 及数据库侧下推**执行。Agent 专注拆解与规划，引擎负责真实的筛选、聚合与转换，仅将精简后的执行反馈交还模型，形成可靠的数据闭环。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6fa4fd4a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t47fIS46BicV60yfYxhuCichibic3UlndiaUyGOVkQ4eeSbmhkxnBdiaPzaVyaqicRyhAQ7icmWDSDibMG7EH8I56oZdAYeZR1Qic83ODrUY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

#### **可视化即探索：启发式选图与交互式表达**

在探索式分析（EDA）中，图表不仅是静态结论，更是触发下一轮追问的认知界面。AVA 4.0 将分析意图与数据特征抽象为启发式选图知识，并协同 **AntV GPT-Vis** 渲染可交互、可分享的图表，打通从底层计算到视觉洞察的表达链路。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=21222ea7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t5e1k7iavXcSliahhyfibPicTiaJ8ALeXcuFpQGREksZh84ibDicwdLNOXyMZsw7E82UdZpOwfkZEVVokp2EjCkjLzZEXsNvwlhLPa3h0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

#### **全链路可审计：打破多步分析的“黑盒困境”**

商业决策中，无法回溯验证的结论等同于不可用。AVA 4.0 完整暴露每次执行的查询语句、中间数据与运行状态，支持将单次节点的 **SQL、结果数据与图表绑定交付**。面对结论分歧，团队可精准下钻至指标口径或数据证据层面核对修正。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=39063a6e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t4cz5K8Yxhv0VdMRaoSDkiaAceDlibJc0K0M5E8BjPtzFhT8mdxUcvpsWGItTTWjeAxFnQiaicgPj6lN22azX7bROyoIoECVdEaPzc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

#### **面向工程生态的灵活集成**

* **Skill & CLI**：为已有 Agent 提供开箱即用的数据探索、查询核对与图表交付工具链；
* **JavaScript SDK**：提供原子化的上下文、计算与可视化能力，便于在自建应用中灵活编排定制分析体验。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a78bfe13&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t4ptCkKiawmQoeoKo1T1StH5pxqmEAIjCMgHM5snPDJ7C1VskOm5hVicIS9ibmwjRF64mP2ICAHgaX1icyJXv1pJHGicZjhsDsiaZN5U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a1ac53ad&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t7YG2xVpecMsN85VGicCQdeLmGLv9xjPe2sjS1d5QY7ibrbhA0gGOFYLHz4u6xe17ic1Ns7ZUf9IHaMgeSCCv1Ndj7VWKEIhjicfWc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

智能分析的演进方向，不是用黑盒模型取代严谨的数据工程，而是**为 Agent 建立一套清晰、受控、可验证的分析运行时。**

AVA 4.0 现已全面开源。欢迎前往 AVA 官网 体验 4.0 版本，将其接入你的 Agent 与业务流程；如果这个项目对你有启发，也\*\*欢迎在 GitHub 上为我们点亮一颗 \*\*\*\*⭐\*\***️ Star**，与我们一同共建下一代开源数据分析基础设施！

* **GitHub 仓库**：`[https://github.com/antvis/ava](https://github.com/antvis/ava)`
* **AVA 官网**：`[https://ava.antv.vision/](https://ava.antv.vision/)`*(或点击文末「阅读原文」直达)*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e71b229&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t5PlHTWBs5FE0WdwvRTKjGPCTz29xMoQbxBAoqVylt7vj7cn4fTDg6ibrXWn9h4WHria2DKCRr6NWGacjIlrmVBZm2oicjKial3ylA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[阅读原文](https://github.com/antvis/ava)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8e07230c&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3NTU4OTc3OA%3D%3D%26mid%3D2247501741%26idx%3D1%26sn%3Df5cce02f366a004ee580ac8a9b7a2555)
