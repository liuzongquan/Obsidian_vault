---
title: "FSD v15 与 Optimus 共用世界模型， 特斯拉复用了什么、又绕不开什么"
source: "有新Newin"
category: "综合"
score: 80
published: "2026-11-24T15:11:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503247&idx=1&sn=302e39172655b6bd639bce8d528149c3"
tags: ["FSD v15", "世界模型", "Optimus"]
---

# FSD v15 与 Optimus 共用世界模型， 特斯拉复用了什么、又绕不开什么

分析特斯拉FSD v15车端小型世界模型生成实景视图，通用视觉编码器由FSD、Robotaxi与Optimus共用，关键干预率改善25倍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503247&idx=1&sn=302e39172655b6bd639bce8d528149c3)

## 内容

原创 有新 2026-11-24 15:11 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=712cd3ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FPQ3MNFbl39ebudWyMpsWNUIrQVQ5iawx54wZ8aaeseySmGntjcTib1yCXwhwUaSKMeo06AYoiav9iadYb39fydgWXuS02FloWwlg2gS4s4r0HVk%2F0%3Fwx_fmt%3Djpeg)

前几日，特斯拉开始向北美早期体验用户推送监督版 FSD v15.0.1。新版增加了实景视图。驾驶员可以从车身上方的虚拟视角看到周围道路，屏幕也会标出系统准备驶入的车道和选定的车位。马斯克在 X 上转发了一段 FSD 绕过路面断枝的实车视频，称它是「现实版 GTA」

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4a4f21a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPQ3MNFbl39fiaBLf3LFLZWpYF7GHh9VuGEO7jpsazrwsf6egVLGmzFibqljbjpBe9gnLqV83NTIbPG1oJeGrdLfZviapw2UW35QVezA0JYxxkQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8935a3d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPQ3MNFbl39cKBuPdz4R65GKGWwliaR9LbN3xicRES7WrGn4d8UPuujDfW8QeGZ2AuEAl04JB9ldicOGrAUSpzjhKEQv1oOha4ca8SrmfnKWAEo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

“真正的问题，永远只存在于现场。”——大野耐一《丰田生产方式》

前几日，特斯拉开始向北美早期体验用户推送监督版 FSD v15.0.1。新版增加了实景视图。驾驶员可以从车身上方的虚拟视角看到周围道路，屏幕也会标出系统准备驶入的车道和选定的车位。马斯克在 X 上转发了一段 FSD 绕过路面断枝的实车视频，称它是「现实版 GTA」。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89f477d7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FPQ3MNFbl39fvGF1FjGHFDDOibhkWEdHPZyAtRrFS9vJYlYY6TFIM2W5icJGiaKURCg2ibkIm69iczF718TNUSpx8hh3uE1WdI3mGc7Snaxlp701s%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这幅俯视街景由运行在车机上的小型世界模型实时生成。多路摄像头的画面先经过通用视觉编码器，同一组特征再送进两个模型。约 30 亿参数的驾驶模型用它决定转向和加减速，约 10 亿参数的生成模型用它更新中控屏上的街景。

马斯克在推送次日披露，生成分支占用 AI4 上半个 TRIP 加速器，每次输出 8 帧、帧率为 36 帧/秒的视频片段。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f05708bb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FPQ3MNFbl39cve8bxMLKwhuwtOlRibxf7wXHtywDvBRIhmavOTz7M55EUnNiaPH0etXJuOCY6eI7KIkL2x8bRnmrE2XsaIybNxeYXrGr9vJcv4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

图 1　FSD v15 的实景视图与触屏交互。截自特斯拉发布视频。

把这次更新和 Optimus 连起来的是通用视觉编码器（UVE）。特斯拉在更新日志里说，升级后的编码器用数百万段互联网视频训练，由 FSD、Robotaxi 和 Optimus 共用。

车端对坑洼、积水和路面杂物的检测也有改进，特斯拉报告的关键干预率改善了 25 倍，工程师 Phil Duan 称这项 v15 与 v14 的比较涉及数百万英里的车队数据。

训练环节还有一处共用。马斯克提到，特斯拉用一套规模更大的世界模型生成合成数据；特斯拉工程师 Julian Ibarz 随后补充，自动驾驶与 Optimus 团队共用这套模型，它还用于辅助机器人的三维标注。

目前弗里蒙特已经开始生产 Optimus，早期下线的机器按计划先用于采集训练数据和开发功能，对外部企业的交付则预计要到 2027 年底前后。视觉和仿真工具可以共用，但认出零件后怎样稳定地把它抓起来、放到指定位置，还得让机器人自己练。

# ▍感知与仿真的合流

车端技术向机器人迁移早于 FSD v15。早在 2022 年 AI Day，时任 Optimus 工程负责人 Milan Kovac 就展示了将 Autopilot 的占用网络移植到机器人原型机上的做法——机器人通过摄像头判断周围哪些三维空间被物体占据，团队同期还将机器人的步态控制代码接进了原本用于汽车的模拟器。

Kovac 当时交代，网络可以沿用，训练数据仍需为机器人重新采集。那一阶段省下的是重新搭建感知网络和仿真工具的工作，机器人进入室内后能看到什么，还要另外采样。

2025 年年中 Kovac 离职后，特斯拉 AI 软件副总裁、FSD 负责人 Ashok Elluswamy 接管 Optimus。几个月后，他在技术文章中给出了一项新的复用实例：用录好的道路视频测试驾驶模型，一旦模型选择提前变道，工程师就需要新路线上的画面；而特斯拉的神经模拟器可以根据动作生成下一刻的场景。

公开演示连续运行了 6 分钟以上，同步生成 8 路摄像头画面，每路每秒 24 帧。同一篇文章也展示了特斯拉用这套视频生成模型模拟 Optimus 在工厂里行走。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1541d116&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FPQ3MNFbl39fW3b7h6k4M3zFckkmP3S9HqxQgv8ZCzEb9rRdAXhLiaI9icZUjxCnT9Ke5lqGfdARyZvYtQA1ib0js8br5Qhq2TpiczgfLunQyHq4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

图 2　Optimus 在神经世界模拟器里行走。截自 Elluswamy 2025 年技术文章所附演示。

到 FSD v15，复用进一步扩展到了通用视觉编码器。车队视频主要记录道路运行，互联网视频则提供了室内场景以及人怎样拿取和操作物品的画面，让编码器有机会接触道路以外的环境。

特斯拉确认用了数百万段互联网视频，也确认三端共用编码器。但这些工具解决的仍是输入端与环境模拟，到了动手操作环节，机器人还得面对另一套物理约束。

# ▍机器人必须自己学的动作

对于一台要伸手拿工件的机器人，仿真需要回答的问题是：手碰到工件后，工件会怎样动。在近期的机器人学习会议 CoRL 上，特斯拉技术负责人 Patrick Cho 把「物理准确性优先于视觉画质」放在了演示页首条。

他将世界模型要学的内容分为两部分：环境怎样变化，可以从通用的真实世界数据里学；机器人自身怎样运动和响应，必须先用人类数据起步，再用真机数据细化。同一页演示文稿上，特斯拉还并列写出了扩大 Optimus 制造规模。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=53c58748&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPQ3MNFbl39fgfmQfcYz5dMULl80C7G0icibzze1SacFc6NfYjbvut50ic2e6eXkO6fNBV4MGPFkTbkKYLHKWnPhGAl9ia0P3aG7wibnNg7flibhKU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

图 3　Patrick Cho 在 CoRL 2026 介绍环境数据和真机数据的分工。

 Cybercab 提供了一个参照。尽管它的开发主要借助 Model 3 和 Model Y 的车队数据，但由于换了新底盘，特斯拉仍不得不给部分测试车加装方向盘和踏板，专门采集底盘校准的驾驶数据——马斯克和 Elluswamy 在近两季的财报电话会上先后证实了这一点。已有数据能帮模型应对路况，新底盘对转向和制动的响应还得实测。

放到人形机器人身上，差别发生在手碰到工件之后。在特斯拉此前发布的一段工厂演示中，Optimus 从纸箱取出一根 Model X 悬架连杆，放到推车导轨上。找准连杆和导轨的位置靠视觉，夹住以后工件会不会滑、碰到箱沿又该怎样调整，要在真机上试。

比如，模拟器如果高估了手指与金属之间的摩擦系数，仿真里提得起来的连杆，到了真机上可能会滑落。马斯克曾解释过这种分工：大量练习可以在仿真里做，再用真实机器人执行不同任务，找出模拟与实际的偏差。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ec735d55&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPQ3MNFbl39fgDP7SZJhlwoVr9CxEnjvbWaMdtiaYUImdu4Ae7IibCMwNak0bxcsTW8zPAkuicDpXBfqicfvZA6vtbBuknezkyjyxjOuC9sdk3KQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

图 4　Optimus 取出悬架连杆并放到推车导轨。特斯拉于 2025 年 5 月 21 日发布。

这段演示发布时，Kovac 曾提到，团队已经能把从人类第一视角视频学到的部分能力迁移到机器人上，更快启动新任务的训练，但接下来仍要通过仿真和真机练习提高动作的可靠性。

Elluswamy 后来也在财报电话会上解释，Gen 3 的手要接近人手的功能和灵巧度，一个用意就是让机器人更容易从人类动作中学习。

为此，特斯拉设有专门团队采集高质量示范，用于模型后训练。在弗里蒙特，采集员要按规程行走、操作物体，岗位要求每天能步行 7 小时以上，携带最多 30 磅（约 13.6 公斤）的设备。弗里蒙特工厂和 Milmont Academy 的采集由专人统筹，采用双班制。

示范给了机器一个起点。在此基础上，特斯拉正在搭建一套强化学习流程，让 Optimus 在仿真和现实里反复尝试，用成功和失败的结果继续训练。

还是以取连杆为例，示范给出伸手、夹取、放置的顺序，机器人可以在仿真里试不同的摆放位置，再到真机上验证能否夹稳、滑脱后能否重新抓住。马斯克估计，要把这种练习做大，特斯拉得先造约 1 万至 2 万台 Optimus。

弗里蒙特的 Optimus 产线接替了原 Model S/X 生产线，目前已进入早期爬坡，早期下线机按规划将先用于 Optimus Academy 的数据采集和功能开发。按马斯克的预计，弗里蒙特爬到周产约 2 万台至少还要一年，奥斯汀专用工厂也仍在建设中。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8b6ffbe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FPQ3MNFbl39cZeNMic6s0ianx2csPicmPKCLLJrnzE3qicQNicXu3KjGah8tKsvwwgiaDI40m4OicibD5lYkwsW9MbywqRjg6ibOdb5MG6678niagndrPo%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

图 5　弗里蒙特首代 Optimus 产线。特斯拉 2026 年二季度更新，第 18 页。

汽车售出后，特斯拉已经有销售回款，还可以随车队上路继续积累驾驶数据。Optimus 在交付前要积累真机练习的数据，靠的是特斯拉自己造出来的机器。

整机、训练场地和设备要先投入，早期下线的机器也得持续运行和维护。实际投入练习的台数、任务覆盖范围和有效采集量，特斯拉尚未公布。

# ▍灵巧手与算力的硬约束

灵巧手的动作还要和全身控制一起运行。汽车需要控制转向、驱动和制动等动作，Optimus 则要在维持双足平衡、调整躯干和手臂姿态的同时控制手指抓取。正是因为控制自由度更多、任务范围更广，机器人对推理算力的需求远高于汽车。

在下一代芯片的分配上，马斯克明确表示车端会继续用 AI4——他判断现有 AI4 足以实现超出人类水平的驾驶——而今年完成最终设计的 AI5 将优先用于 Optimus，如果进展顺利，预计在 2027 年 4 月前后集成装机。

增加算力，可以给全身控制和多任务推理留出更多空间。但把动作做到手上，还要看机构怎样响应。马斯克曾多次直言，从机电角度看，手和前臂的难度超过了机器人其他所有部分的总和。

工位、线束、门把手和工具大多按人手设计，Optimus 操作这些物体时，手腕要调整角度，手指还要保持夹紧，手腕转动会不会牵动手指，取决于两者之间的机构怎样设计。

特斯拉今年公开的机械手专利申请给出了一种做法：驱动器布置在前臂，拉索穿过手腕带动手指。手腕转动时会改变拉索路径，可能带动原本没有打算动作的手指；专利实施例让拉索靠近腕关节的转轴通过，并在手腕过渡区域改变排列，以减少弯折、摩擦和相互干扰。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89cb110f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FPQ3MNFbl39frF4g1iaI2KWbIE8oHPBYN2LlhK3AcGyRgm4z5oIgINSJDpH2xdyrBnNxhI9QsyqYARml45AADPJpHHWMsnInOsXyy753iaYPxE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

图 6 特斯拉专利申请 WO2026080687A1 图 3。右为腕部过渡区域（198）放大。

驱动器集中到前臂，还要留出散热、走线和装配空间。今年 10 月，马斯克在访谈中将类人灵巧手的制造形容为「难得令人震惊」，他举例说，即便是往木头里拧一颗自攻螺丝这样需要同时兼顾力量与精度的动作，目前也没见过哪款机械手能演示出来。

更现实的约束在于寿命——与能自我修复的人手不同，机器手指上的触觉传感器在反复作业后极易受损。在三季度电话会上，他也再次提到手指的柔顺性、磨损和传感器耐用性，并确认制造、训练和设计迭代在并行推进。特斯拉在奥斯汀招聘的灵巧手制造工程师，负责的正是设备上线、调试及爬坡期的节拍和良率。

手装到机器人上以后，还要看工件挪了位置，它能不能完成同样的动作。马斯克在近期的 TomorrowX 峰会上举例，挪动桌子或苹果的位置，Optimus 仍应能把苹果拿起来，并称特斯拉可能在一两个月内做一次更接近日常使用的演示。

把这个要求放回那段取连杆的演示，变化可以很小：纸箱里的连杆斜放一点，Optimus 就得重新找准抓取位置，把零件提过箱沿，再放到推车的导轨上。下一箱零件送来时，它还得接着做。

在弗里蒙特的工厂和训练场里，这类枯燥的重复正在取代实验室里的单次演示。视觉编码器帮它看清了纸箱和连杆，云端世界模型帮它在虚拟环境里演练过路径，但手腕转动时的拉索张力、手指接触金属后的微小打滑，以及连续作业带来的机械磨损，都只能在真实的工位上一次次暴露和修正。

当感知与仿真都可以从汽车业务平移过来，「看懂环境」正在成为具身智能里最先被基础设施化的一环。真正拉开差距的，是模型之外那笔必须提前支付的制造与训练账：在外部客户买单之前，先造出足够多的真机，把它们放进真实的产线里，用时间与损耗换出稳定。

**✦****精选内容****✦**

**[OiiOii Motion实测：11分钟生成财报动画，13分钟做出科普视频](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503219&idx=1&sn=801232f2668df42b0f1e3775765c33a3&scene=21#wechat_redirect)**

**[史上最大 IPO：Anthropic 募了 813 亿美金，未来十年要花 9009 亿](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503184&idx=1&sn=0b37bf6984d6854250d70428b3cd7d4b&scene=21#wechat_redirect)**

**[一个能拿 79 分的机器人模型，和一个被撤掉的团队](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503176&idx=1&sn=dd7393a3951ee84bbe209e3cde35e37a&scene=21#wechat_redirect)**

**[AI Coding 之后，通用模型开始走进硬件研发](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503174&idx=1&sn=270190652d3b39485eee3daec8185cfb&scene=21#wechat_redirect)**

**[Coding Agent 遭遇物理瓶颈，寰宇元心用“真机与 Fab 验证”打开 AI 产业新增量](https://mp.weixin.qq.com/s?__biz=Mzg3NDkyMTQ5Mw==&mid=2247503156&idx=1&sn=57f8e39526783e0c844c28ab94130ddd&scene=21#wechat_redirect)**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=df26114d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPQ3MNFbl39cWjXFaSNHSSTejrdUeN3GRfDic9HcFgTgrEV9xEExS7B7XDrMMBMETR4ibqIBXbLuNLj5P4lFWQ1vYUBVpL8HBoQkeWkOhcwM0k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9b9b985a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FPQ3MNFbl39d45nB0UrXRrcQic6uEW8ia5SsKAyicRafceHnYnx7aaGrDGJLiaZXX969HMg00BL5xxYj2EkCAWICCXGYlX4nC8riaIT4up2JibXwyc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=e66b317b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3NDkyMTQ5Mw%3D%3D%26mid%3D2247503247%26idx%3D1%26sn%3D302e39172655b6bd639bce8d528149c3)
