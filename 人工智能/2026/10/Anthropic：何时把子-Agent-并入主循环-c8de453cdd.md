---
title: "Anthropic：何时把子 Agent 并入主循环"
source: "AINLP"
category: "人工智能"
score: 82
published: "2026-10-25T18:38:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650455751&idx=1&sn=2705e0a8c6aac8f8aa40969d6cdb49b4"
tags: ["Anthropic", "子Agent", "Agent架构"]
---

# Anthropic：何时把子 Agent 并入主循环

Anthropic应用AI团队称，许多企业把路由、规划类子Agent并回主循环后，质量提升且成本与延迟下降。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5ODkzMzMwMQ==&mid=2650455751&idx=1&sn=2705e0a8c6aac8f8aa40969d6cdb49b4)

## 内容

Diane 2026-10-25 18:38 江苏

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0a913d2b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FQsOstc0fpvkvvN0JlCDfNmar9K6ibrKdlI53QjiazrzpI7GdB5tpgyjGZucWiaMPcrZUM8PrlZUfbjXicEEU1eaP6TVXqjHmEFFGcnX63cRmk10%2F0%3Fwx_fmt%3Djpeg)

有些分工已经没必要了

Anthropic 应用 AI 团队在企业实践中发现，有些子 Agent 并回主循环后，效果反而更好。这篇由 Diane Sarkis 撰写的文章，讨论哪些分工值得保留，以及如何逐步迁移。以下为全文翻译。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=21e641b8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlHwrw9Hu7s6Ut2scGoh2gkpWHnKbWyoCFibiafX8SktH9CHwMlzqjfUwY3RwrSv2ge5EyfA8zXhnEFXAYOWUmjJ9f6GkH7uq4fg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在 Claude Platform 上构建 Agent 时，少用一些子 Agent，改为按需逐步加载上下文和工具，可能在提升质量的同时降低成本和延迟。下面介绍何时值得迁移，以及具体怎么做。

如果你在 Claude Platform 上构建的 Agent 包含多个子 Agent，可以用我们的迁移工具包，看看哪些适合并回主 Agent 循环。它提供一套引导式工作流，帮助你识别现有模式、评估替代方案，并验证哪种做法最好。工具包还附带一个演示，你可以先在模拟系统上试用，再用于自己的 Agent。

子 Agent 是 Agent 设计中的核心组成部分。它们拥有各自的上下文窗口、工具和指令，由一个协调者统一调度。在验证、并行工作和模块化权限管理方面，子 Agent 很有效。我们用 Claude Platform 构建的许多 Agent 也采用了它们，例如我们的多 Agent 研究系统。

不过，应用 AI 团队最近在企业部署中发现了一类共同情况：将负责路由、规划以及特定领域的子 Agent 并入主 Agent 循环后，系统反而受益。在我们对多个企业部署的比较中，配备技能（skills）的单 Agent，在质量上经常同时超过“一个提示词包办所有事”和子 Agent 两种设计，而且每项任务的成本和延迟往往也更低。

例如，一家公司发现，面向客户的 Agent 内部有十几个专门的子 Agent，结果很难维持统一、符合品牌风格的体验，还增加了延迟，损害了用户体验。

我们也经常看到一些 Agent 设计方案沿着熟悉的路线不断加码：先有意图分类器，再有固定的多步推理流水线、用户分群、独立的推荐分支，最后在上面再加一层多 Agent 编排器。

在这些情况下，我们给出的反馈往往是：这套结构的大部分工作，模型已经不需要外部替它做了。一条清晰的系统提示词、4—5 个轻量数据工具，再加上严格的输出约束，就能覆盖大部分需求。

![多层编排与单 Agent 循环对比（原文动图静帧）](https://wechat2rss.bestblogs.dev/img-proxy/?k=6eae365c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvlNkmibWUkcPBJx4tBCLnVFyP1Giak8tfoucakMQYZl6s4SJQ1BDnKmhmiaYeGaDpNCCEZBpxibEuPJdE607rexo3yTU1D4lnyb9DQ%2F640%3Ffrom%3Dappmsg)

多层编排与单 Agent 循环对比（原文动图静帧）

需要说明的是，子 Agent 仍然有用武之地，包括前沿研究。以下情况适合使用它们：

* 单 Agent 循环因上下文膨胀而出现可测量的性能下降；或者
* 多项任务需要并行处理，每项任务使用独立的新上下文窗口，完成后即可丢弃；或者
* 单 Agent 难以选对工具，或者系统提示词中存在相互冲突的指令。

但我们太常看到企业给每个团队或每类问题都配一个子 Agent，最后 Agent 架构变成了组织架构图的翻版——康威定律又一次应验了。

本文结合我们在大型组织中构建 Agent 的实践，介绍何时应该考虑把子 Agent 并回主 Agent 循环。

## 大型组织构建 Agent 时常见的问题

企业通常希望构建一个 Agent，把多种产品和能力整合到统一的客户界面中。

这些能力往往分别由不同团队负责，因此企业最初会让各个团队分别构建自己的 Agent，再由中央平台团队在上面搭建编排器。这可以形成不同结构，包括“编排器—子 Agent”，或由一个 Agent 调用以 MCP 工具形式暴露的其他专用 Agent。

这看起来是最简单的方案，却会立刻在以下方面引入复杂性：

* **上下文管理：**

  你必须决定 Agent 之间交换哪些上下文，而信息在来回传递中经常丢失细节。
* **子 Agent 泛滥：**

  每个团队都发布自己的子 Agent，企业最后积累了数百个能力重叠的子 Agent，既没有统一执行的标准，也没有明确的总负责人。
* **东拼西凑的提示词：**

  每个团队都往系统提示词里添一句，最后规则互相冲突，表达风格也不统一。
* **未经审核且过度局部化的评测：**

  每个团队都添加自己的评测，过度围绕各自的子任务优化。没有人负责或维护整套评测，管理层却依据这些被稀释、过度局部化的分数作决策。
* **延迟：**

  多 Agent 架构的复杂性会增加延迟。一位客户将自己的多 Agent 运行框架（harness）与单 Agent 循环进行比较，发现后者的运行速度大约快了一倍。

## 使用渐进式加载的 Agent 循环

上面介绍的“编排器—子 Agent”设计，是协调不同团队所构建的专用 Agent 的一种合理方式。但更有效的做法往往是：通过技能按需逐步加载上下文，通过工具搜索按需逐步加载工具。这就是渐进式披露（progressive disclosure）。换句话说，Agent 先看到技能和工具的简短描述，只有需要时才完整加载。

这种做法可能更合适，主要有三个原因：

* **共享上下文能带来更好的回答：**

  对于长时间运行的 Agent，我们希望多个不同任务的上下文留在主上下文窗口中。一个看过前面每一步结果的 Agent，能够把这些结果联系起来，相比仅接收各个子 Agent 返回的摘要，产出更丰富、洞察也更好。这还意味着更少的上下文窗口，以及更少的有损交接。
* **渐进式加载可以防止上下文膨胀：**

  团队可以借此构建能完成多种任务的单 Agent，而不必一开始就把全部上下文塞进一条很长的系统提示词里。这消除了过去团队把工作拆给多个子 Agent 的主要原因。事实上，对于能力更强的模型，我们已将 Claude Code 的系统提示词缩减了 80% 以上，其中就包括改用渐进式加载技能和工具所省下的部分。
* **模型能力更强了：**

  从 Opus 4.5 开始，模型在单个循环中能处理的事情，就已经远超大多数团队的预期。Opus 5.5 和 Fable 5.1 的思考模式无法关闭；近期模型也越来越会在工作过程中说明进展、检查自己的工作，这使运行框架中的一些环节变得多余。每一代新模型，都让你可以把更多决策从运行框架交给模型自身。更简单的循环也更容易迁移到下一代模型。在我们协助客户完成的迁移中，僵硬的多 Agent 结构往往正是阻碍新模型承担更多工作的原因。

单 Agent 循环的设计仍需要严谨管理：精心维护系统提示词，让技能和工具描述能够在正确时机触发，并有意识地处理上下文窗口、记忆和笔记。后文会进一步讨论迁移和设计时的具体考虑。

应由一个中央团队负责端到端质量和系统提示词，在每个新工具、新评测上线前进行审核。保持这个中央团队的规模精简，有助于快速迭代，也能降低大型组织中的协调成本。

如果选择多 Agent 路线，先从可能满足需求的最简单模式入手，例如“生成器—验证器”“编排器—子 Agent”等。按照上下文划分工作，才能有效确定边界：交给每个子 Agent 一项很少依赖系统其他部分的工作，再让它返回简洁的结果。独立的研究路径、接口清晰的独立组件、黑盒验证，都是合适的候选。如果按问题类型拆分 Agent，它们就会陷入“传话游戏”：信息反复转交，每次交接都损失一些保真度。

![按问题类型拆分与按上下文拆分的区别](https://wechat2rss.bestblogs.dev/img-proxy/?k=68eb64ea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FQsOstc0fpvnaNuECH2CGegbg89fYJJL76POMY1qNmoa2roiaRYmu4Pia7cvld1sFciby8jIBgIrTKBN4ljiaEqEF2Zc3b6QPAwnwzFT0Iz1nZKE%2F640%3Ffrom%3Dappmsg)

按问题类型拆分与按上下文拆分的区别

## 如何将子 Agent 并入主 Agent 循环

许多团队已经在线上运行一个编排器和一组专用 Agent。我们建议逐步向以下单循环设计演进：

* 一个模型、一个上下文窗口，运行开放式工具循环。轮次和成本预算、写入门禁等限制，由运行框架设置。
* 每一轮，模型输出一批工具调用。运行框架并行执行这些调用，将原始结果返回给同一个模型，再由模型决定下一步：继续调用一批工具、向用户提问，或者给出回答。
* 模型给出回答或达到预算上限时，循环结束。回答之后，可以选择再执行目标检查或验证器检查。
* 模型在第一轮把计划写入上下文，之后随结果到来不断修订。这是相较于“编排器加专用 Agent”最主要的变化：制定计划和执行计划的是同一个模型，因此它可以在一轮之内调整计划。
* 上下文仍会加载，但由 Agent 自己管理：

  - 不再需要额外的代码步骤，按照规则目录重写计划，因为每一步都由模型自己决定。

  - 执行顺序和领域流程放入技能。

  - 硬性限制，例如校验和审批门禁，以及对话过程中出现的其他操作，例如记忆查询，放入工具。

  - 对于成本低、几乎总是相关的信息，例如实体解析，仍可以用代码加载；构造载荷、解析流式输出、从澄清环节恢复等机械性工作，也可以在循环调用的工具内部用代码处理。

许多团队最终希望得到一个理解用户高层目标、能够代表用户行动的 Agent。单循环设计也有助于实现这一点，因为它把 Agent 已经了解到的内容保留在同一份上下文中。

下面介绍团队如何分阶段从多 Agent 系统迁移到单 Agent 循环，以及在这一过程中，多个团队如何继续共同建设这个 Agent。

### 围绕任务完成情况做评测

第一步是建立一套评测，帮助你判断是否应该把某个子 Agent 并入主 Agent 循环。我们见过有效的评测结构是：由中央团队维护一套共享的端到端评测，各技能的负责团队则随技能交付较小的评测集。起步时，即使只有 10 个黄金样例也足够。

按评分标准评价 Agent 的最终回复，是跟踪回答质量的一个良好起点。仍在使用编排器时，还应跟踪路由准确率，也就是它有没有选对相应的子 Agent。子 Agent 并入之后，则改为检查 Agent 是否加载了正确的技能，或调用了正确的工具。随着时间推移，逐步完善围绕任务完成情况的评测很有帮助，因为在比较架构时，这才是最重要的。

如果内部系统难以回放、用户交互难以模拟，这件事可能很复杂。我们内部采用过一种有效做法：记录重要事件的时间戳，便于之后回放，进行有针对性的评测。

### 逐步减少子 Agent

向单 Agent 循环演进，意味着把子 Agent 转化为工具和技能。可以通过合并领域子 Agent、把它们作为工具调用，或直接用技能和工具替代它们来实现。

![合并子 Agent 的三种方式（原文动图静帧）](https://wechat2rss.bestblogs.dev/img-proxy/?k=f42a172b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FQsOstc0fpvndicOSYSliciamwVTA9IOmw3JfJm9LRt9XuiawetG0Wywu9ZGqxgk3icZvGbPq0OOcwGkCsGiclu2EqDr4KdwNMUBMiaaialAneZNv6fo%2F640%3Ffrom%3Dappmsg)

合并子 Agent 的三种方式（原文动图静帧）

### 合并领域 Agent

第一次合并之前，先建立一套小规模端到端评测。随后按共享上下文进行合并，从使用最频繁的子 Agent 开始。

优先合并那些前后依赖彼此输出、处理相同数据，或者经常一起被调用的专用 Agent。比如，生产流量中有相当一部分总是先调用一个专用 Agent，再调用另一个，那么这就是一对紧密耦合的 Agent，可以考虑将它们合并成一个领域 Agent。

### 把子 Agent 作为工具调用

如果符合前面提到的三种情况之一，需要保留子 Agent，让主 Agent 以工具的方式调用它们会很有效，这样主 Agent 可以继续负责与用户对话。

我们只在子 Agent 必须直接与用户交流时，才建议进行完整交接，让它接管对话。其他工作都可以在主循环中由技能加工具来完成。

这样，你就可以为子 Agent 定义共享的响应格式，让主 Agent 根据真实数据核验结论，同时压缩最终综合步骤所需的输入。这是不错的第一步，因为不需要重写子 Agent。在决定是否将子 Agent 并入主 Agent 之前，你也能先获得一份任务完成评测的基线。

不过，仍会存在一些问题：

* 每个专用 Agent 仍有自己的提示词、上下文、负责团队和评测。
* 每次调用返回的仍是有损摘要。
* 每次调用仍然嵌套着一个模型循环，会增加延迟。

### 通过技能和工具将子 Agent 并入主 Agent

逐个将子 Agent 并入主 Agent：把各自的提示词变成技能，把 API 调用变成 MCP 工具。比较保留和移除该子 Agent 时的评测表现，再决定留下哪一种。

比较时，不要只看最终分数，还要看哪些任务的结果发生了变化。我们在一个客服 Agent 样例上做过测试：把一个子 Agent 合并到另一个之后，延迟降低了，但原先能通过的一条流程却出了问题。主 Agent 拿着订单查询工具就自行作答，没有向负责物流的专用 Agent 询问送达日期。

每次修改之前，都要确保评测覆盖生产环境中所有会共同运行的 Agent 调用链，以及 Agent 绝不能违反的每一条规则。每项任务还要多跑几次，因为上面这个问题在两次运行中只出现了一次。

## 多个团队如何共同建设一个 Agent

领域推理所需的内容，可以从知识库、技能和 MCP 工具中获取。各团队可以把负责对象从 Agent 转向技能和工具，由一个精简的中央团队继续负责系统提示词和端到端质量，包括在新技能、工具和评测上线前进行审核。

### MCP 工具

当 Agent 需要执行动作、读取系统中的实时数据，或返回固定格式的结果时，工具很合适。在迁移过程中，也可以通过工具继续调用子 Agent。我们建议按用户意图组织工具，而不是每个 API 都对应一个工具，因为当系统提示词中的工具定义超过 30—50 个时，工具选择能力往往会下降。

使用支持延迟加载的工具搜索，减少硬性前置条件，并把确实需要的条件放到工具内部。例如，Y 需要 X 的输出，那么 Y 工具就检查该输出是否存在，并返回模型可以据此行动的指令。用户权限也按同样方式处理：每个工具检查调用用户可以查看或执行什么，不允许时就返回模型能读懂的明确拒绝信息。这样，一个循环就能服务不同权限的用户，不必为每个权限级别单独设一个 Agent。

### 技能

当 Agent 需要了解某个团队如何工作时，技能很合适，例如过去写在专用子 Agent 提示词中的步骤、规则和判断依据。

随着技能库不断扩大，我们的做法是把维护工作交还给编写技能的人。Claude 可以承担其中的繁重工作，例如借助能够构建、测试和精简其他技能的技能。

为避免技能泛滥，可以让各团队的直接负责人（DRI）负责自己的技能，确保它们设计良好、彼此有明确区别，并附带适当的评测。

* `/skill-creator`

   可以帮助你从一开始就编写结构良好的新技能，也能审查现有技能，对它们进行精简、去重和重组。
* `/skill-doctor`

   可以帮助你了解技能库中每个技能的开销和实际使用频率，并删除无用的负担。

### 知识库

对于 Agent 只是偶尔才需要的参考材料，知识库很合适。事实和参考资料，例如政策、指标定义、产品规格，可以放在模型调用的搜索或查询工具后面，也可以作为技能内部的参考文件提供。避免由代码检索这些上下文，再把它们粘贴进提示词。

## 加快这项工作的工具

我们最近发布了一组 Claude API 技能，能够帮助完成上面提到的大部分工作。迁移工具包将这些技能串成一套引导式工作流，用于评估多 Agent 系统并将其迁移到单 Agent 循环。它包含一个演示，你可以先试用，再用于真实系统：

* `/claude-api build-eval`

  帮助中央团队建立第一套端到端评测，或者帮助各团队为自己的技能配备小型评测。
* `/claude-api prompt-audit`

  标出提示词、技能和工具描述中为旧模型编写的指令，并以差分形式提出修改建议。你可以用它检查系统提示词，找出那些为早期模型添加、现在却让 Agent 变慢或僵化的规则。各团队的直接负责人也可以用它检查自己的技能和工具描述。
* `/claude-api hillclimb`

  针对已有评测，迭代改进应用。它可用于“并入还是保留”的比较：将一个子 Agent 转化为技能和工具后，让它迭代优化技能与工具描述，看看并入后的版本能否达到或超过原来的子 Agent 的表现。它也能用于优化系统提示词。
* `/claude-api cost-optimize`

  分析调用的开销分布，逐项提出节省方案，例如提示词缓存、裁去不必要的输入和输出 token、调整推理力度和模型选择。每次只改一项，有助于降低既定设计的成本和延迟。

随着模型演进，我们对于如何用好它们的认识，以及最佳实践建议，也会不断变化。因此，任何一种具体架构都没有它背后的原则重要：先测量，每次只改一件事，保留经得起检验的做法。

这里讨论的正是这样一种情况。模型越来越强，Agent 的运行时间越来越长，你可以把更多子 Agent 转化为技能和工具。但不必一步完成：先建立一套小型端到端评测，再并入一个子 Agent；只有并入后的版本得分更差时，才继续将它保留为子 Agent，然后重复这个过程。

## 参考链接

* 原文：<https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop>
* 迁移工具包：<https://github.com/anthropics/single-agent-loop-kit>
* 多 Agent 协调模式：<https://claude.com/resources/articles/multi-agent-coordination-patterns>
* 多 Agent 研究系统：<https://www.anthropic.com/engineering/multi-agent-research-system>
* 企业 Agent 架构比较：<https://claude.com/resources/articles/the-anatomy-of-effective-commerce-agents>
* 用技能构建 Agent：<https://claude.com/resources/articles/building-agents-with-skills-equipping-agents-for-specialized-work>
* 合并专用 Agent：<https://claude.com/resources/articles/building-multi-agent-systems-when-and-how-to-use-them>
* Claude 5 代模型的上下文工程：<https://claude.dev/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models/>
* 任务预算：<https://platform.claude.com/docs/en/build-with-claude/task-budgets>
* 工具搜索：<https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool>
* 像 Agent 一样观察：<https://claude.com/resources/articles/seeing-like-an-agent>
* Claude Code 命令：<https://code.claude.com/docs/en/commands>

[阅读原文](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b674cafa&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5ODkzMzMwMQ%3D%3D%26mid%3D2650455751%26idx%3D1%26sn%3D2705e0a8c6aac8f8aa40969d6cdb49b4)
