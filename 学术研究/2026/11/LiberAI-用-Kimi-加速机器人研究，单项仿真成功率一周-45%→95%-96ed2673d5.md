---
title: "LiberAI 用 Kimi 加速机器人研究，单项仿真成功率一周 45%→95%"
source: "月之暗面 Kimi"
category: "学术研究"
score: 84
published: "2026-11-24T13:15:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247487982&idx=1&sn=7a560111ce7ded7173c6fdea94a6fa79"
tags: ["Kimi K3.1 Pro", "自动研究闭环", "成功率45→95%"]
---

# LiberAI 用 Kimi 加速机器人研究，单项仿真成功率一周 45%→95%

LiberAI用Kimi K3.1 Pro担任Researcher Agent，一周将线上仿真任务成功率从45%提升到95%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247487982&idx=1&sn=7a560111ce7ded7173c6fdea94a6fa79)

## 内容

原创 kimi.com 2026-11-24 13:15 天津

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5af9d6a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FuoRbPFME9rbwJ58bGIndwiaXtbI02rTetia86Sm9HGV6RMx2gGpJ4vn4UuUyQBUrNiax2KCqpSzKJ3pv1k1SWSicUGQnjAEYBeAdLibcK9Jjkns4%2F0%3Fwx_fmt%3Djpeg)

Auto Research Loop

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6518d6a0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FuoRbPFME9rYDYxLgialVicLv84a7BKpib5siaL0ETHQVvjYDtemuOGzITIIoHz31tuNd8GADVWXayxTkjb900Xlm4hpiayOHBocxS45cbnl9Jz1E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

> LiberAI 是一家以人类经验驱动世界模型 Scaling，致力于通过模型、数据与机器人本体全栈组织力，将通用人工智能带入物理世界的 Physical AI 公司。公司核心团队由清华大学00后特奖获得者刘松铭领衔，已完成来自真格基金、红杉中国、美团龙珠、顺为资本等顶级机构的 6 轮融资。

过去，Physical AI 的迭代更多依赖研究员反复调参。现在，LiberAI 正在探索另一种研究范式：让大模型参与失败归因、实验设计与训练迭代。

LiberAI 使用基于 [Kimi K3.1 Pro 模型](https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247487748&idx=1&sn=ceec50327d6be7c1e07203c9306c9ebc&scene=21#wechat_redirect)的 Researcher Agent 参与物理 AI 研发：读懂实验与失败轨迹、提出下一轮研究假设、调整数据与训练配置，再通过统一评测验证改动是否有效。结合 LiberAI 的机器人、物理数据与仿真系统，形成以仿真为验证起点的 Auto Research Loop（自动研究闭环）。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8a74a8dd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FuoRbPFME9raP3q8R19giaTPaTFfsUW70gMpE0O4Q8UflygWibHEyA2zIBlm6pp47vMnibhYs3vavXW0DxDpbrrVCr6nVLJ9dBshEl31C3CSQib0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

△ 左：人类灵巧执筷示范；右：Real2Sim 物理级复刻，让多指灵巧手「看一遍」就学会用筷子。

目前已取得两项阶段性进展：

1. 仿真系统与资产自动构建：LiberAI 搭建在线交互仿真平台，将资产、场景、推理与评测纳入同一套系统，并将真实物体、场景及操作轨迹映射到仿真中，为真机问题提供可复现的实验环境。Kimi 借助 Computer Use 直接操作 Blender，自主完成资产创建、质量审核与几何修改。在目前已统计的资产构建任务中，99.1% 无需人工建模干预即可直接交付仿真。
2. Auto Research Loop 验证：LiberAI 基于 Kimi 开展失败归因、数据筛选与训练配置调整，并结合用户测试回流、仿真数据扩充与后训练，对一项基于 Liber-0 动作模型的线上仿真任务进行一周迭代，将其成功率由 45% 提升至 95%。这一结果初步验证了自动研究闭环将用户反馈与失败轨迹转化为可复现模型改进的可行性。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f85ac5d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FuoRbPFME9rZja1SNGVkyEhiahdJ83TiaKHicd8l2XTRbAwleDdmOq9khcXuFNj8tBvvKU54Oncn2ickP2gFXXp6sdcaJJde78WdjgxvNCLe9NdE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Kimi 和 LiberAI 都相信，更强的大模型能力可以支持更深入的机器人实验，更深入的机器人实验沉淀更好的研究方法，进而驱动下一轮能力跃迁。

从人类经验到灵巧操作：

先让智能拥有行动的双手

最近，LiberAI 发布了世界动作模型 Liber-0，让机器人从 220 万小时人类经验中习得物理常识与 Zero-shot 灵巧操作能力。

LiberAI 正与 Kimi 探索推理 Agent 与 Liber-0 动作模型协同的分层架构。以桌面整理为例，推理 Agent 负责理解意图并拆解目标（打开容器、选择物品、依次放入、校验状态），再根据执行反馈动态调整计划；Liber-0 则专注于动作执行。

要让 Agent 规划真正落地，动作模型必须具备跨任务的零样本执行力。LiberAI 从 0 到 1 打通了无本体人类数据的采集与训练闭环，在 60 项任务、共 600 次真机测试中，Liber-0 在未使用任何目标任务机器人示范数据的条件下，抓取放置（PnP）组成功率达到 63.5%，高难度多步骤非抓放（Non-PnP）组达到 10.5%。这标志着具身模型的任务级零样本（Zero-shot）能力实现了关键突破——首次从简单的单步抓放，实质性地跨越到多步骤的连续灵巧操作。当这一能力与推理 Agent 接通，大量复杂的日常长程任务已能够被解决。

△ Liber-0 食品打包演示：Zero-shot 长程灵巧操作能力

以日常打包任务为例，在没有针对目标任务采集机器人示范的条件下，Liber-0 已经能够自然地撑开牛皮纸袋、将物品逐一装入，再整理、折合袋口。纸袋随接触实时变形，双手需要紧密协同，前一步的微小误差也会传递到后续操作——完成这类长程灵巧操作，要求推理 Agent 将对物体、空间和接触的理解，连续转化为精确的动作。

把实验室搬进仿真：

让验证跟上提出假设的速度

将研究设想落入物理世界，通常需要准备物体、搭建场景、部署真机、运行实验。灵巧操作的难点，集中在多关节协同与持续变化的物理接触上：手指与物体高频建立、改变和解除接触，细微偏差就可能影响任务结果。

只有把这些过程带入可复现的环境，团队才能围绕同一类问题横向比较方案、归因轨迹、验证修改。为此，LiberAI 围绕自研机器人构建了在线交互仿真平台，将资产、场景、推理与评测收敛进同一套系统。用户可上传自定义物体、配置任务，直接测试 Liber-0 在零样本条件下的操作表现。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d989f0c0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FuoRbPFME9rYnicgjibCbkO6KiarpQA6J5chXqSM0u19aCnlQzHoN4FXxgYryYhfX2WYeR9zFnjuRUNfUjgKy7DzanZo3SS3TXNNjuFVDCXjXT8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

△ 在线平台界面实录：自定义物体入口、场景创建与任务配置

实验规模扩大，首先要求资产构建跟上速度。传统流程依赖人工在 Blender 中逐件建模、检查和返工；现在，Kimi 借助 Computer Use 直接操作 Blender，自主完成资产创建、质量审核与几何修改。在目前已统计的资产构建任务中，99.1% 无需人工建模干预即可直接交付仿真。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=254e6db2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FuoRbPFME9rZXeDSCSFVkAAn6whDQ97bhiasibweaicgwX5ljU7tdtSRThz39MId7Emeq1PM5aJfXeIWWhY2CWxXdYyPEhZFkg5LzlFsafSu19k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

△ 仿真资产构建示例：每组从左至右为实物参考图、三维仿真资产渲染图和轮廓叠加图

配合 Real-to-Sim 管线，LiberAI 将真实物体、场景及操作轨迹同步映射至仿真中回放。真机测试暴露的物理问题由此进入可重复的实验场，Kimi 则介入分析失效原因，自动锁定下一轮亟需补充的资产、数据与实验方案。

一周完成一次闭环：

从 45% 到 95%

在线平台早期基于 Liber-0，使用 100 小时仿真数据进行后训练。开放测试后，数千次用户交互回流了约 20 小时包含成功与失败的执行轨迹，成为下一轮迭代的输入。

围绕这批回流数据，双方跑通了紧凑的自动研究闭环：Kimi 负责数据切分、标注与清洗，分析失败轨迹并结合数据扩充调整训练配置；LiberAI 提供基座模型、仿真集群与评测管线，运行训练并交由统一基准验证。在前述线上仿真任务中，双方在一周内将成功率从 45% 提升至 95%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=226a03df&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FuoRbPFME9rYRvzTINtUhEhvDHDfYclqqnHF975ib2Hm9FbUZ5Hu3nQMHDdHAt7uXZXedmMXLwyFZe2ico06NI6uTppT8TfqrmplMN9l3fTotk%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

在这一过程中，Kimi 的角色开始向研究链路的上游迁移：辅助判断「下一轮什么实验最值得做」。

失败是否集中在特定初始位姿？接触状态切换是否失稳？任务拆分是否合理？数据配比是否需要重调？ Kimi 汇总实验线索、生成改进假设，进而筛选存量数据、扩充边缘场景、调整训练超参；统一评测则负责裁决哪些改动有效，并定义下一轮验证目标。

Researcher Agent 的核心价值，是将失败归因直接转化为可执行的实验方案。数据飞轮积累的是样本，研究飞轮沉淀的是定位问题、设计实验的方法——每轮迭代既改进 Liber-0 的任务表现，也提升研究系统的判断力。

跨越虚拟与现实：

仿真里找到的答案，终要交给真机检验

仿真中的算法演进，最终必须接受真实物理环境的检验。跨环境部署能否保留已有能力，决定了自动研究闭环能否真正作用于现实世界。

LiberAI 在同一组多任务测试中，对两类策略进行了零样本跨环境检验（部署时均未额外微调）：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=80ee750d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FuoRbPFME9rZ4GFy08tUqHfjRLiaHXSweLPicAbOYYPfgklnq5ZVFHrTYjTBTUxAqX5VHmne530EPP2ppGIxyqYxMPw6icU8op0M0yrdqibOX5Ks%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

△ 同一组多任务测试，跨环境部署均未额外微调

双向迁移的跑通，让 Kimi 在仿真中找到的改进方案具备了直接交付真机检验的基础。沿着 Real-to-Sim-to-Real 的路径，真机执行暴露问题，仿真集群承接方案比选，Researcher Agent 锁定优化方向，最终再由真机完成物理验证。

现实中的每一次反馈，都直接汇入下一轮研究的起点。

△ 左：真机推理画面；右：仿真中的推理效果

让智能在真实世界持续进化

仿真为验证 Kimi 大模型在 Auto Research Loop（自动研究闭环） 中的作用提供了起点。初步实验让 LiberAI 看到了这套研究方法的潜力，下一步是将其带入真实场景，检验模型能否发现有价值的研究假设、并通过实际操作验证假设，最后根据实验反馈持续改进自身能力。

LiberAI 与 Kimi 将继续共同探索，让 AI 参与更多机器人研发流程，加速每一轮「假设 - 验证 - 迭代」的循环。

---

了解更多 Kimi 企业产品与解决方案：

[深势科技如何用 Kimi 模型加速生物医学科研](https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247487947&idx=1&sn=511170a299fbb5f0dde17edd5a508765&scene=21#wechat_redirect)

[Kimi Hosted Agents 正式发布：Harness as a Service](https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247487927&idx=1&sn=6a811d29568ba749ef866f908d1b8d1c&scene=21#wechat_redirect)

[Kimi 发布游戏开发与创意工作解决方案](https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247487910&idx=1&sn=77f860453cdfbb0fb6080903fd863c24&scene=21#wechat_redirect)

[Kimi 发布金融行业解决方案](https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247487594&idx=1&sn=514dc0f6f8ed91229f01466164d7087f&scene=21#wechat_redirect)

[让前沿智能抵达「最后一公里」](https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247487494&idx=1&sn=9fc28b464eb6cb7fb24d7bde34b5ea0d&scene=21#wechat_redirect)

[法律行业为什么都在用 Kimi K3？](https://mp.weixin.qq.com/s?__biz=MzcwMjM3ODEzOA==&mid=2247487437&idx=1&sn=a38899efbe813cf7732f9f7d20dae94e&scene=21#wechat_redirect)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3b77f20d&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzcwMjM3ODEzOA%3D%3D%26mid%3D2247487982%26idx%3D1%26sn%3D7a560111ce7ded7173c6fdea94a6fa79)
