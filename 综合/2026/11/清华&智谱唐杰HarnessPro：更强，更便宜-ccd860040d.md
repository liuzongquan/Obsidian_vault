---
title: "清华&智谱唐杰HarnessPro：更强，更便宜"
source: "PaperAgent"
category: "综合"
score: 82
published: "2026-11-02T11:20:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513256&idx=1&sn=10f6ace2a431374b983cff1eb758a5bc"
tags: ["HarnessPro", "唐杰", "递归进化"]
---

# 清华&智谱唐杰HarnessPro：更强，更便宜

清华与智谱提出HarnessPro，对Agent外围Harness递归进化，同时优化任务成功率与执行成本。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247513256&idx=1&sn=10f6ace2a431374b983cff1eb758a5bc)

## 内容

PaperAgent 2026-11-02 11:20 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c2c68c2d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBiaxZ0fGqd8WoqrvrdQ7GVxO31o6lBxbzs3FRPZeJTDERSj7mHrpEWo70WInHyquSjwp9nYJnRc3E5y5rszX8EsalwNk3xZ18M%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

当 **Agent** 的任务成功率遇到瓶颈，常见思路是增加**探索、推理与验证**。但每一次多走一步，都在消耗 **token、时间与预算**刚刚，清华&微软打通了AI交付最后1公里

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b1d24cdf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAGOMV1Lzm65EqSqOcnSmVdO0WrbicYDib5AckEone9FMtEywNuJNVaaZ6cHw86Bjwwngh48BJfBP7l5hibwjBwwBVu9EhROcx0aE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

**唐杰**署名的这篇清华&智谱最新**HarnessPro**关注的是一个更贴近部署的问题：能否让**Agent**外围运行**Harness**框架在**递归进化**中，同时提高成功率并降低成本。

*code以开源*![](https://wechat2rss.bestblogs.dev/img-proxy/?k=052af0f6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwDz5T4boMeVodAC7wsY9a35zmtIV5qp4xoJoHRQU4cTYGDQH4HWsDEeY3yVk6oQHq1Nlhoec8H1su9lsuvyuSIpiarIiaFps0UOY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## Agent 进化不能只看通过率

**Harness** 是模型与环境之间的运行层，覆盖指令、工具、技能、上下文、记忆、运行时钩子和验证策略。它决定了模型看见什么、能做什么，以及何时停止。

![https://openreview.net/pdf?id=eONq7FdiHa](https://wechat2rss.bestblogs.dev/img-proxy/?k=07ad8f81&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBs12TZSibNDADwwME4dXFQ9ibQN27dVygDf5jxFFJQ44EYNpTHuGVBlFRS4fM87jHguu3WiangfSic8IMjKFicqRdlhzgjKHY63MF8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

<https://openreview.net/pdf?id=eONq7FdiHa>

已有递归自改进方法往往用更多计算换取更高成功率。**HarnessPro** 则将目标改写为双优化：**通过率越高越好，单任务执行成本越低越好**。

![表1：不同自改进方法对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=3acc0724&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCoWW50buFaiadD3ANWep0alDUg2wQd3qwsbxkw1O9Azvr0lDwryEcTvJicA8Rbeem6iawEWe3eWE5t5ReTDJic3Czf0icW9WskqKn4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表1：不同自改进方法对比

AFlow 主要优化工作流，SkillMOO 面向技能，RHO 只追求任务表现；**HarnessPro** 则优化完整 Harness，并输出一组性能与成本各有侧重的 Pareto 解。

## 方法框架：诊断、改造、筛选形成闭环

**HarnessPro** 每轮进化都从一个候选 Harness 集合出发，在代表性训练任务上重复运行，收集轨迹、通过情况、token 用量、延迟和工具调用细节。

![HarnessPro整体流程](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1e20414&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCK9Ficm4IyIKnTc30CKGpBrnZicDSBBtbHaag7F04xXdQxnAVjniaG9telMMDKf9yOjntMkXH7h3GxfG2gWGPGKAcSBpBCicvjNto%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

HarnessPro整体流程

整个流程可拆成三步：

* **轨迹诊断**：分析器联合查看同一任务的多次运行，定位失败、无效探索和重复计算，并记录证据与影响。
* **计划与编辑**：规划器分别提出省成本、均衡、重性能三类方案；编辑器在独立工作区实现修改，并用 Git 留存版本。
* **评估与回流**：新候选与父代一起评测，优胜者进入下一轮，而非一次性生成最终方案。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f4d7976&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwB1KCt0I5ojVg7DmawK5e17eibPibmYklMRKHY0ozLAETLQSxEJib1DSERfJ3xgj7adj5Tzic7VrQYk5ic0vDwJzanU5IBwaaogRIv4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

这里优化的不是模型参数，而是模型外部的执行策略。

## 无标签评测：让生成测试代替主观偏好

进化阶段无法使用官方测试和标准答案。**RHO** 依赖大模型直接比较轨迹，但发现，这类评判容易把有缺陷的实现误判为成功。

HarnessPro 因此引入测试合成器，根据任务描述和初始轨迹生成固定测试，后续所有候选都接受同一套检查。

![图2：大模型直接评判与生成测试的对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=46c82373&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDZQfx6Uoicl4oMK5BICnvs7f8HDdRW2ibgln0YdERDjOJCG1zC0rCyyibdthFn5DUacjgEL9nYoB0uzrNicNdzC1MnQwnTorZiaqgg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图2：大模型直接评判与生成测试的对比

失败召回率由 **41.7**% 提升至 **83.3**%。这并不意味着生成测试完全可靠，但它比直接让模型下结论更能暴露失败。

筛选时，系统先淘汰低于初始通过率底线或被 **Pareto** 支配的候选，再按性能与成本的归一化加权距离，选出三种工作点：

* **Lite**：预算优先。
* **Medium**：性能与成本均衡。
* **Heavy**：任务表现优先。

![图3：递归更新与三档筛选](https://wechat2rss.bestblogs.dev/img-proxy/?k=abe8b90b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBCjZjUc2Xmib6Na1zXhU0bRDkViawWibRlSPyIY0EZMkumPWnou2LEmOVLukoIPE7TdSQLVC7aib6Z7avyDHsPsaLaFV4Zogwe8HQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图3：递归更新与三档筛选

## 主实验：更强与更便宜可以同时发生

实验覆盖 Terminal-Bench 2、SWE-Bench Pro 和 ProgramBench，分别考察终端操作、仓库级问题修复与程序重建，并使用 **GPT-5.5** 搭配 **Codex**、**GLM-5.2** 搭配 **Claude Code**两组底座。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b010031e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCxmg6jgdkEY9yTkElf0skK8RJia1JfHua61eEOX7QibWY9SHGcUaYIuM4MReDFSkPMnIRZ0Niaeiabp00gL8cZZmyFrFibgnGBGaXk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

在 GPT-5.5 与 Codex 设置下，**Heavy** 相对 RHO 平均提高**2.0** 个百分点通过率，同时平均降低 **26.1**% 单任务成本。

两个更直观的结果是：

* Terminal-Bench 2 上，**Heavy** 通过率为 80.8%，高于 RHO 的 76.3%；成本从 1.09 美元降至 0.72 美元。
* SWE-Bench Pro 上，**Medium** 通过率仅比 RHO 低 1.0 个百分点，成本却从 2.68 美元降至 1.26 美元，减少 53.0%。

Lite 也在三项基准上超过 Vanilla，且更便宜。GLM-5.2 的实验呈现相近趋势，说明收益并非只属于单一模型组合。

## 多轮进化：学会把计算花在刀刃上

Figure 4 展示了逐轮推进的 Pareto 前沿，而不是只比较最终分数。

![图4：多轮进化动态](https://wechat2rss.bestblogs.dev/img-proxy/?k=3771f0af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwB7tvxHBQhIic589TXcSoTeBTZibcSSxz3D3N8VVehQlp8h1xUc8OLrxS7UJqUjAiaBDDOY2JPNP4xHD3ahTbulOsyCbNaS4rBz64%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

图4：多轮进化动态

**Terminal-Bench 2** 的 Heavy 从第 1 轮到第 3 轮，通过率由 74.6% 升至 80.8%，成本由 0.91 美元降至 0.72 美元。**SWE-Bench Pro** 的 Medium 则先在第 2 轮提高通过率但增加成本，到第 3 轮才实现两项指标同步改善。

**HarnessPro** 并非简单地压低推理强度，而是学会按任务分配资源。

* 根据任务描述选择推理等级和工具预算。
* 用运行时钩子提醒模型减少重复检查，并逐步收敛。
* 压缩冗长工具输出，精简重复指令，保留必要验证。

因此，节省来自减少浪费，而不是少做必需工作。

## 消融与评价：真正有效的是协同机制

拿掉**测试合成器**后，通过率在不同设置下下降 3.4 至 10.0 个百分点；拿掉**规划器**也会普遍损害性能或成本。

![表3：消融实验结果](https://wechat2rss.bestblogs.dev/img-proxy/?k=523ed523&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAEzx7MpYeOaHlzI10CLYeZ7Cj5zibMGa4NlZibI7pDW0MADq4NUdviameY5eibwAj5uOPzRQ6FD7w17Sfic9woRzUKicLfRfBbORQjg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

表3：消融实验结果

只把动态路由或预算钩子移植给 RHO，也无法完整复现收益。统一使用低推理强度虽然省钱，却显著伤害通过率。这说明关键不是某个技巧，而是诊断、规划、测试与多轮筛选的协同。

## 最后

**HarnessPro** 的价值不只是跑出更高分数，而是把 Agent 自改进的目标从无限追加计算，转向学习如何分配计算。对需要规模化落地的 **Agent** 系统，这种成本感知进化更具实际意义。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3a6d7024&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAenMibfbMCLbkkqEvwE3VXbg6Bwj6HL85Wb5eoicZZibpqyGGwNQJzC6gMuSsrgBtlcQ8z5OoGprEhA8ibQIlaZ2MKLK7kCaoToE8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

```
HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-Offs  
https://arxiv.org/pdf/2610.26770  
https://github.com/pzs19/HarnessPro
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=2c08f43f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247513256%26idx%3D1%26sn%3D10f6ace2a431374b983cff1eb758a5bc)
