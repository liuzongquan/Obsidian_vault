---
title: "如何让世界模型上车？清华、港大、小米、英伟达在 CoRL 上拆解落地痛点"
source: "AI科技评论"
category: "人工智能"
score: 78
published: "2026-11-25T11:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247749930&idx=2&sn=133a08ac8981744a819fe7a144616435"
tags: ["世界模型", "CoRL 2026", "自动驾驶"]
---

# 如何让世界模型上车？清华、港大、小米、英伟达在 CoRL 上拆解落地痛点

清华、港大、小米、英伟达在CoRL 2026探讨4D世界模型用于自动驾驶决策的落地难点。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247749930&idx=2&sn=133a08ac8981744a819fe7a144616435)

## 内容

原创 吴思梦 2026-11-25 11:30 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=df1160b7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafPGElUE1TEXYMOLNibIx5iab5DAl0BlFahnBU9kEe0y6ZJEviaBVTDleoB1A4SwqE7Z1vFQDGsBMBsvforLxOvoEHtOtibianibnV67g%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=815128b2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafNRyzYLMgkKD9oPlPibSlVKxzdp1wmZnSeRKQGIes7L1j0AJBlCN8ONEiceb55YribRnxN872icjMyhMwOkbsuolk8xnXHZEkUyScM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

给世界模型补上“物理与安全”课

    作者丨吴思梦 

    编辑丨张   弛

****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=404aa831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcNFA8C0uVPuQzlZAjS66ZEYbDkdc0DAaC7AvbxPrUmFpdQ5eozPic4tSVCN0YvwfgRX5AIqSHKx8mic2s2a0DjoQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247749930&idx=2&sn=133a08ac8981744a819fe7a144616435)![](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247749930&idx=2&sn=133a08ac8981744a819fe7a144616435)****

过去一年，世界模型在自动驾驶领域最直观的进展集中在视觉生成。模型已经能输出以假乱真的街景视频，推演未来几秒的交通流走向。

但视觉逼真度不等于决策可靠性。把世界模型真正用于自动驾驶，光靠像素远远不够。

在前不久的机器学习顶会 CoRL 2026 上，有一场聚焦驾驶决策的 4D 世界模型 workshop（***Grounded 4D Multimodal World Models for Autonomous Driving Decision Making***）把讨论拉回了更底层的问题。

这是 CoRL 2026 唯一的自动驾驶+世界模型 workshop。

清华大学赵昊、香港大学李弘扬、前小米汽车陈龙、英伟达丁文浩带来了四场特邀报告。长城汽车作为独家高级合作伙伴，也把量产智驾遇到的真实路况、长尾难题带上国际舞台，和海内外研究者一起，推动世界模型从好看的生成，走向可靠的驾驶决策。

从学术界到车企研发一线，研究重心正在从“生成看得过去的画面”，转向四个更难的工程命题——让模型对齐真实的三维物理几何，在仿真里针对性构造现实中采不到的长尾危险，打通从语言推理、动作规划到物理后果的闭环，以及重新建立一套能衡量安全而非单纯衡量画质的评价标准。

四位讲者的切口各不相同，分别从物理表示与仿真路线图、闭环数据分布、车端量产落地，以及推理与奖励模型的协同演化展开。不过指向的趋于是一致的：世界模型的价值，最终需要在行动中得到验证。

AI科技评论按讲者分节整理，引用数据及企业进展均来自演讲与研讨会官网。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**01**

**赵昊：把近三十篇论文铺成一条路**

**▎报告题目：Quo Vadis, Driving World Models?**

主讲人：赵昊，清华大学助理教授

赵昊的报告没有按时间线回顾论文，而是把过去几年的工作拆成四条相互支撑的能力线：理解物理世界的几何与语义、把世界重建成显式可编辑的表示、生成新的事物与交互、学习一个能支持时间推演和以动作作为条件的生成式世界模型。四条线用不同颜色标在同一张路线图上，箭头是概念上的推进，不是论文之间严格的先后依赖。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cde82e92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafMiaF6IJcVuNdd53bgNbO2FkTkVvfPwoclmXheUicSmprPDh4rFqzDQLTs0jFkNhicospTyc5bZa9Qdv15yakY8UWTdza9TsvglDo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

起点是一个朴素的问题。自动驾驶仿真看起来是个专门领域，做的无非是重建道路、渲染车辆、模拟交通、评估策略，但它和具身智能的联系比想象中深。赵昊把智能体要回答的问题归成三个：世界长什么样，这是感知、几何与场景表示；世界接下来会怎么变，这是动力学、交互与未来状态生成；如果我做某个动作会发生什么，这是仿真真正有意思的地方，因为这时候问的已经不是重建或预测，而是反事实的后果。

第一条线都在补“看清”这块短板。LoRD 用局部条件约束的形状先验，让模型在开阔的驾驶环境里补全稀疏激光雷达没扫到的表面；STEPS 把夜间图像增强和自监督深度估计放在一起做，理由是图像质量和几何理解本就不该拆开，还发布了基于 RobotCar 和 nuScenes 的夜间数据集。INTER 是一万多个小时的真实路口数据，用来研究高峰与非高峰之间的分布偏移；MonoOcc 只靠单目图像做语义占据预测；FastMAC 把点云配准提速约 80 倍。

这些工作指向同一个判断：物理几何为从不完整观测中学习提供了结构。赵昊认为，好的世界模型不该只生成逼真图像，它要提供一个环境，让智能体能在这个环境里想象、行动和学习。

第二条线是把世界变成显式的、可编辑的、可扩展的表示，目的是让仿真里的每个元素都能被单独拿出来改。Slimmer 训练时逐步提升张量表示的秩，得到一个可以按需裁剪的辐射场，某些稀疏视角下裁掉高阶成分反而能抑制伪影。CarStudio 把互联网上海量车辆照片映射到一个共享的规范表示上，让车载相机拍到的车换个角度也能用，进而能被插进仿真里移动和修改。无人机辅助的高斯溅射重建引入跨视角不确定性，判断地面视角哪里不可靠，再用航拍补上。SAGS 在测试时做尺度自适应滤波，解决相机拉近拉远或改分辨率时的伪影，可以当插件直接插到已训练好的高斯场景上。赵昊对这类细节的评价很实在：如果模拟器在相机移动时输出不可预测地变化，它就不够可靠，撑不起策略学习和评估。

再往后，工作从“看起来对”走向“物理上对”。InvRGB+L 用 RGB 图像加激光雷达强度做逆渲染：一块暗表面可能是深色材料、弱光照或者阴影，单看图像分不清，激光雷达在不同波长主动照射表面，提供了互补的材料信息，重建出的场景因此支持重新打光和夜间仿真。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=79279129&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafMchKJu6X0ByOWeQViaH60daRz6wYsrMnICqcBIcK8aW3NdtoYT27DaH2NT5qmicvibm9Q9wB62r0svsIS4camWtnpibiajdakQE7jE%2F640%3Fwx_fmt%3Djpeg)

双边网格那篇工作处理行驶中不同相机曝光不一致的问题，把全局外观码和空间变化的颜色变换统一起来；好处不止在画质，不用逼着几何去解释外观变化，几何本身反而更准。Cruise 把这套重建扩展到车路协同，静态环境和动态参与者分开表示，既能渲染车载相机也能渲染路侧相机。到这里，场景表示的目标已经很清楚：同一个世界，应该允许不同的观测者和传感器共用。

第三条线是生成。既然能重建已经发生的，能不能创造没发生的？MARS 问的是神经渲染能不能成为可编辑仿真器的底座，做法是把静态背景和动态前景分开用不同网络表示。ChatSim 用大语言模型拆解自然语言指令，把“加几辆车”“改交通密度”这类要求变成场景编辑操作，这是三年前的工作，那时候“智能体”还没成为热词。

AVD² 用事故视频扩散生成带语言描述的事故场景，Challenger 再进一步，不被动等事故发生，而是主动搜出能把自动驾驶系统逼出漏洞的场景，把对抗轨迹生成和照片级渲染拆开来降低成本。赵昊给这类工作的定位是，模拟器应该主动发现智能体的失效模式，而不是重复那些普通又无聊的驾驶数据。

第四条线把前面的能力收进一个统一的生成式世界模型。UniScene 用占据作为共享的中间表示，先从可控布局生成语义占据，再用它合成多视角视频和激光雷达观测。

赵昊认为这是最关键的概念贡献，一个世界模型应该生成同一个世界的不同观测，而不是一堆互不相干的输出。另有工作把深度和相机位姿预测引进生成框架，用几何变换和光度一致性约束帧间关系，解决“画面很真但相机不按轨迹走”的问题。

这条线最后落到 OmniNWM。它同时生成全景视频、语义图、度量深度和三维占据，保证几何一致；用归一化的 Plücker 射线图做精确轨迹控制，换相机配置也能零样本迁移；最关键的是，生成的占据直接提供奖励信号，用来评价规划决策，把预测和动作接成闭环。赵昊在结尾回到那张路线图：从重建物理世界，到让它显式可编辑，再到创造没发生过的场景，最后问这些能力能不能集成进一个支持决策的世界模型。

他给的方向也很克制：世界模型需要结构化的物理表示，像素装不下空间推理、物体交互和安全关系所需的全部信息；需要生成且可控；需要闭环。长期目标不是造一个只服务汽车的仿真器，而是做一个通用的多模态生成式世界模型，把四维物理表示、三维几何、视频图像和语言放在一起。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**02**

**李弘扬：最后那 20% 是分布问题**

**▎报告题目：Simulation at Scale for Closed-Loop Autonomous Driving**

主讲人：李弘扬，中国香港大学助理教授、OpenDriveLab 联合创始人

李弘扬把报告开在一句产业里人人都懂的话上：最后那 20% 的角落场景，不是靠堆数据能解决的，它是分布问题，不是规模问题。他顺带介绍了由该校参与主办的开环到闭环端到端挑战赛，已有约 50 支队伍、近 200 次提交，分物理智能和 nuPlan 两个赛道，结果计划在研讨会后公布。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=19962fae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafPibXMElRJicEzx2EtibQU8RFqyOqAa42PPJ8STFibfEPwkGreD0iaMMZkVMn9ft2aib553ZHPN9iay68OaNUN25ccd55UWL8Dwpia55SA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

他反复强调一个区分：开环误差低，不等于能安全闭环行驶。一个策略可以把人类驾驶轨迹拟合得很准，但一旦自己的动作改变了未来的观测，它就可能开不安全。所以评价必须放进完整闭环里，让决策、动作依赖的观测、再决策连起来跑；同时要考虑算力和显存预算，因为参赛的大多是学生。

这场报告的核心是 World Engine。它把大语言模型那套预训练加强化学习后训练的范式搬到物理智能上，难点在于奖励信号从哪来：真实的失败数据采不到，世界得自己构造反馈。整个引擎分四步。发现，在基准和真实世界里找出失败发生在哪；重建，用三维高斯把这些失败场景高保真重建，真实世界变成一个可编辑的环境；合成，生成现实驾驶中不会自然出现的对抗变体；训练，在这批针对性数据上做强化学习，把模型缺的东西补上。

李弘扬给的数字是，真实分布里安全关键事件约占 10%，经过数据引擎重采样，生成数据里这类事件占到约 70%。

支撑这套流程的是两个部件。一个是 MTGS，多轨迹遍历高斯：同一辆车从 A 点到 B 点可以走不同车道，几何不变轨迹不同，同一场景就能衍生出大量数据，他们在超过 12000 个重建的真实资产上做遍历。另一个是行为模型，一个基于扩散的多智能体生成模型，给定场景上下文和历史状态，为周围所有车辆生成保持相互一致的未来轨迹。

李弘扬的着眼点是交互：一个场景建得再真实、再精确，也不够拿来训练。真正要紧的是周围的车会怎么动，它们的动作能不能逼出自车的问题。

效果的口径要单独说明。据他现场介绍，这套流程已在真实车辆上验证，他与整车工程团队合作，在上海跑了约100 英里；在超过 8 万小时的真实驾驶日志上，碰撞率下降超过 45%，与行人、骑行者的碰撞下降约 50%，切入场景下降约 24%；另有一次约 200 公里零接管的道路测试。

报告后半段转向另一个问题：如果闭环仿真这么有用，能不能直接拿来扩大训练？他给出的判断是，关键数据有价值但不可扩展，真实世界数据可扩展但缺少关键事件和专家动作，而世界模型正好补这个空。他用一项把多个专家模型集成起来的工作，在 NAVSIM v2 上拿到第一。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51231af6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafN7qPnw9SNsCtMBQickEpUXqP7eA4iaaibTDvOrzUqf1HL8vqc2bm6icpUxt5BJmLib6Q0MgkTN8UHlTFbqczXUFhpvhebJHSOymwmA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

他强调，一百万小时的仿真数据本身不是重点，如果全是简单场景，堆再多也没用；仿真真正的优势是可以操纵周围车辆的行为。问答里他还补了一句保留：仿真后训练有用，但微调时仍要掺入真实世界数据，针对具体情况做修正。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**03**

**陈龙：把世界模型装进车里**

**▎报告题目：Grounded 4D Worlds for Driving Decisions: An industry perspective**

主讲人：陈龙，前小米汽车主任科学家

陈龙报告的视角是产业。他先用自己近十年的经历铺陈：从 Lyft Level 5 用车队数据预训练规划器，到 Wayve 做端到端驾驶模型和第一个在伦敦公共道路测试的闭环视觉-语言-动作模型（VLA）Lingo 系列，再到 2025 年加入小米，把 VLA 和世界模型带向量产，最近又联合创办了一家机器人公司。贯穿这些经历的问题只有一个：怎么帮端到端策略更好地理解世界，并把这种理解变成更好的决定。

他给出的诊断是，端到端模型从数据里直接学驾驶行为，扩展能力强，但它是黑盒，意图难推断，在训练里没见过的长尾场景会失效，而且很难评价；危险动作的数据根本采不到，模型也不知道怎么纠正。两个方向由此而来：语言负责表达意图、解释行为和在长尾场景里推理；世界模型负责探索替代动作和情境，检视可能的后果。

他把世界模型用于决策的方式分成四类，并且明说这些方法可以叠加，产业里真正要算的是在有限资源下哪种组合更能改善行为。第一类是先把世界模型建好，能从图像序列里重建、编辑、随机化四维场景；第二类是给策略更强的空间理解，用几何特征或监督信号；第三类是把世界预测和动作放到一起学，也就是世界-动作模型；第四类是把世界模型放在策略之外，用来生成训练数据或在运行时纠错。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6dda3ab4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafN4Trc78lWMQicRWHIRLCKiaVKdOiaNw5E9XPXA0MkibfC3ia3ssv57z2xYgTjgHDqsNFw3w0C19cdds5N9UjE5WtqazMRsSXp1bzIM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

第一类的代表工作用前馈网络从无位姿图像重建动态四维场景，输出显式的、可编辑的高斯表示；另一项与香港大学团队合作的工作能对现有场景做删除车辆、改变车辆位置的编辑，这对长尾和危险场景意味着受控的变量可以一个个试。他还提到把重建和生成放进同一框架的做法：用重建保证几何一致，用生成模型补视觉质量和场景想象力。

第二类解决的是VLM不擅长三维几何的老问题。SpatialLM 用深度和相机位姿监督帮模型学几何，通过零初始化的投影层把空间特征送进语言模型，避免破坏原有的语言分布。VGGT-Drive 用一个冻结的几何模型编码多视角特征，再由几何桥接模块把这些特征送入语言模型。“学得密、用得稀”那篇工作用视觉、语义、深度多个教师监督隐 token，训练时稠密的头塑造表示，推理时只留紧凑的 token 做决定。

第三类的共同思路是让预测跟着动作走。SparseOccVLA 把占据预测和规划放在一起学，一个分支预测未来占据，另一个给候选轨迹打分；DriveWorld-VLA 先学动作和鸟瞰图状态的联合表示，再微调世界模型，让它对提议的动作给出响应，用预测出的未来去评价和修正轨迹。同一个起点，刹车和前进应该给出不同的未来。对于要控制推理时间的驾驶任务，他给出的一类做法是训练时挂多个解码器做语言思维链和图像想象，推理时把解码器摘掉，只保留隐状态作为一种隐式的思维链。

第四类放在策略之外。在一个机器人抓取工作里，模型在抓取前先想象未来画面，看着有风险就回退，重新想象一次成功的抓取，把这段想象转成纠正动作；基座模型保持冻结，纠正模块单独训练。与香港大学合作的一项工作更进一步，只在训练数据里做文章：从一段已记录的轨迹出发，加入扰动或从反应式场景里规划出恢复路径，纯靠数据增强、不改模型，就在 NAVSIM v2 榜单上拿到第一，而且能画出随仿真数据增加而上升的规模曲线。

陈龙的终点是自博弈和自我改进。他点出两个迁移鸿沟：**一个是观测鸿沟**，相机策略要处理视角、遮挡和没见过的东西，生成的观测必须和几何标定、时间对得上；**另一个是行为鸿沟**，仿真里的车可能总是让行，而真实司机不会，画面再真也修不了交互问题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a359584&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafMLtd6Ye5hHe0AfhyQVm4xyV255vZmm9EJD7qa8rXWwee2icDpibS8cVmuhyuicicpRTZd0bdCz6X9XlAOFybs47ofyhibhkxXBAFu8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

他提醒，在训练世界里赢下来的策略，只有在留出的真实场景上同样有效才算数。把失败场景重建成可编辑场景、干预生成新经验、评估筛选、再蒸馏进下一版策略，这个闭环他称为长期研究目标，目前各块组件已有工作，拼起来仍未完成。

在问答里，他被问到语言在视觉-语言-动作模型里到底扮演什么角色。他的回答偏工程判断：在部署中，语言最有用的是长尾那最难的 1%，以及需要读懂文字的场景，比如写着不同内容的交通标志；驾驶里的思维链不是语言模型那种长篇推理，而是几个词对意图的描述，因为路上没时间生成大量语言 token。

低层的动作和几何，他更愿意交给 WAM。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**04**

**丁文浩：把推理、动作和后果连起来**

**▎报告题目：Toward Grounded Autonomy: Connecting Reasoning, Action, and Physical Outcomes**

主讲人：丁文浩，英伟达 ASPIRE 团队高级研究科学家

丁文浩从开源平台讲起。他把团队这一年多做的东西称为一个生态系统：开放模型、开放仿真、开放数据集。最新放出来的是 Alpamayo 2 Edge，一个 20 亿参数、能在车端跑到约 10 帧每秒的小模型，输入包括历史轨迹、车身相机视频和导航文字，还能回答驾驶相关的视觉问答。据他现场介绍，发布前两天已有一些公司把模型放到车上做优化尝试；代码、权重和推理示例都已放出。模型从 Cosmos Reason 系列出发，注入动作模态后做领域微调，再经过开环和闭环强化学习。他展示的闭环成绩里，强化学习把连续无事故距离推到约 15 英里量级，把驶出路面和碰撞压到很低的数字。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bf43049a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafNfMd9YBEzJOib7oHTU5wlhsL4RMvZt6hT0Tg97vA77UZVFUic4icOF1QBUJWROCKFpkwQWhnllMUXhJwxTnV6PGuuIfeOcz1UgY0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这个生态关心的核心关系只有三个：推理、动作、物理后果。他用一张图把它们串起来：观测进来，经过世界模型和推理策略，输出动作规划，世界模型再想象这个动作之后的未来；另一条支路上，奖励模型或验证工具检查策略好不好。他介绍的三项工作各自接住其中一段。

Ground-Act 处理的是推理和图像对不上。通常模型看到前车刹车，会在思维链里写“前车正在刹车”，然后规划减速，但文字和图像里的那个物体并没有绑定。他们让模型在推理文字里给物体打上实体 token，再从图像里取出对应的实体状态池，把两者连起来，用这个对应关系去修正规划，让语言和画面更一致。在闭环评测里，他们主要看碰撞率，完整方法的碰撞率最低，去掉实体对齐环节会明显升高。

Verify 处理的是奖励模型会僵住。做监督和强化学习时都要用验证模型筛数据、当奖励，但这些评判模型通常是冻结的。冻结的评判模型有两个麻烦：策略很快摸到它的上限，再练也提不动；更糟的是会出现奖励作弊，策略学会讨好裁判而不是真的开好车。

他们的做法是让评判模型和策略一起进化：左边一条策略改进回路，评判模型不需要标准答案就能给反馈；右边一条评判模型改进回路，用人类反馈针对观察到的失败案例把裁判往上推。三轮迭代下来，评判模型和人类判断的相关系数逐轮上升，超过了用 LingoQA 任务做的基线；策略的推理分数也从 60 分上下往上走，不过轨迹环境的提升逐渐饱和，他把这归因于任务难度和模型规模，认为持续指数式提升并不现实。

第三项工作补的是生成视频和动作之间的错位。常规扩散训练给视频加噪、给轨迹也加噪，但给轨迹加噪会改变自车的走向，给视频加噪却只改变像素、不改变相机视角，两者于是对不上，模型生成的未来动作和画面经常打架。他们的解法是从闭环仿真里拿反事实数据：既然改了动作就该换一个相机视角，就用不同动作对应的视角变化去配成对的数据，让去噪过程学到真正的对应。架构上还加了其他交通参与者的动作 token，因为自车动作改变时，别人的行为在画面里也该跟着变。这样一来，如果下命令让前车停下，视频里那辆车就会停在离自车更近的地方，正好用来构造前车急刹这类安全关键场景。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d7581b9e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafNkiaEIngMyJ0deS2DuSbPOoR5vddwa7rkRhcNricD7ABSLcNVQunooDibOyBqD5icvm9B2MQXBRRb3vQNqp5wzDvIMrXDTu3FrGd4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

报告最后，他把这套东西从车往外推：推理式自主不只服务汽车，还要覆盖长程机器人任务、户外与越野场景，以及人形机器人。他提到前一天在展台做过一次人形机器人演示，任务不难，但反复执行很稳，这个方向还在早期。

workshop地址：<https://arlo0o.github.io/Grounded-Driving-World-Models_Workshop/>#top

**NeurIPS 2026 即将召开，欢迎参会的研究者、学生，以及关注 AI 前沿进展的读者加入我们的交流群。**

在这里，你可以认识同行、交流研究，分享**招生信息、科研合作、约饭、投稿、组队参会**等，寻找潜在的合作伙伴。

大会期间，我们也会持续带来**现场报道速递、嘉宾演讲解读、前沿方向梳理和论坛精华**。

**会场见，也在群里见。**

**📌 进群传送门：** 扫码进群或添加微信szhsn610，备注：NeurIPS+单位/学校+姓名+方向。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2528cb2c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F1oVyzQw6UI1icPsVn6LwYQVpwvcFk84P3xUibkIkjZdRSPmh3UBk37fYlBWebIN9ZyH40xXGvicpNI1d1jKZeETBZJO25Ujl21fRotPyk6lAwM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7413f62f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafONMxK1ppe7Nb47YYtgNGO8cR8pN7TaXj5F9bJpfzEgN8ZHyGvKIEETQbwS6xiaok1zn4Z23tEK6T4Af2bzWRXGTiaz3hW1ePW1U%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b1f1d5c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafMh959giaIZll8wtB1LuAakORBw8drvsRcB95ec6nzje23D7JEfnCFMR6MGg4r8OwmibRlMbicmxnnG9kg8cjZSsgW6dj9Kwqunjw%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

//

推荐阅读

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2ebafde5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafNlTq1T7yIqj8rWPViaPfbQgGDicYsZBvibfrZiaxgSCic0Q9LWlhvAwrP1awgiaXbF42NQ9EaEUiajb5mQ1iaNTCBBZaTm2kpbnibaX76U%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247748903&idx=1&sn=d2bbec8e2efc7dec8084f7c9d192f02a&scene=21#wechat_redirect)

[SuperMimic 众望所归摘得 CoRL 2026 最佳论文：单卡 3 小时训练，GPU 小时数降低 1000 倍](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247748903&idx=1&sn=d2bbec8e2efc7dec8084f7c9d192f02a&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf76eafb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafOX9Nicj5lQjiaaNnDLMJsahfibjoPoVSO4CPQCcneefW08CIw1eziaiaZvRTuWOsAkSDdT3Rvia4BbZ0wEuOJqdVYxWJibnXKsFVfdUM%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247748704&idx=1&sn=28f5e4dcb815a399be5c177f64da458f&scene=21#wechat_redirect)

[英伟达发布机器人基模GR00T 2，12月开源，Jim Fan：机器人要有自己的System 1 | CoRL 2026](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247748704&idx=1&sn=28f5e4dcb815a399be5c177f64da458f&scene=21#wechat_redirect)

# 未经「AI科技评论」授权，严禁以任何方式在网页、论坛、社区进行转载！ 公众号转载请先在「AI科技评论」后台留言取得授权，转载时需标注来源并插入本公众号名片。

[阅读原文](https://www.gairdao.com)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=ddd93833&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA5ODEzMjIyMA%3D%3D%26mid%3D2247749930%26idx%3D2%26sn%3D133a08ac8981744a819fe7a144616435)
