---
title: "被智能问数折磨3个月！发现LLM不重要，QueryEngine才是核心……"
source: "dbaplus社群"
category: "综合"
score: 80
published: "2026-11-26T07:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkzMjYzNjkzNw==&mid=2247638573&idx=1&sn=6a5ab7d82ff6d469dfc99c12264fc808"
tags: ["Text-to-SQL", "QueryEngine", "Agent架构"]
---

# 被智能问数折磨3个月！发现LLM不重要，QueryEngine才是核心……

作者复盘智能问数系统三次翻车，指出指标歧义、多轮状态丢失等需由QueryEngine而非LLM解决。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkzMjYzNjkzNw==&mid=2247638573&idx=1&sn=6a5ab7d82ff6d469dfc99c12264fc808)

## 内容

dbaplus社群 2026-11-26 07:15 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4e53f05e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FgiamgWvCHDYY3HibNEOl4XzPNuLAYellTQTeLmajdREXHeLUCIicamLWI1X4gnRWCgGvibd4A5vGv3FH5iaWsl6PZXoOg5nRuwrmv1AiboiaFPFwJw%2F0%3Fwx_fmt%3Djpeg)

LLM只是pipeline里的一个阶段，不是全部。

这篇文章讲一个智能问数系统从需求到上线的完整设计过程——为什么选这个架构，遇到了什么问题，怎么一步步改过来的。

**前提：去年Q4需求下来了**

领导说：运营天天找数仓要报表，排队排到下个月了。你搞个智能问数，让运营自己用自然语言查。

我当时觉得这事不难。Text-to-SQL嘛，接个LLM，把用户的自然语言转成SQL，查数据库返回结果。网上方案一大堆，看起来很成熟。

我调研了两周，看了市面上的方案，总结出一条技术路线：

```
用户输入 → LLM → SQL → 数据库 → 结果
```

简单直接。我跟领导汇报，领导说行，给你三个月。

**一、第一版设计：LLM搞定一切**

我的第一版设计是这样的：

用户输入 → Prompt + LLM → SQL → 数据库 → 结果

所有事情都由LLM完成：

* 理解用户想查什么 → LLM
* 处理指标歧义 → Prompt里写规则
* 维护多轮上下文 → 让LLM看聊天记录
* 映射元数据 → Prompt里塞数据库文档
* 生成SQL → LLM

我在prompt里写了一大堆规则，把数据库schema、业务规则、指标定义全塞进去了。prompt写了2000多字。

我测了几个简单问题，效果不错。我跟领导说：基本能用了，再优化一下prompt就行。

**二、三次翻车**

上线测试环境，运营同事来试。三个问题接连暴露：

**翻车1：指标歧义**

运营问"查昨天华东的签收率"，系统返回了结果。又问"那跟上周比呢"，系统返回了上周的签收率。但数据不对——上周的签收率比昨天还高。

查了半天发现：第一次查的是"签收率"（已签收/已发出），第二次查的是"签收完成率"（已签收/已到达）。两个指标名字像，口径完全不同。系统没有追问，直接猜了一个。

我在prompt里加了规则：遇到指标歧义时追问。但LLM不听话。它觉得"签收率"就是最常见的那个口径，直接用了。

**翻车2：多轮状态丢失**

运营问"华东昨天签收率"→"那华南呢"→"那承运商时效呢"→"按网点排个序"。到第三轮，参数就飞了。LLM从聊天记录里提取参数，提取错了。

**翻车3：元数据映射**

运营说"查网点的票数"。LLM生成的SQL语法没问题，但执行结果是空的。表名不对、字段值不对、聚合方式不对、时区不对。四个问题，每个都能导致结果错误。

**三、复盘：问题出在哪**

三个翻车，根因是一样的：我把太多事情丢给了LLM。

LLM擅长"理解"——理解用户想查什么。它不擅长"控制"——控制参数不漂移、控制指标口径一致、控制元数据映射正确。

我犯的错误是：把LLM当成万能的，把所有复杂性都塞进了prompt。

**四、调研：两个系统的设计哲学**

踩完坑后，我开始认真调研。不是看博客，是看实际系统的源码和设计文档。我研究了两个系统：

系统A（free-code）：TypeScript实现的QueryEngine，有完整的query runtime能力。它的learn系统分布在4个子系统里（SessionMemory、extractMemories、skillImprovement、memdir prompt），每个子系统有自己的触发条件和生命周期。

系统B（Hermes）：产品级Agent平台，所有能力打包在单体里。它的learn是一个完整的产品级系统——从对话中提取知识，存入记忆库，下次对话自动注入。

两个系统代表两种不同的架构哲学：

| 维度 | 系统A | 系统B |
| --- | --- | --- |
| 架构形态 | SDK + 可编程原语 | 产品-平台一体 |
| 执行模型 | 异步管线化（Pipeline） | 同步大循环 |
| 状态管理 | QuerySessionState（跨turn） | SQLite文件持久化 |
| Learn | 分布在4个子系统 | 统一产品级系统 |
| 多Agent | 内建Handoff/Team | 外部delegate |
| 扩展 | Hooks + Plugins | Provider注册 |

**五、关键发现：QueryEngine才是核心**

研究完两个系统，我找到了一个关键发现：智能问数的核心不是"LLM生成SQL"，是QueryEngine——query状态机。

系统A的QueryEngine不是一个简单的API调用wrapper，而是一个多轮状态机。每轮包含9个阶段：

```
1. Turn Preparation ── 从持久化状态恢复上下文  
2. Input Processing ── 标准化、queued items、attachment items  
3. Prefetch ── memory/skill 异步召回  
4. Compaction ── 多级上下文压缩  
5. Transport ── 发送请求到模型  
6. Post-Sampling ── SessionMemory、skillImprovement等hook  
7. Tool Execution ── 工具调用和结果收集  
8. Continuation ── 判断是否需要继续  
9. Stop Hooks ── extractMemories等后台任务
```

learn的挂载点分布在第4、6、7、9步。不是在response完成后才触发，而是在query循环的每个阶段都可以触发。

这才是真正的架构：不是"用户输入→LLM→SQL→结果"的线性流程，而是一个有状态、有阶段、有hook的pipeline。

**六、重新设计：七层Pipeline**

基于这个发现，我重新设计了架构。核心思路是：把线性流程改成pipeline，每个阶段独立、可替换、可扩展。

```
用户输入  
    │  
    ▼  
┌─────────────────────────────────────────────────┐  
│              QueryEngine Pipeline                │  
│                                                  │  
│  ① 澄清引擎 ──→ 缺参数？追问，不让LLM猜        │  
│       │                                          │  
│  ② 状态管理 ──→ 结构化快照，不依赖模型记忆       │  
│       │                                          │  
│  ③ 元数据层 ──→ 表名/字段名/字典值自动映射       │  
│       │                                          │  
│  ④ Prefetch ──→ 相关套路异步召回                 │  
│       │                                          │  
│  ⑤ Compaction ──→ 多级上下文压缩                 │  
│       │                                          │  
│  ⑥ Transport ──→ LLM生成SQL                     │  
│       │                                          │  
│  ⑦ 执行引擎 ──→ SQL执行+结果渲染                 │  
│       │                                          │  
│  ⑧ Post-Sampling ──→ 知识提取+存储               │  
│       │                                          │  
│  ⑨ Continuation ──→ 判断是否需要继续             │  
│                                                  │  
└─────────────────────────────────────────────────┘  
    │  
    ▼  
Learn系统 ──→ 套路库（可检索、可评分、可淘汰）
```

每个阶段只做一件事，做清楚。阶段之间通过共享的QuerySessionState传递状态。

**七、为什么选Pipeline而不是单体**

我调研的两个系统，系统A是Pipeline，系统B是单体。我选了Pipeline，原因有三：

**1、每个阶段可以独立演进**

澄清引擎改了，不影响元数据层。Learn系统改了，不影响执行引擎。每个阶段有自己的测试、自己的迭代节奏。

**2、Hook可以注入业务逻辑**

不需要修改核心循环就能注入业务逻辑。比如在Compaction前抢救可学习内容（pre-compression salvage），在Post-Sampling时提取套路，在Stop Hooks时触发后台任务。

**3、状态所有权清晰**

QuerySessionState是跨turn的运行时状态，由SDK持有。不是散落在prompt、模型记忆、app helper之间，而是有明确的owner。

**八、Context Snapshot：不污染历史**

多轮对话的状态管理有一个隐蔽但关键的设计：Context Snapshot。

传统做法是把状态拼进prompt。但这样做的问题是：状态变化时，prompt也变了，模型看到的历史被"污染"了。

我们的做法是：状态用<system\_state\_snapshot>注入，但不写入持久化历史。

```
Turn1 runner input:  
S1 + U1  
Turn1 persisted history:  
S1 + U1/A1  
Turn2 runner input:  
S1 + U1/A1 + S2 + U2  
Turn2 persisted history:  
S1 + U1/A1 + S2 + U2/A2
```

S1、S2是状态快照，不进入持久化历史。历史里只有真正的对话（U/A）。这样做的好处是：

* Compaction压缩的是对话进度，不压缩状态
* 重建时注入最新状态，不是旧状态+新状态
* Prefix cache稳定——历史不变，状态靠近新turn

**九、流式续流：不是简单重放**

复杂查询可能要10秒以上。用户刷新页面，结果没了。

流式续流不是简单的"重新发送"。我们设计了一个ActiveStreamRegistry：

```
POST /v1/responses → 后台worker执行 → 事件写入replay buffer  
                                        ↓  
                               subscribers实时接收  
                                        ↓  
用户刷新 → GET /v1/responses/{id}?stream=true&starting_after=event_42  
                → subscribe → replay buffer中event_42之后的事件 → live queue
```

关键设计：

* 后台worker不因客户端断开而停止
* replay buffer保存所有事件，支持从任意断点续流
* 每个事件有sequence\_number，续流时精确到断点

**十、SDK vs App：边界必须清晰**

最初我用的是OpenAI官方的openai-agents SDK。很快发现五个限制：

| 问题 | 说明 |
| --- | --- |
| Query loop不可控 | Runner内部循环封闭，无法插入hook |
| Compaction策略固定 | 只有基础context window管理 |
| 状态管理薄弱 | 没有跨turn的query级别状态 |
| 权限模型简单 | 只有allow/deny/ask三态 |
| 与OpenAI API强绑定 | 很难支持其他提供商 |

我决定自研SDK。核心设计原则：SDK提供能力原语，App层做业务装配。

```
SDK Core（能力原语）          App Assembly（业务装配）  
├── Agent定义                 ├── LearnService  
├── QueryEngine               ├── ConversationStore  
├── Transport适配             ├── SessionService  
├── Compaction pipeline       ├── ResponsesService  
├── Hooks/Plugins接口         └── 具体业务逻辑  
├── Learn seam（接口）  
├── Handoff/Team  
└── FunctionTool
```

SDK不依赖FastAPI、不依赖SQLAlchemy、不关心你的transport面是什么。App层负责把这些原语装配成完整的业务流程。

迁移后，代码净减少12,146行，但功能反而更强了。

**十一、最终架构**

```
┌─────────────────────────────────────────────────────────┐  
│                    智能问数系统                           │  
│                                                         │  
│  ┌─────────────────────────────────────────────────┐   │  
│  │              SDK Core（能力原语）                 │   │  
│  │  QueryEngine Pipeline + QuerySessionState        │   │  
│  │  Compaction(6级) + Hooks/Plugins + Learn seam    │   │  
│  │  Handoff/Team + FunctionTool + Transport         │   │  
│  └─────────────────────────────────────────────────┘   │  
│                         ↕                               │  
│  ┌─────────────────────────────────────────────────┐   │  
│  │              App Assembly（业务装配）              │   │  
│  │  澄清引擎 + 状态管理 + 元数据层                   │   │  
│  │  LearnService + ConversationStore                │   │  
│  │  ResponsesService + SessionService               │   │  
│  │  多Agent协作 + 流式续流                           │   │  
│  └─────────────────────────────────────────────────┘   │  
│                         ↕                               │  
│  ┌─────────────────────────────────────────────────┐   │  
│  │              Transport面（FastAPI + SSE）          │   │  
│  │  POST /v1/responses + GET /v1/sessions           │   │  
│  │  ActiveStreamRegistry + 断点续流                  │   │  
│  └─────────────────────────────────────────────────┘   │  
└─────────────────────────────────────────────────────────┘
```

核心设计原则：

* QueryEngine是核心，不是LLM
* Pipeline架构，每个阶段独立可替换
* SDK提供原语，App做装配
* 状态有明确owner（QuerySessionState）
* Context Snapshot不污染历史
* Learn分布在pipeline各阶段，不是独立模块

**十二、写在最后**

领导说要智能问数的时候，我觉得这事不难。接个LLM，转个SQL，搞定。

三个月后我才明白：智能问数的核心不是LLM，是QueryEngine——一个有状态、有阶段、有hook的pipeline。LLM只是pipeline里的一个阶段（Transport），不是全部。

把所有事情都丢给LLM，结果就是上线第一天被运营问懵。把事情拆开，每个阶段做一件事，做清楚，才是正道。

作者丨数据豆的成长路

来源丨公众号：数据豆的成长路（ID：lushui5210A）

dbaplus社群欢迎广大技术人员投稿，投稿邮箱：editor@dbaplus.cn

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=837253b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FufWcjcomw8Zf2jiaBBH3vdgfP4A2rem5YEAHYH074dc4GibhojA5B3lLZrXLDRciaVnficveaHcAUCiaIPoDsTkAduA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=87de3f43&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkzMjYzNjkzNw%3D%3D%26mid%3D2247638573%26idx%3D1%26sn%3D6a5ab7d82ff6d469dfc99c12264fc808)
