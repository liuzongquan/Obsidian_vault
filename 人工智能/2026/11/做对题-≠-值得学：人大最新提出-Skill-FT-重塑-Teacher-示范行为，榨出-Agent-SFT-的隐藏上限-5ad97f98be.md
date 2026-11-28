---
title: "做对题 ≠ 值得学：人大最新提出 Skill-FT 重塑 Teacher 示范行为，榨出 Agent SFT 的隐藏上限"
source: "大模型智能"
category: "人工智能"
score: 80
published: "2026-11-29T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557850&idx=1&sn=d23a7a4de935d2156967f7e9f310af13"
tags: ["Skill-FT", "AutoMaster", "Agent后训练"]
---

# 做对题 ≠ 值得学：人大最新提出 Skill-FT 重塑 Teacher 示范行为，榨出 Agent SFT 的隐藏上限

人大团队提出 Skill-FT 微调范式并构建 AutoMaster 系统：在采样时为 Teacher 注入自然语言 Skill，重塑其示范行为，再据此训练 Student，使 Student 在不挂载 Skill 评测时显著超越 Vanilla SFT。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557850&idx=1&sn=d23a7a4de935d2156967f7e9f310af13)

## 内容

大模型智能 2026-11-29 00:00 吉林

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b5067c11&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FrjiclujBklTzsYQSxfGy6SNHeKhyece5BOI4ZnpUBXITdovQRDZDS7eUBw92NF0icRCbqNRmXZrWjFebMpFO4ibdPMEDu8wslBbiaCRh3TLVibDg%2F0%3Fwx_fmt%3Djpeg)

为什么明明用了很强的Teacher、筛出来的也全是做对题的轨迹，StudentSFT的涨点却经常很快见顶？

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8777727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHqWcR3NuRDHQTIHe0eLQUFrREnufEp22trTOia1ibgkxPcMbITbjZ5JtVUqTsy8QE0msuytdMvkUCIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

大模型智能｜分享

来源 | 青稞AI

简单分享一下我们近期在智能体后训练（Agent Post-Training）方向的一项新工作。这篇工作源于我们在做 Agent 蒸馏与微调时的一个朴素困惑：**为什么明明用了很强的 Teacher、筛出来的也全是做对题的轨迹，Student SFT的涨点却经常很快见顶？**

顺着这个问题往下挖，我们提出了一种轻量而直接的微调范式 —— **Skill-FT（Skill-Guided Fine-Tuning）**，并进一步构建了将这套流程全自动闭环化的后训练系统 **AutoMaster**。实验过程中我们也观察到了几个比较反直觉、对日常后训练实践很有启发的现象，在这里系统梳理出来，希望能抛砖引玉。

```
论文：AutoMaster: Autonomous Post-Training by Making the Same Model a Better Teacher  
链接：https://arxiv.org/pdf/2611.26510  
主页：https://aweai-team.github.io/AutoMaster/  
代码：https://github.com/RUCAIBox/AutoMaster  
模型：https://huggingface.co/collections/RUC-AIBOX/automaster
```

![Skill-FT 核心流程与关键结论总览](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3ef1e57&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkqA90yjYex4ZibdxYjcWl4jxic24btDkoKBqwicSQbFwcYsNSRzAt7gcNJZfLOXkKIRG0o2ibFhEM8TicI3UJFcibbwHicXFWAQBW7O2tPE3FkGaoM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D1)

Skill-FT 核心流程与关键结论总览

▲Skill-FT 核心思路一览：采样期在 Teacher System Prompt 中注入自然语言 Skill 重塑示范行为（含原本就能做对的题）；SFT 期保留 Skill 上下文助推行为内化；测试期零 Skill 评测，在完全相同的 Teacher 与数据量下大幅超越 Vanilla SFT。

***01***

**TL;DR**

如果用三句话概括本文最核心的发现与结论：

1、 **核心机制（Skill-FT）**：`Task Success` 只过滤了结果，没过滤过程。强模型在无引导采样（Unguided Rollout）下同样充满偷懒假设、重复盲猜和表面化验证。

**Skill-FT 利用强模型出色的 In-Context 指令遵循能力，在 Rollout 阶段向 Teacher 注入自然语言 Skill，主动压制坏习惯并激发稀缺的高价值验证行为（哪怕是 Teacher 原本就能做对的题）**，再用产出的高质量示范微调 Student，测试阶段则**完全不挂载任何生成 Skill**。

2、 **打破“Teacher 教无可教”的假象**：严格锁死同一个 Teacher（DeepSeek-V4-Pro-Preview）、同一个任务池、完全相同的 **512 条轨迹**与全量 SFT 配方，在 Terminal、Search、SWE 三大领域（Qwen3.5-4B / 9B）上全面超越基于成功轨迹的 Vanilla SFT **+1.42 ~ +8.99 pts**。

比如在 `Terminal-Bench 2.1 (9B)` 上，Vanilla SFT 仅从 Base 的 `25.47%` 微涨至 `26.59%`（看似已经饱和），而重塑示范行为后直接跃升至 **`35.58%`（+8.99 pts）**；即便 1:1 锁定题号与每题样本数做 **Task-Matched SFT**，依然全线高出 **+1.08 ~ +10.11 pts**。

3、 **一个反直觉的实践规律（Keep > Remove）**：既然评测时完全不给 Skill，SFT 训练时是不是该删掉输入里的 Skill（`Remove`）来消除训推 Prompt Mismatch？

恰恰相反——在固定同一批轨迹、**受监督输出 token 逐字一致**的控制实验下，**保留 Skill 指令（`Keep`）在全部 6 组设置中 100% 击败 `Remove`，平均高出 +2.15 ~ +4.01 pts**。显式保留规则的触发条件与因果锚点，反而能让小模型完成更好的**行为内化（Behavioral Internalization）**。

***02***

**动机：为什么 Rejection Sampling SFT 会过早撞上天花板？**

今天大家做垂直领域或通用 Agent 的冷启动后训练，最标准、最稳妥的起手式几乎都是 **Outcome-based Rejection Sampling SFT（下文简称 Vanilla SFT）**：拿一个强闭源或超大开源模型当 Teacher ，在任务池上并发 Rollout，用环境 Verifier 筛出 `Success == 1` 的轨迹，然后对小尺寸 Student 做 SFT。

这套范式隐含了一个默认假设：**只要最终结果通过了校验，这条轨迹所展示的推理与交互过程就是值得强化的正向监督信号。**

但在长程、多轮工具交互的 Agent 任务里，这个假设往往是不成立的。从分布视角来看，无引导 Teacher 的成功轨迹分布  存在两个结构性缺陷：

![为什么仅靠结果筛选的后训练会撞上天花板](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d21fc7c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkqA90yjYex7VEjkfiaHKofac3tDVZqmQialAE8icMPiaG3yPZTFibTqSxouoL5ftTjIdsAdEwuGDNqXib1nJr9alBg1KDTkhDfky7XIGLbXhNoRfg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D2)

为什么仅靠结果筛选的后训练会撞上天花板

▲轨迹分布视角下的痛点与破局：在“结果正确”的区域内，无引导采样的大部分概率质量集中在走捷径与表面验证上，真正严谨的求证行为极度稀疏；Skill-FT 通过自然语言 Skill 主动迁移 Teacher 的采样分布支撑集。

### 1. 正样本噪声：坏习惯在交叉熵损失下被等权重强化

强模型之所以强，恰恰在于它有时“走捷径”或“靠先验硬蒙”也能把题做对。看一个非常直观的例子（下图）：任务要求修复一个偶发死锁的并行流水线，在 30 秒内处理完 100 条记录。

![并发流水线修复任务对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ef329a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkqA90yjYex6SpAJo2TYGrksJk2gvn0uJAxqicrjIQELoJmJZPZEgHhjLNLgicBLVicAgxXEHeQuHKzmSjlA0V4OiaPaexhvU1qXNnXNpw7Udg8c%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D3)

并发流水线修复任务对比

▲同样通过 100 条记录验收：无引导 Teacher 只测默认 4 workers 就收工；Skill 引导下的 Teacher 会主动遍历 1、2、4、8 四种并发度排查死锁边界。

无引导 Teacher 修完代码后，只在默认的 `4 workers × 5 runs` 配置下跑通就直接提交了，Verifier 判定通过；但它根本没测单线程或高并发下的竞态条件。更普遍地，我们在横跨终端（Terminal）、搜索（Search）和软件工程（SWE）的成功轨迹里，观察到三类高频出现的“带病通关”模式：

![三大领域无引导与 Skill 引导下 Teacher 行为的真实对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=5bb681a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkqA90yjYex7tnhe0uOVl23YY5KmTeCrLzgMejNzkVfOh7xMHPyuauH9O6pufTRaMhbnsAjarKibXUtOPwtpv4vVTLRhSPP80DtA7rKsicg81c%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D4)

三大领域无引导与 Skill 引导下 Teacher 行为的真实对比

▲同一位 Teacher 在同一道题上的无引导轨迹（上）与 Skill 引导轨迹（下）对比。注意在 (a) 和 (b) 中，两条轨迹最终都拿到了 Pass / Correct！

* • **结论与证据脱节（Unsupported Assumptions，图a）**：修复二维泊松方程求解器时，误差刚过  阈值，无引导 Teacher 就在回复里宣称自己达到了“四阶收敛精度”；但独立加密网格一测，误差从  的  降到  的 ，实测收敛阶只有二阶（）。
* • **缺乏锚点的低效盲猜（Unproductive Repetition，图b）**：根据两条线索找一集 2017 年美剧，无引导 Teacher 不去检索演职员表交叉验证，而是反复拿未经证实的奖项名（“Preston Sturges Award”、“Frank Capra Award”）硬搜碰运气，最后虽然撞对了答案，但中间全是无效试探。
* • **诊断错位甚至“改歪代码迎合错测”（Flawed Diagnosis，图c）**：实现 UTF-16BE 升序 JSON 排序时，模型自己写自测用例时不小心写反了输入字符，看到断言失败不去查编码表，反而在主逻辑里加了个 `reverse=True` 把全局升序硬改成降序来迁就错误的自测（仅通过 32/38 测试）。

当我们对整条轨迹的 assistant tokens（包含思考链、工具调用和总结）统一计算自回归交叉熵损失时，**Student 并不知道哪些动作是解题功臣、哪些动作是侥幸没翻车的坏毛病——它会照单全收地把“虚报精度”、“盲目硬猜”和“改代码迁就错测”一起学进权重里。**

### 2. 支撑集饥饿（Support Starvation）：稀缺好行为靠“筛”是筛不出来的

有人可能会问：既然无引导轨迹良莠不齐，那我多采几倍轨迹，用 Judge 模型挑行为最好的那批（Trajectory Selection / Behavior Priming）行不行？

这只能解决一半问题。如果某种严谨行为（例如在数值任务中主动构造多尺度网格验证收敛阶、在代码修改前构造正反判别性输入定位边界）在 Teacher 的默认先验分布下出现概率极低，那么**哪怕把采样池扩大十倍，池子里依然几乎没有这类样本可供挑选**。

***03***

**Skill-FT：巧借 Teacher 的“上下文可塑性”重塑示范**

想清楚上面这两点后，**Skill-FT** 的设计就变得顺理成章了。

这里有一个非常有趣的不对称性（Asymmetry）：

* • Teacher 模型在**默认无提示**时往往有路径依赖和惰性，能省事就省事；
* • 但强底座模型通常具备极强的 **In-Context 指令遵循与行为可塑性**——只要在 System Prompt 里明确告诉它遇到某类情境时“该怎么求证、禁止走什么捷径”，同一个固定的 Teacher 立刻就能展现出教科书级的严谨推理与验证行为！

于是，Skill-FT 通过极其轻量的方式完成了“行为蒸馏”的三步闭环：

### 第 1 步：采样期行为重塑（Rollout Shaping）

我们定义一条自然语言技能（Skill），用于刻画跨任务复用的推理准则、验证规程或防踩坑边界。对于训练任务 ，我们将匹配的技能指令 （可以是一条或多条组合）直接拼接在 Teacher 的基础 System Prompt  之后，在真实交互环境中采样轨迹：

注意这里与以往用 Prompt 救回错题（如针对 Failure 样本做单题提示词优化）有一个本质区别：**Skill-FT 同样作用于 Teacher 原本就已经能做对（`Success -> Success`）的任务！**

如图 5(a) 所示，加入 `execute-numeric-decision` 技能后，同一个 Teacher 不再止步于误差过线，而是主动换用九点差分格式（Nine-point stencil），将误差压低三个数量级至  并实测确认 ；

在图 5(c) 中，加入契约检查技能后，Teacher 先核对首 UTF-16 编码单元（`05D3 < D83D < FB33`），修正了写错的自测输入并保住规范要求的升序逻辑，拿到 `38/38` 满分通过。

### 第 2 步：微调期保留上下文（Context-Preserving SFT）

筛选出高质量示范轨迹集合  后，我们对 Student 模型  执行标准的全参数 SFT（仅对 assistant 的 reasoning、tool calls 与 responses 计算交叉熵损失）。

关键细节在于：**每条轨迹在训练时完整保留引导 Teacher 时的原始 System Prompt**，让 Student 在看到 Teacher 示范动作的同时，也清楚看到背后的显式行为规则（原因我们在下一节详细剖析）。

### 第 3 步：测试期零提示泛化（Zero-Skill Evaluation）

到了下游基准测试阶段，Student 严格遵循各榜单官方默认评测协议，**只输入基础提示词  与任务 ，不挂载任何生成的 Skill**。这既避免了测试阶段塞入长篇技能库带来的上下文开销与技能路由冲突，也保证了所有涨点都实打实来自模型参数化内化后的能力。

### 什么样的 Skill 才能真正改变 Teacher 行为？

在实际做实验时我们发现，给大模型写“请仔细检查、认真思考、确保无误”这类鸡汤式口号几乎毫无作用——模型很擅长在思考链里敷衍一句 *“Let me double check...”* 然后把刚才错的逻辑原样复读一遍。

真正高杠杆的 Skill 往往具备三个要素：**明确的触发条件（When to apply） + 可执行的检验规程（How to check） + 针对常见投机行为的“反作弊禁令”（Anti-shortcut guardrails）**。举一个实验中真实奏效的搜索技能片段为例：

![真实生效的搜索锚点恢复技能节选](https://wechat2rss.bestblogs.dev/img-proxy/?k=1610f014&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkqA90yjYex6MGdcngRdibccy7EOPayP6vEfjx33gZW4X8MiaHsn6aq5pXJZOoWoDlOiaiaqju0JAiaOSVvSSuNHo4jfrAEK4I6kjWSUdwmzOcAxY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D5)

真实生效的搜索锚点恢复技能节选

▲真实用于引导搜

索轨迹的 `recover-search-anchor` 技能节选。

注意最后那句非常犀利的约束：

*“The actual query should implement that change; saying ‘try another approach’ while retaining the same unsupported restriction is not a pivot.”*  
（实际的搜索词必须真正落实这一改变；嘴上说着“换个思路试试”，查询里却依然保留着同一个未经证实的限制条件，这根本不叫转向。）

再比如在数值计算与代码修复类任务中，有效的 Skill 会明确要求：

* • *“Do not widen a required tolerance or replace a failing input with a passing one.”*（严禁擅自放宽规定的误差容忍度，或把报错的测试输入偷偷换成能跑通的输入。）
* • *“When an example contradicts a general rule, record the conflict, test a second discriminating input... do not invent a new global algorithm merely to fit that example.”*（当某个样例与通用规则冲突时，先测第二个判别性输入定位冲突，切勿为了迎合单个反例而凭空捏造一套全局算法。）

换句话说，**好 Skill 的本质是把人类研究员在 Debug 轨迹时看到的“模型惯用偷懒套路”显式封死，倒逼 Teacher 调动底层真正扎实的问题求解能力。**

***04***

**出人意料的发现：消除训推 Prompt Mismatch，为什么反而掉点？**

在推进 Skill-FT 的过程中，我们遇到了一个非常核心的方法论分歧——相信做过 Context Distillation（上下文蒸馏）或 System Prompt 蒸馏的朋友一定都纠结过这个问题：

**既然 Student 在测试阶段的 System Prompt 是不带任何 Skill 的 ，那我们在做 SFT 时，是不是应该把训练数据输入里的 Skill  删掉（只喂 ），从而消除训练与测试之间的 Prompt Mismatch？**

直觉上，删掉 （我们称为 **Remove**）有充分的理由：训练输入分布与测试输入分布完全一致，而且受监督的目标输出 （高质量的思考链、工具调用和最终答案）一个 token 都没少，模型似乎理应直接学会在没有提示的情况下输出同样优秀的轨迹。

为了严谨验证这一点，我们在 3 个领域 × 2 个模型尺寸（Qwen3.5-4B / 9B）共 **6 组设置**下做了严格的单变量控制对比：

* • **Keep（Skill-FT 默认做法）**：SFT 输入保留 ，监督目标为 ；
* • **Remove（消除 Mismatch 做法）**：SFT 输入仅保留 （删去 ），**使用完全相同的 512 条轨迹 、逐字相同的监督输出 token 以及完全一致的 SFT 超参**；
* • 两者在评测时**均不提供任何生成的 Skill**。

结果非常出人意料：

![SFT 阶段 Keep 与 Remove Skill 上下文的全面对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=b5271074&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkqA90yjYex7sUjSsvprYicbMB2tl70kcicAEWF1KrKjDwO2rharxz44Fj5kzDHGQ0syiaXacc3icjM4ic8QhTiblMpmvUcRPqBOkZxTq5drn0TeRI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D6)

SFT 阶段 Keep 与 Remove Skill 上下文的全面对比

▲在全部 6 组设置中，尽管测试阶段均无任何 Skill，训练阶段保留 Skill 指令（Keep）却 100% 一致击败了移除指令（Remove），平均提升达 +2.15 ~ +4.01 个百分点！

**不是互有胜负，而是 6 组实验 `Keep` 全胜！** 在 `Doc2Repo (4B)` 上高出 **+4.01 pts**，在 `Terminal-Bench 2.1 (9B)` 上高出 **+3.75 pts**，在 `BrowseComp (4B)` 上高出 **+3.60 pts**。也就是说，**人为去对齐训推提示词格式，反而显著削弱了同一批轨迹的学习价值。**

为什么会这样？我们回看 SFT 训练语料里的具体交互片段后，找到了两个非常清晰的机理（下图）：

![训练语料中 Teacher 显式调用 Skill 上下文的真实切片](https://wechat2rss.bestblogs.dev/img-proxy/?k=9b5290d3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FkqA90yjYex45RlefcRIycjzicZ30vXgia8Dbm4cyZGsvNkGTdtqd6waOhxla35rmREg8hwk6nQmaf9dgsCKgBJPyKlUVlEI71TSss2miaD82Ts%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D7)

训练语料中 Teacher 显式调用 Skill 上下文的真实切片

▲SFT 语料中的两个真实切片：(a) Teacher 依据条件规则区分“解释器调用”与“直接执行”；(b) Teacher 引用给定语法推导运算符结合律。

1、 **显式保留了行为的“适用边界（Conditions of Application）”**：

好的行为往往不是无条件执行的死动作，而是带前提条件的分支决策。例如在图 7(a) 中，脚本没有可执行权限（execute bit），但题目指定用 `python3 /app/process_data.py` 运行。

Skill 中给出了清晰的条件对偶：*直接调用时需补上执行权限；通过解释器调用时则保持原样，不改权限*。

如果选 `Remove` 把这段上下文抽走，小模型只看到“这次没改权限”，就不得不从有限样本里去硬猜背后的隐式条件边界；而 `Keep` 把「条件规则 + 当前任务情境  具体决策」完整暴露在注意力上下文中，大幅降低了条件规则的归纳难度。

2、 **保护了思考链中的“因果归因锚点”**：

受引导的 Teacher 在生成 Reasoning 时，经常会自然地显式指代规则，比如 *“Let me check the skill about this...”* 或 *“Actually, the skill says: `prefix := sign prefix | power`...”*（图 7b）。

如果强行从输入里抹掉 ，这段推理在自回归训练时就变成了“凭空捏造引用”的无源之水，破坏了输入指令与输出推理之间的因果一致性。

**给同行的实践 Insight 1**：在做基于 Rubric、SOP 或复杂 System Prompt 引导的轨迹蒸馏时，**不要为了追求形式上的“训推一致”而轻易剥离输入里的规则上下文**。只要测试任务本身具备触发同类情境的特征，训练期保留显式的条件—动作因果链，反而更有利于小模型完成真正的 **Behavioral Internalization（行为内化）**。

***05***

**严苛实验拆解：真的是“行为变好”带来的涨点吗？**

为了排除一切潜在的混淆因素（比如是不是采样数变多了、超参调过了、或者只是碰巧挑到了更简单的题），我们在实验设计上卡死了极其严格的 Apple-to-Apple 约束：

* • **同一固定 Teacher**：全程固定为 `DeepSeek-V4-Pro-Preview`（`high` 推理强度）；
* • **同一固定任务池**：每个领域从公开数据集随机采样并锁定 1,000 道训练题（Terminal 采自 `CalibForge`，Search 采自 `FORT-Searcher`，SWE 采自 `DeNovoSWE`）；
* • **同一数据预算与 SFT 配方**：所有对比方法一律固定微调 **512 条轨迹**、全参数训练 3 个 Epoch、最大序列长度 131K tokens、余弦退火学习率 ，在 `Terminal-Bench 2.1`、`BrowseComp (Lite-185)` 与仓库级代码生成基准 `Doc2Repo` 上做无 Skill 评测（每个 Checkpoint 独立跑 3 次取均值 ± 标准差）。

![主实验结果表](https://wechat2rss.bestblogs.dev/img-proxy/?k=7dd14f07&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkqA90yjYex6TPjIs1icEVtxkAibYEGRFhf9XyqCohibO1icKUicRLVFeKVHxM0Ke3kicFlUPxPfZQHWFPADQYDAiaRBq3IUd6V3w79NUbUNEMMTU3s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D8)

主实验结果表

▲Qwen3.5-4B 与 Qwen3.5-9B 在三大基准上的主实验结果对比。

从主实验表和消融分析中，有三个非常值得关注的实验现象：

### 现象 1：Vanilla SFT 的微弱涨幅，很容易误导我们低估 Teacher 的上限

看 `Terminal-Bench 2.1` 上的 9B 实验：`Qwen3.5-9B` 基座本身能拿到 `25.47%`；用 512 条 DeepSeek-V4 无引导成功轨迹做标准 Vanilla SFT 后，准确率只微弱爬升到 **`26.59%`（仅 +1.12 pts）**。

在日常研发里，看到 `+1.12` 这种结果，90% 的团队都会下结论：“9B 模型在 SFT 阶段已经吃饱了，或者这个 Teacher 在终端任务上教不出新东西了。”

但同样是这位 Teacher、同样从这 1,000 道题里产出的 512 条轨迹、同样跑 3 个 Epoch SFT，经过 Skill-FT 行为塑造与筛选后，准确率直接冲到了 **`35.58%`（比 Vanilla SFT 高出整整 +8.99 pts！）**。

而在 `BrowseComp (9B)` 和 `Doc2Repo (9B)` 上也分别取得了 **+4.68 pts**（达 `51.53%`）和 **+4.74 pts**（达 `40.79%`）的扎实提升（10,000 次配对 Bootstrap 检验显示 9B 模型在全部三个领域的 95% 置信区间下界均严格大于零）。

**给同行的实践 Insight 2**：当你发现 SFT 在成功轨迹上涨不动时，**先别急着判定 SFT 范式失效或盲目堆量**——去翻翻那些 `Pass` 轨迹里的验证与排障细节，往往还藏着近十个点的“示范质量红利”。

### 现象 2：正面检验“是不是只是挑对了题号？” —— Task-Matched SFT 对照

既然流程里既有 Skill 引导又有轨迹筛选，一个最犀利的审稿人式追问就是：**涨点会不会仅仅是因为挑出了更有训练价值的题目组合（Task IDs），而跟 Teacher 的行为变没变无关？**

为此我们专门构造了一个极其严苛的基线 —— **Task-Matched SFT**：把最终入选训练集的 512 条样本对应的 **Task ID 以及每道题的采样次数 1:1 完全锁死**，然后去拿同一个 Teacher 在**无引导状态**下跑这批题目的原始轨迹来训 Student。

先看这批 1:1 配对语料的底色（下图 Table A5）：

![配对训练轨迹的结果对比统计](https://wechat2rss.bestblogs.dev/img-proxy/?k=72a75f79&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkqA90yjYex5NL92CXibxtiawKwmR4Zqkh768yjVZicfxibmb8km3ibNvDPlOqZEvbQveYVU8BuKD6nGTpxsibicFaZ4vpuV5mcrROKBPu486v2SPf8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D9)

配对训练轨迹的结果对比统计

▲512 对配对训练轨迹的结果分布统计：在 Terminal 与 Search 的四套语料中，79.3%–91.2% 的样本对属于 `Both succeed`（无引导与引导轨迹均成功解题）！

可以看到，在 Terminal 和 Search 中，**高达 79.3% ~ 91.2% 的配对轨迹在无引导下同样是成功做对题的（`Both succeed`）**，在 SWE（Doc2Repo）中也有 **84.6% ~ 94.3%** 的配对轨迹得分持平！也就是说，单看结果标签，这两套教材题号一模一样、绝大多数题目也都做对了。

然而训出来的 Student 表现却截然不同（下图 Figure 4）：

![模块消融与 Task-Matched SFT 对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=da82317c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FkqA90yjYex4O9Diapub36icbjf2kkV1sg0YIZJibfukPfmic09XUVlrNibSjiaJDsrlibKTxzJUOibB08RNwdicVCj8XwVazYarR2uiadHIAAeRWCiaLIg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D10)

模块消融与 Task-Matched SFT 对比

▲模块消融（`w/o Skill Guidance`、`w/o Data Selection`）与 `Task-Matched SFT` 在全部 6 组设置下的对比。

即便题号与每题样本数完全对齐，完整方法依然在**全部 6 组设置下全面击败 `Task-Matched SFT`，平均高出 +1.08 ~ +10.11 pts**（其中 `Terminal-Bench 2.1` 上 4B 从 `17.98%` 提升至 `28.09%`，净赢 **+10.11 pts**；9B 从 `27.72%` 提升至 `35.58%`，净赢 **+7.86 pts**）。

这组对照干脆利落地证明了：**哪怕题目完全相同、结果全都正确，示范轨迹内部的推理与验证行为差异，依然会直接决定下游泛化表现。**

### 现象 3：“生成端引导”与“筛选端挑数据”在不同领域的有趣反转

同样从上图（Figure 4）的模块消融中，还能看到一个很有意思的领域差异：

* • 在 **`Terminal-Bench 2.1 (4B)`** 上，保留 Skill 引导但去掉主动筛选（`w/o Data Selection`, `20.22%`）优于去掉 Skill 只在无引导轨迹里挑样本（`w/o Skill Guidance`, `17.60%`），而只有两者结合才能冲上 **`28.09%`**。原因在于终端任务里多工况验证、独立收敛阶检验在无引导采样中**天然极度稀疏**，不靠 Skill 先把好行为“激发”出来，光靠筛选根本巧妇难为无米之炊。
* • 而在 **`BrowseComp (4B)`** 上顺序恰好反过来：无引导轨迹精筛（`45.77%`）优于随机子集上的 Skill 引导（`43.78%`），两者协同达到 **`46.13%`**。因为在搜索任务中，Teacher 的无引导采样本身存在较大的行为方差，已经零星包含了一批证据链干净的轨迹，此时 Selection 就能发挥很大威力，而 Skill 引导则进一步补齐顽固卡壳题目的短板。

**给同行的实践 Insight 3**：**Selection 利用的是 Teacher 已有的行为方差，而 Skill-FT 改变的是采样分布的支撑集边界。** 根据目标任务上 Teacher 默认先验的稀疏程度，将“生成端行为干预”与“筛选端样本优选”联合优化，才能通吃不同特性的领域。

***06***

**从算法到自动化闭环：用 AutoMaster 让 Agent 自己跑通 Skill-FT**

前面把 **Skill-FT** 的原理和实验规律讲清楚了，但落到实际操作层面，马上会面临一个非常现实的痛点：

一条长程 Agent 轨迹动辄几百轮交互、数万 tokens；面对上千道训练题，如果靠研究员肉眼去翻轨迹找坏习惯、手写 Skill、测有没有副作用、再挑出 512 条最优组合，人力成本极高且很难系统化迭代。

这正是我们设计 **AutoMaster** 的初衷：**既然 Skill 本身就是自然语言，轨迹与评测反馈也是文本与结构化信号，为什么不让一个高推理能力的 LLM Agent（实验中在 Codex 环境运行 `GPT-6 Astra`）自主接管整套 Skill-FT 的研发闭环？**

![AutoMaster 双层嵌套闭环总览](https://wechat2rss.bestblogs.dev/img-proxy/?k=891b186f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkqA90yjYex4f2Xqyguy1Om65LZPCk2HmoaMVicS4wDIt8Z305DN9UCMJbxqLFPJvooqxOepKC1PicIhhZpAGYQhoX6j1VeBaK8zWB8JiamuFJ0%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D11)

AutoMaster 双层嵌套闭环总览

▲AutoMaster 架构：通过内循环（行为诊断、Skill 设计、小规模 Pilot 验证与数据精筛）与外循环（固定起点 SFT 微调与无 Skill 评测归因）自主演进 Skill-FT 干预策略。

我们在 AutoMaster 中采用了非常清晰的\*\*内外双层嵌套循环（Two Nested Loops）\*\*设计：

### 1. 内循环（Inner Loop）：像严谨的研究员一样“先小试、再放量”

Agent 并不是拍脑袋写完一堆 Skill 就直接全量重采样，而是遵循五步闭环：

1、 **双向轨迹诊断**：首轮同时检查无引导 Teacher 与初始 Student 的轨迹（后续轮次还会重点检查上一轮 Student 的无 Skill 评测错题轨迹），定位高频坏习惯与稀缺有效行为；

2、 **定制与作用域分配**：为不同任务子集编写对应的自然语言 Skill 组合；

3、 **小规模试跑检验（Pilot Teacher Rollouts）**：先在少量样本上试跑，检查候选 Skill 是否真的激发出了目标行为、有没有引发过度防御或新 Bug，根据反馈打磨措辞与适用范围；

4、 **规模化采样（Batched Rollouts）**：只把通过 Pilot 验证的高潜力干预放大到更大批次；

5、 **结果 + 行为联合优选**：综合任务得分与观察到的行为模式精选 512 条轨迹（如果某些无引导轨迹本身行为已经足够好，也允许一并入选），构成当前轮训练集 。

### 2. 外循环（Outer Loop）与多轮探索动态

每轮内循环产出  后，外循环启动 SFT 并在无 Skill 条件下评测 Student。这里有一个很重要的训练细节：**每一轮都严格从同一个初始底座  重新微调**：

而不是接着上一轮的  连续微调——这样既避免了在 512 条小样本上反复叠训造成的分布漂移与过拟合，也让每一轮的评测涨跌都能干净地归因到数据集  和背后 Skill 的变化上。跨轮次的“进化记忆”则完整保存在全链路关联实验档案（Linked Experiment Records）中。

![五轮外循环自主探索性能曲线](https://wechat2rss.bestblogs.dev/img-proxy/?k=b2f093cf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FkqA90yjYex4b6GpwHsBAARGvwV7DLrpO9Xpc60Sehp5dasGI9OXFazcCPyYS34jpic4s2eFoiaicn4FxyzdWDaoC8kh7g5DStEY60wjYbFtDRk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D12)

五轮外循环自主探索性能曲线

▲五轮外循环自主实验的得分变化曲线（虚线为 Vanilla SFT 基线，实心点标记各设置下的最优轮次）。

从上图 5 轮自主实验的轨迹可以看到两个有意思的现象：

* • **持续探索的延迟收益**：全部 6 组设置的最优模型都诞生在第 2~4 轮，比第 1 轮进一步提升 **+2.16 ~ +4.87 pts**。例如在 `BrowseComp-9B` 上，前 3 轮均值一直停留在 `49%` 附近，直到第 4 轮 Agent 根据前期学生暴露的瓶颈重构干预方案后，一举突破至 **`51.53%`**。
* • **学生模型容量效应（Capacity Effect）**：对比两条曲线能明显看出，**`Qwen3.5-9B` 在全部 3 个领域、全部 5 个轮次中每一轮都稳超 Vanilla SFT**；而 `4B` 模型虽然峰值同样全面领先，但轮次间波动更大。这说明更大的学生模型容量能够更稳健地吸收和泛化多步结构化验证行为。

### 3. 支撑无人值守迭代的底层工程底座

为了不让分布式训练、沙箱工具执行和推理评测的工程胶水拖慢 Agent 的迭代节奏，我们在底层搭建了一套全自动基础设施（下图）：

![AutoMaster 底层工程基础设施](https://wechat2rss.bestblogs.dev/img-proxy/?k=28de294e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FkqA90yjYex5HQhMSZPpyPfeGbq9ia8EKxQiciamQs5neuO2z4JFibbicM9NVgbXXVCiaQUAXGx00VeKAcCAqVNwa2YkhJpgymaKu4cU2ljqSBWSbc%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D13)

AutoMaster 底层工程基础设施

▲基于 MCP 工具总线、并发 Docker 沙箱集群与共享存储 SGLang 推理集群的自动化训推架构。

主控 Agent 在独立容器中通过 **MCP（Model Context Protocol）** 接口读取数据、提交采样与 SFT 作业；采样与评测共用一套隔离并发的 **Docker 沙箱集群**运行各类命令行工具与验证器；

训练集群与推理评测集群共享底层存储——SFT 一落盘，Execution Controller 自动校验并调度 **SGLang Worker 原地零拷贝加载权重**开测，同时具备推理故障断点续测能力（无需重跑 SFT），并将每次评测的分数与轨迹自动回链到对应的训练样本与具体 Skill。

***07***

**总结与未来思考**

回过头看，**Skill-FT** 其实捅破了一层很薄但很关键的窗户纸：

过去我们做蒸馏和轨迹学习时，太容易把 Teacher 模型当成一个静态的“数据发生器”——它默认吐出什么分布，我们就只能在那个分布里按对错挑挑拣拣。但实际上，**同一个固定模型在默认采样下展现出的行为，远远低于它在恰当行为规范引导下所能示范的上限**。

用自然语言 Skill 在采样期把高价值的推理、核验与排障习惯“逼”出来，再在微调期保留完整的规则上下文帮小模型完成内化，是一条极高性价比的后训练提效路径。

顺着这个方向往下走，我们认为还有几个非常值得探索的开放问题：

### 1、 **Skill-Guided Agentic RL（用 Skill 打破在线 RL 的探索困局）**：

如果说 SFT 受困于无引导 Teacher 的低质量习惯，那么在线 RL 最头疼的就是长程稀疏奖励下的**探索冷启动**——如果某种严谨验证动作在初始策略下的采样概率接近于零，GRPO / PPO 跑再久也强化不出来。

将自然语言 Skill 作为在线 Rollout 阶段的 **Exploration Shaping** 手段，再逐步退火或自蒸馏内化到无提示策略中，有望把 Skill-FT 的思想无缝推广到 RL 阶段。

### 2. **从轨迹级静态注入到状态感知的动态干预**：

目前 Skill 是在任务开始前静态拼接到 System Prompt 中的；但如果能根据交互中间状态（例如检测到连续两次相似报错、或检索结果自相矛盾）在关键拐点动态按需注入局部微技能，干预粒度会更加精准。

### 3. **任务环境与教学技能的协同演化（Env–Skill Co-Evolution）**：

这次实验中我们严格锁死了 1,000 道静态任务池以保证公平对比；如果进一步打通可验证任务合成（如针对学生暴露的薄弱行为，同步合成专治该短板的对抗性训练环境与配对教学 Skill），自主后训练的天花板还会被进一步打开。

目前 AutoMaster 的完整代码、实验中自动生成的各领域真实 Skill 文件以及微调模型均已开源，非常欢迎对 Agent 后训练、数据合成与自主演进感兴趣的同行一起交流探讨！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=1fc3b534&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FMy1Gumia3SKLeW5YKmZRUj1DicOJWicDUhqMc122V9S8icg9o3WlJxW962Q63Qp26ickjDaDMCCvFZgCc5Gvt1DibBLA%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

技术交流群邀请函

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=69ed5d76&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FN5gGFPMEm3B6B4eKDcfNt5VFLvBOq8S7oicKicuouHJxltjKNXAiaZs9SYym7mgmx7gkBnKyD2eibkaRJYwoBHwKDw%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b97113d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FhMjlYNLvPyRpUl2m3A1sdiawdLBktzcYbRjdeeXvJtOWbehuJxMOEUK9zxqK8c0PkoxZAVxv4B7PicGMo6sC3OcQ%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e59b7456&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FxicQVVic8TfFvDuZ1oRzgNicaicaRIsA1tE7Csu27FgSnBGgnbZNKdMLVbIwayvdMTA1Is6V3kp0SK7EDGjznOibzeQ%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=01b283fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FjXQJ6b7CBHrElKOJQFLgmPueLyQHuj0fhBniceibRlmRJm4q6XXHKNiatgoScO8o8bZqQ3cdibLgZQ7mxskx53yYow%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

△长按添加小助手

扫描二维码添加小助手微信

请备注：姓名-学校/公司-研究方向-城市

（如：小夏-浙大-大模型-杭州）

即可申请加入深度学习/机器学习等技术交流群

```
—完—

```
```
为您推荐

《跨语言大模型》最新综述

深度学习领域，你心目中 idea 最惊艳的论文是哪篇？

思考丨到底什么叫算法工程师的落地能力？

Transformer模型有多少种变体？看看这篇全面综述

从SGD到NadaMax，十种优化算法原理及实现

各种注意力机制的PyTorch实现
```

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf71411f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHpgibYGWufsgY4qN3ia41wc4y66JM27UM3DG7ynWr2dr8QNNRv5GuCiaZdQpsvNDu1xtSpJ5oODSDcHg%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp)
```
```

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7c9feecd&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557850%26idx%3D1%26sn%3Dd23a7a4de935d2156967f7e9f310af13)
