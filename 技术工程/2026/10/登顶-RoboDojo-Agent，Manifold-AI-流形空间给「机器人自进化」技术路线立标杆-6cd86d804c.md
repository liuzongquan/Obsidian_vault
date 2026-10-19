---
title: "登顶 RoboDojo-Agent，Manifold AI 流形空间给「机器人自进化」技术路线立标杆"
source: "AI科技评论"
category: "技术工程"
score: 80
published: "2026-10-19T12:45:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247747279&idx=1&sn=493f1d1bc13d8276d98f419ab70b2999"
tags: ["WorldScape R²SI", "RoboDojo", "机器人自进化"]
---

# 登顶 RoboDojo-Agent，Manifold AI 流形空间给「机器人自进化」技术路线立标杆

Manifold AI流形空间WorldScape R²SI登顶RoboDojo-Agent榜，宏观进度分46.58。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247747279&idx=1&sn=493f1d1bc13d8276d98f419ab70b2999)

## 内容

原创 幸丽娟 2026-10-19 12:45 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca0b7566&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafNE7o06Xo0ibvq29OGFibgrq6oC23xMIiaSt3iayayVVibQKeS8Xsn3Id8c5PkoKpS1kMotSNSuKcSWs5EsAcmaiaFbhpicP7JiaqcMglc%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=085541ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafN4t5JcPicLmxeHqRTyhucGCgU7wdEynGkfibyt5rgnsNzmevEFjlhhn6cpXia19Ddy50EnHlhrRTjaeSaraxJbH6hV6zcpkhQNQ0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

GPT-6 Astra 才拿了28.97分，而 WorldScape R²SI 把分拉到 46.58！

    作者丨幸丽娟

    编辑丨岑   峰

****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=404aa831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcNFA8C0uVPuQzlZAjS66ZEYbDkdc0DAaC7AvbxPrUmFpdQ5eozPic4tSVCN0YvwfgRX5AIqSHKx8mic2s2a0DjoQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)****

一把尺子，三个积木，任务是用尺子把积木对齐。

机器人做完了，但在 RoboDojo 的记分规则里，它没拿到分。

原因不在结果，在过程：这项任务给的预算是 200 个原生动作步，它用了 215.1 步。超支，在记分表上和没做成算同一件事。

然后它做了一件机器人此前无法做到的事：回看自己的失败轨迹，改。

改用张开的夹爪推动尺子；把"接近"和"调整姿态"原本分开的两步合并成一个动作；减少细小的试探动作；在旋转手腕之前先把夹爪抬高。

改完，它在同样的 8 种布局上重新考了一次。8 次全部在预算内完成，平均步数从 215.1 降到 140.4。

中间没有换模型，没有重新训练，也没有工程师替它改过一行控制代码。变的，是它“做事”的方式。

这套系统叫 WorldScape R²SI（Recursive Robot Self-Improvement，机器人递归自进化），来自 Manifold AI 流形空间。

它做的事可以概括成一句：让每一次执行，变成下一次的经验，然后“越做越强”。

这套框架，在号称 “具身智能界的珠穆朗玛峰”RoboDojo（Agent Track） 上成功登顶。宏观进度分数达到46.58 分，再度刷新 RoboDojo 榜单的分数上限。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=19e4a8bc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafPa2CTGMZDBwILGWQcjh9OicgGOWxgCRQGPpbhuB1RwNncULRnuGMWt4wvMpv5NfAV4EVFGTMDOMXEa2WRgkOiaA12IS7BbOAmww%2F640%3Fwx_fmt%3Djpeg)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6dbc1c31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FcNFA8C0uVPsftdZPOcWcnkWugp5Shs2EFib7ZU93GBp4DqVXhrOBCQKQzxcyAIzj1mUKiawHRm6xD4obGgROJm7Q%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

**01**

## ******46.58 分的“含金量”******

在理解 46.58 分的含金量，我们先要看，RoboDojo 这张卷子的特别之处。

RoboDojo 今年 7 月才发布，由香港大学多媒体实验室（MMLab）牵头，联合清华、UC 伯克利等全球近二十所机构共建，背后是知名仿真基准RoboTwin的原班人马。

RoboDojo 仿真部分 42 个任务、真机 18 个任务，覆盖三种双臂平台，考察机器人的五个能力维度：泛化、精细操作、长程执行、记忆、开放语义理解。

简单来说，就是换了没见过的物体还认不认得、拧瓶盖插钥匙这类手上的功夫过不过关、连续干十几步还能不能记住自己在干什么、以及听得懂一句从没听过的指令。

发布那天，它给整个具身行业泼了一盆冷水。团队评测了 30 个代表性策略，仿真榜第一的平均成功率只有 8.80%，真机榜第一 12.8%。

而同一套任务交给人类专家，仿真 76.03%，真机 100%。人和机器之间，隔着 67 个百分点。而RoboDojo 也被行业公司称作 “具身智能界的珠穆朗玛峰”。

峰已在此，此后模型厂商开始“攀登竞速”。一直到三个月后的今天，Manifold AI 流形空间用 WorldScape R²SI 直接把 Agent track的分数拉到46.58 分，成功率达到39.35%。

值得一说的是，Agent 这个赛道考的不是某个策略模型的手上功夫，而是一整套 Agent 系统能不能把活从头干到尾：模型自己看场景、自己做决策、自己调用工具去操作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=86e84f48&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafPUHg5SP4jXkV0x1zIZ3wBOAp0SDkmnX6Yg6VMRyOfuQiaW72L3GrLk3fJm7EVSP5zTibGdoyBKOTccrZfyVMmpuXL7LqCo54n2Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对比之下，此前冲榜出圈的GPT-6 Astra，在这个赛道上仅拿了28.97分，其中精细操作成功率只有 4%，长程任务 8.25%，还有 16 项任务一次都没成功过。

而 WorldScape R²SI 在精细操作成功率上达到15.5%，翻了接近4倍；长程任务 34.25%，翻了4倍有余。

最为出彩的是它的泛化能力，达到 35.83%，把第二名及以后的模型甩下了一个身位。

这恰好是一个 Agent 系统该有的样子：手上功夫可以慢慢练，把没见过的任务听懂、记住、干完的能力，才是这次登顶真正量出来的东西。

这些突破背后，离不开两大功臣：R²SI ，以及 Manifold AI 流形空间早在三个月就开始技术布局的 ICL 能力。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6dbc1c31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FcNFA8C0uVPsftdZPOcWcnkWugp5Shs2EFib7ZU93GBp4DqVXhrOBCQKQzxcyAIzj1mUKiawHRm6xD4obGgROJm7Q%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

**02**

## ******R²SI ：让机器人“执行经验中持续改进”******

R²SI 是WorldScape R²SI 登顶背后的核心框架。它没有给机器人换一个大脑，而是加了一层“执行—复盘—再验证-自进化”的闭环。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e3a4680&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafPhKsdpCXI7btYVgnrParw9Bap6JSXzyE069h1hCgrTYxMqQpBibicAk4eJEibxwROibxYpqsKlQVUFFC3RGWs5GsQJTdrJePgHDOk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

WorldScape R²SI 框架

这个闭环由内外两层 Agent 构成：

**内层是 Robot Reactive Agent，**负责理解当前任务、组织记忆和技能、调用动作模型与工具，也就是真正在干活的那层。

具体的“干活”步骤是：以多视角 RGB 图像、机器人本体状态、任务描述和回合记忆作为上下文做决策，按任务加载相应的 Skill 干活。

其中，调用反应式模型（WSP，即 WorldScape Policy）也是 Skill 的一种——加载后，Robot Agent 依据观测调用 WSP，WSP 执行一个动作块就把控制权交回来，Robot Agent 再根据新的观测决定下一步，如此往复。

**外层 Recursion Reflective Agent**则负责跨轮次“复盘”执行记录，修订 Skill，并以 Harness 更新的形式作用于内层。

对于使用 WSP 的任务，外层还将执行记录组织为训练数据，训练并更新该模型。各类更新均须通过测试，方可自动发布并纳入版本管理。

以下通过两个案例，分别来看内、外层的工作机制：

**▎案例一：push\_T，外层改进 Skill**

在 RoboDojo 的 push\_T 任务中，机械臂需将 T 形物体沿桌面推入目标区域，使位置、朝向与接触状态同时满足要求，预算是 600 个原生动作步。该过程中完全不使用 WSP。

首轮执行中，Robot Agent 的夹持方向和物体形状不匹配，平移时还同步转向，物体一路偏移；对齐之后一次性松开夹爪，又把位姿晃偏了。723 步，超支 123 步，按未完成计。

外层 Recursion Agent “复盘”出来的问题很具体：夹持方式不对、平移和转向耦合、释放时机太急。

随后据此修订 Skill：调整夹持方向；将平移与转向解耦，先平移、后分段转向；分阶段释放夹爪，并逐段检查物体是否偏移。

修订版本通过测试后，自动发布至内层 Robot Agent。

更新后的 Skill 首次在预算内取得原生满分，耗用 596 步。而经后续迭代，同一布局下的原生动作步数进一步降至 389，降幅约 35%。

持续优化的结果，恰恰说明这种外层“复盘”的价值，不仅仅在于一次改对，更在于这种“越改越强”的持续进化能力。

当Skill 冻结，外层停手，Robot Agent 在三种从没见过的随机布局上自主执行——222、312、256 步，全部满分，全部在预算内。

这也意味着，外层改出来的不是针对某个布局的答案，而是一套可迁移的方法。

而整个改进过程，以 Skill 的形式沉淀、呈现，人读得懂、审得了。它不是黑盒里一次看不见的参数漂移，而是一次可以检查、可以回滚的版本更新。机器人第一次有了"改作业"的能力，而且改的每一笔都有据可查。

**▎案例二：装箱，内层调用 ，外层“复盘”再训练模型**

当任务切换至装箱时，Robot Agent 不仅仅需要外层skill 改进，还需要内层“练功夫”，外层“复盘”后继续对模型进行“功夫训练”。

具体的分工是：Robot Agent 依据观测调用反应式模型 WSP，WSP 执行一个动作块就交还控制权，Robot Agent 再根据新观测决定下一步，如此往复；

外层 Recursion Agent 随后将执行记录组织为训练数据并训练 WSP，更新后的模型继续供内层调用。同一个模型，既在干活，也在外层 Agent 的训练下持续改进。

这种外层、内层两条路径结合起来的思路，让 R²SI 的改进成为一个完整的闭环：外层复盘把经验固化为可审查的 Skill 版本，内层调用把执行记录反哺为 WSP 的训练数据——经验既能“写成规则”，也能“练成功夫”。

机器人在每一次执行、复盘、再验证中持续变强，而不是靠一次换脑或一次调参。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6dbc1c31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FcNFA8C0uVPsftdZPOcWcnkWugp5Shs2EFib7ZU93GBp4DqVXhrOBCQKQzxcyAIzj1mUKiawHRm6xD4obGgROJm7Q%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

**03**

R²SI 之外，ICL 的能力边界

R²SI 不是一次孤立的能力布局，ICL 能力同样是WorldScape R²SI 登顶 RoboDojo 背后的技术支撑。

早在三个月前，Manifold AI 就已经发布了具备上下文学习能力的 WorldScape Policy 2.0。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f4b03cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafPB2PbKW2ib9eTfMCHf5ciaVhTSM4GYxqwb4mezFnicgDeic7hib2lXc5q8trvoeXt96ZXczLbnvwGAxRFWATejKBSw9yG0E3Wwfz2s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

WorldScape Policy 2.0 总体框架

*论文链接：**<https://arxiv.org/pdf/2607.18840>*

传统做法是每来一个新任务就收集数据、微调、验证，一轮下来，可能得以周计。

有了 ICL，新任务的启动成本被压到“录一段示范”这么短。人类示范被直接“读”了进去，从训练模型的材料直接变成了使用方式。

WorldScape Policy 2.0 用实打实的实验数据，论证了这条路径的有效性：

其中，在记忆依赖的Shell Game 任务中，WorldScape Policy 2.0 达到 75% 成功率，而 π0.5 只有 30%，DreamZero 是 50%。

在跨具身积木堆叠任务中，WorldScape Policy 2.0 在目标图片、视频示范两个版本分别达到60%、70%，π0.5 和 DreamZero 最高的成功率也只有 20%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac63cac2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafMXp6J7PP7y40YtQO8ibYNfEWiaBFCUOgnG4pVmcLL8lebIXDCpJ3VHUgA01Ym9wcnIEnXjmrWcwCXC4wUdZzhHv0xUSYpgqJEYg%2F640%3Fwx_fmt%3Djpeg)

WorldScape Policy 2.0 真机评测任务成功率对比

这组数字说明，WorldScape Policy 2.0  的 ICL 能力，在需要“看一遍就会”的场景中，确实与其他模型拉开了差距。

而这次进一步升级到 2.5 ， ICL 专项训练数据规模扩展到约 10 万小时，这项能力沿着三个方向往纵深推进：

**一是动作迁移，**同一个动作在不同物体之间能不能复用。这比听起来难得多。以盖印章为例，不同颜色和形状的印章，不同位置和材质的落款页，在机器人眼里是完全不同的力矩曲线和接触反馈。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=00b428ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafM2lk978Btibia8VoibUU7IGLNU59ibdLI9mydPX7suFmFFphusqjSCmQia9daz0uRYb1HiaWzFGZ6V2pszFOpA7xB7ZVtWPvUc91sDU%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

而凭借 ICL 能力，机器人成功实现了不同形状、颜色、材质、位置物体动作执行的迁移，超越了对某个物体和固定动作轨迹的简单记忆和模仿。

**二是技能组合**，把多个阶段串成一条能跑完的长链。单步动作做对和多步连着做对，中间隔着一整个错误累积的问题——第一步偏半毫米，第五步可能就够不着了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1899297c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNbPuTOxIBTAsicicc94s6Wlx6xhQ7ojZtRYBRBOC5j9tibL093icC5zREibHp5G7sCsRt6WicfRq8xNibibWXYiborzLhtciafXtF93dA4o%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

以给鞋子穿鞋带为例，从拿起鞋子到松开鞋带，任务涉及多个衔接的操作阶段。机器人需要根据当前观察调整行为，协调各阶段的操作。

这要求机器人能根据动态过程中每一个动作产生的新的场景和任务要求，组织已有技能，去完成一整个长链动作。

**三是长程任务，**靠视觉记忆和事件记忆撑住。长程任务的难点往往不在手上，在记性：它得记得自己十分钟前把那个杯子放在了哪一层，还得记得刚才那一步到底算不算干完了。难点中的难点是：前一步的结果会直接影响后续任务，从而容易发生“宕机”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=32a96590&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FXqAicMdcoiafPF3ddbNscE2VnZDBLysRBTlibll13mFSbR9iaJsPicrChJiaqsv3PEYqn5sV2m2xdI41QmcicTib9NU4udmJw4Sy8n5BZxnvjA7HwHA%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

Manifold AI 流形空间通过给 WorldScape Policy 引入视觉记忆与事件记忆机制，帮助系统保留环境变化、任务进度等关键信息。

其中长期事件记忆，把历史 VLM 输出组织成三种视图——Global-History 汇总完整轨迹，Local-Active 保留当前事件细节，Event-Boundary 捕捉子任务切换的关键节点，给出“我在做什么、我做过什么”的参照。

而视觉记忆则留住接触、运动这些局部动态，“刚刚发生了什么”的信息不会丢。

面对预训练已知的任务，ICL 已显著超越 VLA 模型。更值得一提是，面对未知任务，两者正确率差距进一步拉大。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=39ba3b39&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FXqAicMdcoiafN0ZOR2v5v3uGMRFM3s2QhOSw4F1Cp2WtuxibBngYoqPrfuIxZvicMjWIOElATib2WM4LOu1mqKwwLjo4FS7Wm8pyxf38dd4gdUTs%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

这也恰好对应了 WorldScape R²SI 在榜单上拿下泛化第一，且远高于同榜其他模型的底层原因。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6dbc1c31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FcNFA8C0uVPsftdZPOcWcnkWugp5Shs2EFib7ZU93GBp4DqVXhrOBCQKQzxcyAIzj1mUKiawHRm6xD4obGgROJm7Q%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

**04**

 ICL 、R²SI 

两项能力，为何要“并驾齐驱”

ICL 和 R²SI 看着是两件独立的技术能力，应对的却是机器人面对一个新任务，要完成的两道前后衔接的关卡。

第一道关卡是“看一遍就会”，第二道关卡是“干一遍就比上一遍好”。ICL 管第一道，R²SI 管第二道。

而恰恰在R²SI 这道关卡，面临的一个重要问题是：如果在“边做边改”过程中，还要等新一轮微调、一次验证、一次部署，“递归进化”就大打折扣。

而 ICL 提供的正是这个热插拔接口，让“改完的技能”不用重新训练，下一次执行时就当作上下文读进去生效。循环能力，因此能在同一个任务上转起来。

反过来也成立。ICL 能把新任务启动起来，但示范只覆盖示范者做过的那一种做法；示范之外的偏差、换了物体之后的力矩差异、多步串联时的误差累积，光靠ICL 解决不了，得靠 R²SI 一轮轮“磨”出来。

从这个层面来看，只有两条技术路线同时往前走，才把“一次示范”的能力放大成“N 次自我迭代”：新任务照样一次上手，上手之后，每一次执行都在将下一次执行的起点垫得更高。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6dbc1c31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FcNFA8C0uVPsftdZPOcWcnkWugp5Shs2EFib7ZU93GBp4DqVXhrOBCQKQzxcyAIzj1mUKiawHRm6xD4obGgROJm7Q%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

**05**

## ******模型登顶背后的公司：Manifold AI 流形空间******

这 46.58 分背后，是国内最早将自研世界模型作为具身基座模型、成立仅一年半的创业公司，Manifold AI。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0908bac1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafMHpSp64cibSTkLibk4852l5IzIIJ45gWW1ibOTtJ5QACxkrkV5fAXcab5aNow4D6x7fGcwRqeLSicQ5aKGJamPSzUycIECoTjKIng%2F640%3Fwx_fmt%3Djpeg)

团队由国内学术界最早布局世界模型的研究组清华 FIB 实验室，以及工业界最早落地世界模型的一线从业者组成。

创始人兼 CEO 武伟博士，曾任商汤科技高管，曾带队连续两年拿下 Waymo SimAgents 挑战赛冠军。

从具体业务布局来看，Manifold AI 流形空间的技术版图远不止基模。它要做的还有从数据到评测的一整套“基础设施”生态：

基模方面，WorldScape 世界模型是底座，曾用比其他模型小一个量级的参数，在 WorldScore 上坐了两个月榜一，力压谷歌、英伟达；后续推出的WorldScape Policy 世界-动作模型又分别在 RoboTwin、WorldArena 上登顶。

R²SI 是模型底座最新长出来的一项核心能力，基于 WorldScape Policy 做自进化，如今在 RoboDojo Agent track 总分第一。

数据基建方面，通过自研 Ego-centric、UMI、硬件在环 RL 等多种数采设备与数据管线，已积累数十万小时高质量数据。

评测也参与共建。清华牵头、联合普林斯顿等数十家机构的 WorldArena，Manifold AI 是核心共建方，核心成员在论文作者名单里。

这几件事都不简单，Manifold AI 流形空间依旧坚持同时做。别人拿开源模型微调一个月就可能发榜，它要从世界模型底座开始，一层层往上搭数据、做模型、建评测。更难也更慢，但每一层都是自己的，系统能力极高。

而这次在 RoboDojo Agent track 登顶、泛化性能甩出其他模型一个身位，正是 Manifold AI 流形空间这种系统化能力的一次集中爆发。

所谓具身智能的泛化能力，说到底就是一件事：机器人到了新场景，不用工程师重新调一遍就能干活。

视频里跑得再漂亮，到了真实产线上还要再调，这道坎，靠刷榜过不去，得靠这种“在每次执行里自己变好”的自我进化能力。

这大概是 WorldScape R²SI 这个“第一”之外，更值得记住的东西。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef72a14f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafOVCBkBSsL00JhdBJlmBVBFUiaKdGqicJeHMd6RJRKiaLglNP9JslFQFYmO3WxE9XqTLkYDMRKsLUSrgPmaFO679BBsvxsdLdL5icw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

//

推荐阅读

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a84aa187&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafOoBdc4BKhiaibxpPZfEmWGlPzlTibI6rZoRSAalkibgicm7CSXXYicH9s2GG0xroUhFh1GV4VejQ0QRXticxsxzeKmmIfLs9zvs9ibiciaw%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247737083&idx=1&sn=dfbc02c9d5b4b23d8e6a4b375adfbe75&scene=21#wechat_redirect)

[独家｜流形空间 Pre-A 轮累计完成近 10 亿融资，跻身世界模型独角兽行列](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247737083&idx=1&sn=dfbc02c9d5b4b23d8e6a4b375adfbe75&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=405b9e52&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafOicibVDXCNNpzL8uvnudrwdknlERaSe4EkHZ7tHveRb4XhmBhicc4BRokZiadmS7MGT9FCpxoB56CfzWcXDf3gOaRibT2C3lBfgu7Q%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247747148&idx=1&sn=0d69f91222e7543d125e165c1b6fd080&scene=21#wechat_redirect)

[5 年前的机密文档被泄露：Anthropic 的所有胜利，早在 2021 年就写好了](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247747148&idx=1&sn=0d69f91222e7543d125e165c1b6fd080&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b13de454&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcNFA8C0uVPusibW6wG0uwrGsBm5wRQGYHfGXHyoN2u91kCPSsjKxekxiaUcRXvRhulDiafoQ1QBYh7dRSvHI0UJbg%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

# 未经「AI科技评论」授权，严禁以任何方式在网页、论坛、社区进行转载！ 公众号转载请先在「AI科技评论」后台留言取得授权，转载时需标注来源并插入本公众号名片。

[阅读原文](https://www.leiphone.com/)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=49d88de1&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA5ODEzMjIyMA%3D%3D%26mid%3D2247747279%26idx%3D1%26sn%3D493f1d1bc13d8276d98f419ab70b2999)
