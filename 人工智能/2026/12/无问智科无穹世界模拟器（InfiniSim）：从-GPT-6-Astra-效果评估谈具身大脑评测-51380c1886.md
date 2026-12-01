---
title: "无问智科无穹世界模拟器（InfiniSim）：从 GPT-6 Astra 效果评估谈具身大脑评测"
source: "AI科技评论"
category: "人工智能"
score: 74
published: "2026-12-01T17:40:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750500&idx=2&sn=9e307c8d2368bd9e7f37074fd7f0cfee"
tags: ["InfiniSim", "GPT-6 Astra", "具身评测"]
---

# 无问智科无穹世界模拟器（InfiniSim）：从 GPT-6 Astra 效果评估谈具身大脑评测

无问智科介绍无穹世界模拟器InfiniSim，通过Prompt按需生成评测任务，指出GPT-6 Astra在不同基准和分工下成功率相差数倍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750500&idx=2&sn=9e307c8d2368bd9e7f37074fd7f0cfee)

## 内容

AI科技评论 2026-12-01 17:40 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e40d0ecc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafOS9NkIpRzyyuFOPRyUAXfxHKsGjf0FoWLAHM7dVujQJd1DSF9nke5dWVOrs610MBPmm5VbNR6wYAuzH2oUiarYxezOX5JiaVlibY%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=de7c263a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafOXJNdfq32ovibiaYcOE5Gj4jJl5tXV71209rVZb7vNkxJ3YJxofFkcvaR9cYwDvYZib03gDpjNcicibpINWgDVeMuUiaRLP5s8Ful7Q%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

无穹世界模拟器通过 Prompt 按需生成任务，让结论更全面精准、贴合落地场景。

    编辑丨李希

****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=404aa831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcNFA8C0uVPuQzlZAjS66ZEYbDkdc0DAaC7AvbxPrUmFpdQ5eozPic4tSVCN0YvwfgRX5AIqSHKx8mic2s2a0DjoQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)****

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=09bbdb86&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FFs6NBm3ibklnpR2B7jNRFP3fCkoWspfJQbcl2m1GeF6UHOp5LIpxDBLM9BFibOXiczITtxGT6CwUFiagstTTqkxWPcWianphEuXFLCQbQ3icMwBHI%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%23imgIndex%3D0)

近日，GPT-6 Astra 点燃具身圈：行业讨论的热点从「要不要自研大脑」变成「哪些任务能交给通用模型」。对GPT-6 Astra评测的结论并不收敛：英伟达 Astranomy 的 RoboLab-120 上，Astra 零样本操控机械臂 74.8%，超过专用模型 51.0%，但接触任务未覆盖；RoboCurve「放方块入碗」20 次成功 19 次，Anthropic 内部双臂仿真中里同一模型只有 29.8%；优必选测试中，Astra 直接抓魔方、搬篮子、叠碗全部未完成，切换为 Astra 负责规划、自研 Thinker-VLA 负责执行的方案后才可跑通；有团队借它把 RoboDojo 榜单分数从二三十分提到五六十分。谷歌则将通用模型用于产线，其 VLA 模型在 Apollo 2 产线概念验证达 96%。

同一模型，换个基准、换套分工，结论相差数倍。单独以成功率评价具身大脑显然不足——过去评价单一任务控制器，如今评价的是泛化模型，以 Astra 为代表的通用大脑能力进化，对评测体系提出了更高要求。**无穹世界模拟器（InfiniSim）把评测集本身当变量：不换模型和测试条件，通过 Prompt 按需生成任务，让结论更全面精准、贴合落地场景。**

**基于无穹世界模拟器，无问智科以厨房与工业场景评测任务为例，在Astra + OpenPI/OpenPI/Astra/ Astra+demo这几种策略上与常见的桌面任务评测结果对比：**

• 从成功率指标看，指标从 83%~97% 跌到 40%~52%（最多 -51.37个百分点），Astra 相对 OpenPI 的优势从 53~67个百分点收窄到 28~40个百分点，桌面任务第一的 Astra让位给 Astra+Demo；

• 从任务的自动化程度上看，无问智科给出了业内首个评测指标，平均每个任务至少一次人工干预，可见当前策略模型在厨房与工业场景任务中进行长周期自动化执行仍存在巨大挑战；

• 从综合能力上看，无问智科定义了多维度综合评分，即使在桌面任务上，综合评分排序也已与成功率不一致，成功率第一并非综合评分第一。

由此可见，不同测试下分数的差异并不代表模型性能不稳定，绝对指标的高低也不能代表模型的强弱，更可能是评测集没覆盖真实能力边界。而生成这套新评测集，无穹世界模拟器只需 30 分钟、零人工介入，同规模人工需 591 分钟。

**无穹世界模拟器构造的高效评测体系**，依靠两项核心创新：**一是高效、丰富的评测环境构建能力。**用户只描述「评测什么」和「用什么机器人」，平台即可调用自研资产构建管线构建simready的评测环境，Prompt 到评测协议跑通只需约 30 分钟；**二是更系统的多维评价体系，**成功率之外，新增定义效率、安全、平滑、迁移性与自主执行评价指标，给模型的迭代提供更精准的指导意见。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**01**

**评测集怎么来：Prompt按需生成**

**30 分钟完成从资产到评测结果**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2f2ce6a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFs6NBm3ibklm3A7yX6GrlvzoahOEX3BSYo8oibq6OqTsg9V6Iv64UjpybAFXhp47XSMboTfHIk4AHCiaZ99zdUrbtYRIzWw5ibZickSd52hMUcA0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D2)

无穹世界模拟器的第一大创新，**是实现评测集由预设固定benchmark向按需生成模式转变。**框架以任务 Prompt 为驱动，形成四步闭环流程：

**① 资产构建** —— gen2sim / scan2sim 生成可交互前景与高斯背景；

**② 场景自动组装** —— 组装 Agent 解析任务目标与约束，完成资产选择、空间布局与前景背景融合；

**③ Benchmark 生成** —— 按任务加载真实型号本体，配置任务逻辑、初始状态与评测协议，形成可复现评测环境；

**④ 统一评测** —— 量化任务完成、平滑、安全、泛化与自主执行能力。用户只需描述「评测什么」和「用什么机器人」，平台自动完成「怎么搭场景」和「怎么评」。结果均为仿真内测量，以跨任务分布偏移与干预频率为落地相关性观测维度。

从 Prompt 输入到评测协议就绪的各环节平均耗时如下（单位分钟）：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca2e42c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFs6NBm3ibklkGwZOb9l38TIDibXjHCjwypnfA1zaT3a17eHBKuSRYkTkr03X36zNpSdQmy1MZKHaSqib0mxjg20kE791FLvj4ZYLmq3w8kicibcc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D3)

表注：两行同规模、同任务数，自动构建全程无人工介入。人工搭建 591 分钟约为自动构建 30 分钟的 20 倍。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**02**

**资产从哪来：2~3 分钟一个，**

**Astra 折算成本是 Gen2Sim 的 1.8~4.4 倍**

评测集按需生成的前提，是Simready资产实现分钟级供给。无问智科的Gen2Sim技术资产构建效率已优化至 2~3min/个，采用自研 3D物理资产生成模型及高自动化率流水线生产：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac75c694&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFs6NBm3ibkllGqTZFvQ8Z9MkqqRSrSJuD0KX6ADric0N0UibqKbF6DFLWzMVH2SHFD7yhWYpiaPXfDW9nAeG7iaKOoNuQVZNQ2nO1e3fIxdlE56s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D5)

以近期内行业兴起的 GPT-6 Astra+Blender资产构建路线作 为对照，比较Gen2Sim与Astra在四类资产上的生成效果与成本：

**▎资产效果对比**

• 磁吸钓鱼玩具：GPT-6 Astra 耗时 1 小时 35 分 53 秒；Gen2Sim 2 分钟，Astra的SimReady贴图兼容与复杂模型控制未通过评审。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=677dca46&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFs6NBm3ibklngTlKv9a015nZa0lx2O4WdEjoPpONe7UZLaeJalsQ5X2xYiaXdASvvibE4u7NnBTTerND0lD63yFJCaDgAexvwMHW7mGUQqddog%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D6)

• 桌面缝纫机：Astra 耗时 1 小时 16 分 21 秒；Gen2Sim 2.4 分钟生成 + 2 分钟贴图修整。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d21794e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFs6NBm3ibklmczndTuhHicjeVpphJd4yDlVbCYib03YI8WSibeQUlX5VribGsicUE5ricHSqK3BlILQJoI6NwicmibyTI7bsnrLevuUz4MXBhreUas7c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D7)

**▎详细指标对比**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f7088710&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFs6NBm3ibklmciay25Xiag8Zkic52zvogeEQoOzAQdBB5HnBySMNbXrOQaaXnbqP4TicD0RojYSzEejp4LmvNuK1UIUkpRR9NHxGDNdgI2GLnmVY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D8)

三项 Gen2Sim 均为 2.4 分钟，较 GPT-6 Astra（1.3~2.8 小时）效率相差 32~71 倍。

**▎多轮精修仍难通过验收**

同一张米色推车参考图下，GPT-6 Astra+Blender 经 25 轮精修后增加了安全带、轮辐、座舱与支架细节：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=13392569&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFs6NBm3ibklm8orDCia1CMnrPJZJhXCZpHF0ANyc3JLTJGhqgeGctSe5Dl0rLY2SiapSVtFYAlwT7APlSMmhH36nD44HECFrNcwFjjAqyBPWBY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%23imgIndex%3D9)

采用该方式累计投入 7 小时 36 分钟、折算成本 50.03 元后，视觉验收依旧未能通过，存在物体穿插、悬空、比例失常等问题；而Gen2Sim 2 分钟内即达可用标准。

**比对结论：**无穹世界模拟器自研 Gen2Sim 管线单资产生成耗时 2~3 分钟；GPT-6 Astra 折算模型成本为 Gen2Sim 的 1.8~4.4 倍，且产出效果不及 Gen2Sim。Astra 历经 25 轮迭代精修，耗时 7 小时 36 分钟，资产可用性验收仍未达标。低成本、可规模化的资产供给，是自动化构建评测任务的基础前提。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**03**

**场景怎么搭：一句描述，**

**输出可复现、可校验、空间逻辑可靠的布局**

资产构建完成后，要实现自动组装可评测场景。无问智科的方案是把场景需求组织为物体清单、功能分区与空间关系，按资产真实尺寸完成布局、支撑放置与几何验收，输出可复现的 JSON 与引用式 USD 场景。核心流程：场景描述 → 关系规格 → 资产选择与尺寸校核 → 功能组合布局 → 几何语义验收 → JSON / USD 输出。20 个复杂案例保留全部 831 个物体，均通过静态规则验收。

**▎两个 15 秒组装样例**

以下是两段 15 秒样例：左侧按支撑依赖呈现物体入场，右侧显示原始语言描述；分别为 40 件物体的办公空间与 44 件物体的家具体验空间。（视频为组装结果的加速回放，片长不代表生成耗时。）

***01***

**样例一：现代开放式办公空间**

**40件物体，办公区与休息区协同布局。** 左侧组织两排三列办公桌，每桌配套椅子与笔记本电脑；右侧组织面对面的沙发、茶几和座椅，配合沿墙书柜、灯具与衣帽架，保留区域间通道。

重点展示：**规则阵列、椅子面向桌面、桌面物品支撑，以及不同功能区的组合。**

***02***

**样例二：大型综合家具体验空间**

**44件物体，客厅展示与卧室展示组合。** 左侧包含两个面对面沙发会客组合及配套茶几、座椅；右侧包含两张双人床、床头柜、床头灯和床尾凳，并配置书柜、电视、衣帽架与落地灯。

重点展示：**多组家具的相对关系、床侧与床尾配对、灯具支撑，以及展示区之间的通行空间。**

**▎与其他两种布局方法的对比**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8602d0eb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFs6NBm3ibklk2aBGwqN6xRUQrwGQm6BNTEByE7tNzVS2hrLCOCAnHSjMKRVR2CSVleA0H0F1PDictRGZPyavO4uaQ5gRjicEYmjqxS057yKbmk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D11)

直接坐标规划由大模型一次性给出所有物体的位置和朝向。当场景中物体较多、空间关系相互牵制时，模型需要在一次输出中兼顾多项约束，个别摆放要求容易遗漏。SceneCritic 适配版通过碰撞、边界和接地诊断引导模型修正，能针对明显的几何问题调整布局。物体之间的功能关系，例如椅子是否朝向桌面、主要通道是否留有足够空间，仍需依靠模型判断。

无问智科的方案将物体数量、朝向、相对位置、支撑和通行要求转化为明确的布局规则，结合资产的实际几何尺寸执行摆放，并对生成结果逐项验收。例如，布置办公区时，可以同时检查椅子是否朝向办公桌、桌面物品是否得到支撑、椅子后方是否留有通行空间。布局和验收均无需在运行时调用模型，同一规格可稳定复现布局。批量构建时，各场景可按统一规则验收，发现问题后也能定位到具体物体和未满足的约束。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**04**

**怎么评才科学：**

**面向落地的多维评测体系**

公开 benchmark 的「刷分」说明仅靠成功率不足以区分模型能力。无穹世界模拟器兼容和支撑RoboTwin 2.0、RoboLab120、RoboDojo 、RoboCasa、LIBERO、ManiSkill等公开评测集，可评测 OpenPI、LingBot-VA、GR00T 等策略模型。在原生指标之外，平台提供统一的多维评测口径：

• 任务能力：任务成功率（SR），任务进度评分；

• 平滑能力：速度平滑性、冲击度；

• 安全能力：碰撞率、语义安全事件发生率等；

• 效率能力：轨迹效率、能量效率等；

• 泛化能力：位置泛化、种类泛化、目标泛化等；

• 综合评分：以任务完成为主分，叠加效率、安全、平滑等维度的修正，经加权几何平均（非线性映射）归一化；高成功率不再自动带来高综合分，两张评测表使用同一套权重与基准

针对长程任务与异常恢复的评测空白，无问智科提出**自主执行能力评测指标****：**MTBI（自主总时长/干预事件数）与 ATI（自主任务数/干预事件数），覆盖规划、长时程执行、异常恢复与闭环决策；MTBI是每次干预后平均可以自主执行多长时间，ATI是每次干预后平均可以自主执行任务多少任务，两者越大越好，单位分别为仿真秒与任务/干预事件，两表 episode 数与干预计数口径一致。

公开 benchmark 上的评测指标示例：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a24e4f8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFs6NBm3ibklmj94sFgjcxmrupc84kicprHTYkRYcKQhticukdK8CWHHFIbWWsjsSZR0xia1lx1fZw0v7kGicWBcT3j7LqufqIvLCgeozdkf1xtHc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D13)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=355c137b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFs6NBm3ibkllojD5qGZzYkxSiboproza6YAPr3R6q5ibT4HmibnJUHLBNSoaZggficeBmG7ibmMkugdibRbNVWA6icVTqo1icAHoLcdosy6ia7iavK4PMI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D14)

多数公开 benchmark 仅评估Success Rate（SR）；图示无问智科产品界面：SR 之外同步给出效率、安全、平滑与自主执行分项。

以桌面操作任务为例，同一套口径下对比 OpenPI、Astra + EEF、Astra + OpenPI、Astra + Demo 四种策略：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0eaa39a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFs6NBm3ibklmyMhiaWIc7o8iaRCG0pNQvwOXB6s6nv8cj87M8ibgnt7JJaicpoHoalicSf4eqibGboUHJgmv2AwjYmwJXAGXh2jnK5pqR1flna4Ca8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D15)

Astra 把桌面成功率从 30.00% 提到 83.33%~96.67%，但 SR 最高的 Astra+EEF 并非最高效 —— Astra+OpenPI 轨迹效率高 55.8%、仿真快 26.6%，只看 SR 看不到这类取舍。综合评分（26.09 / 57.55 / 58.78 / 55.10）经加权几何平均后均低于 SR，且排序翻转：综合第一是 Astra+OpenPI 而非 SR 第一的 Astra+EEF，多维口径把「只看成功率会选错模型」量化了。MTBI/ATI 上 Astra+EEF 为 1127.27 秒 / 29，OpenPI 仅 89.39 秒 / 0.429（差 12.6 / 67.6 倍），直接对应值守成本；碰撞冲量四组均 100%，分辨力有限。

桌面操作的评测任务展示：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**05**

**实证：**

**按需构建如何暴露模型真实能力缺陷**

融合按需构建Benchmark与多维评价体系两大创新能力，可实现对模型能力边界更高效、精准、全面的评估，进而加快模型迭代节奏。下面以厨房与工业仓库各两个任务作为示例，示例任务均由 Prompt 驱动生成与评测：

任务定义（Franka 机械臂）：

• 在厨房场景中，使用franka机械臂，将面包片放进烤箱里/打开微波炉

• 在工业场景中，使用franka机械臂，将口服液从传送带放到旁边的塑料箱内/在加速的传送带上抓取口服液

从资产池查询交互前景资产：

场景自动组装：

机器人入场验证：

拓展任务评测可视化：

同一套口径下对比四种策略：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c5c8b98&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFs6NBm3ibklkjc6pYxvxJuLjUnuKhsdoNuhQDKywQT8kRm3CqsjtWkicCiaK6UQ7mP2CQCIickgogWdtpuhibP5kIQb3dVmNsz4hA79Y49htQwRA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D17)

从上表可以看出，迁到按需构建的厨房/工业任务后，成功率从 83%~97% 跌至 40%~52%（最多 -51.37百分点），排名翻转（桌面第一 Astra+EEF → 拓展第一 Astra+Demo），Astra 相对 OpenPI 的成功率优势从 53~67百分点收窄到 28~40百分点，暴露固定 benchmark 掩盖的能力边界。ATI 为 0.136 / 0.667 / 0.829 / 1.083，三组低于 1（每任务至少一次干预）；Astra+EEF 的 MTBI 1127.27→92.05 秒、ATI 29→0.829。轨迹效率最高的 Astra+OpenPI（20.40%）并非成功率最高；OpenPI 综合评分反超 SR（12% / 22.22 分）源于同基准下的加权几何映射。

**由此可见，单一的评测维度无法实现全面充分的评估，单一的评测集也无法保证刚好覆盖落地场景需求。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

****06****

****结论：评测结果与真实落地能力一致****

****是具身大脑迭代的基础****

单一公开 benchmark 已不足以评价GPT-Astra这类前沿模型的能力。作为基础设施层，无问智科推出的无穹世界模拟器以「按需构建 → 多维评测 → 跨任务实证」给出了具身模型评测的新答案：

• **任务构建效率：**Prompt 到可评测任务，端到端 30 分钟、零人工介入 ，同规模人工搭建需 591 分钟，**提升近200倍；**

• **评测底座能力：**Gen2Sim 2~3min/个、折算成本比（Astra/Gen2Sim）1.8~4.4 倍；场景自动组装平均20min/个，成功率90%以上；

• **指标科学性：**纳入效率、安全、平滑、泛化与自主执行，综合评分与 SR 不完全成正比（桌面任务上综合第一已不是 SR 第一）；换到按需构建的评测集后成功率下降 18~51百分点、ATI 普遍低于 1、排名翻转，说明在无穹世界模拟器的新评测体系下，暴露出来了更多的模型缺陷。

**不以榜单刷分为目标，而是致力于保障评测结果与真实落地能力的一致性。**这是无问智科作为行业的基础设施服务商，依托无穹世界模拟器，在GPT-6 Astra阶段向行业传递的价值主张。

//

推荐阅读

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=359aa8e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafP3H7R9IL4RDw5pt3picVgrTXbIgUWicmNAuaHWGibZPRnIDIIvcfgryCduDISQ8qNaWicyBNrbQUUl7hkPlW9GvbwVEFo2YhrgU60%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247734920&idx=1&sn=e77b1b7d8ab59a319aeae8499323ccd0&scene=21#wechat_redirect)

[Figure 机器人直播干活一整天，效果越惊艳，质疑越凶猛](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247734920&idx=1&sn=e77b1b7d8ab59a319aeae8499323ccd0&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ab2c93a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafM8icfUxoIkQKtkVASqY2MicEkII5JX40NiaNOUpyNDEgydN4FbicX7LPSfxgIjstCCmlulWicPdzFLNPcVnqu3GVDibdU7beaf235jc%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247732291&idx=1&sn=0e63747ddc961570e65c3b6c6ffb5a67&scene=21#wechat_redirect)

[起底智元机器人，谁在推动一个庞然大物向前](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247732291&idx=1&sn=0e63747ddc961570e65c3b6c6ffb5a67&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=b13de454&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FcNFA8C0uVPusibW6wG0uwrGsBm5wRQGYHfGXHyoN2u91kCPSsjKxekxiaUcRXvRhulDiafoQ1QBYh7dRSvHI0UJbg%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

# 未经「AI科技评论」授权，严禁以任何方式在网页、论坛、社区进行转载！ 公众号转载请先在「AI科技评论」后台留言取得授权，转载时需标注来源并插入本公众号名片。

[阅读原文](https://www.leiphone.com/)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=acedb423&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA5ODEzMjIyMA%3D%3D%26mid%3D2247750500%26idx%3D2%26sn%3D9e307c8d2368bd9e7f37074fd7f0cfee)
