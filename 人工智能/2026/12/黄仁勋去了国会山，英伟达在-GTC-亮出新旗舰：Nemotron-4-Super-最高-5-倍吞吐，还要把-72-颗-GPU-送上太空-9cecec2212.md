---
title: "黄仁勋去了国会山，英伟达在 GTC 亮出新旗舰：Nemotron 4 Super 最高 5 倍吞吐，还要把 72 颗 GPU 送上太空"
source: "AI前线"
category: "人工智能"
score: 86
published: "2026-12-02T12:27:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669908&idx=1&sn=dc63fd6d4df82d1c0fa63a32ecbc4d4c"
tags: ["Nemotron 4 Super", "5倍吞吐", "英伟达GTC"]
---

# 黄仁勋去了国会山，英伟达在 GTC 亮出新旗舰：Nemotron 4 Super 最高 5 倍吞吐，还要把 72 颗 GPU 送上太空

英伟达GTC发布Nemotron 4模型家族，Super面向编码与长时Agent，吞吐最高达对照5倍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669908&idx=1&sn=dc63fd6d4df82d1c0fa63a32ecbc4d4c)

## 内容

原创 冬梅 2026-12-02 12:27 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=79068e0e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm7JUZHXzQ3ZgSX0MjOQty3BibkwSe17bniao45oUUflZrrPbG6aVxXgOe18j2gviaIiamxeb6eHUicxqt3eqfs4Xu8ZkabRYyeN4OoA%2F0%3Fwx_fmt%3Djpeg)

黄仁勋缺席的 GTC，英伟达亮出两张牌：5 倍吞吐的旗舰、替 Agent 拿主意的 8B 小模型

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c773c8c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm7Kf1N8BSIic6uNqlyNhqkicee2de7HGXOUk0lZYntexz6Oh6EaRhfHzqzB970ERcnSKuZBicHs2NSicn8EbvDiccy8WthMdicFpdysQ%2F640%3Fwx_fmt%3Djpeg)

作者｜冬梅

12 月 1 日，华盛顿。黄仁勋原本要在下午两点登上 GTC 的舞台。等到直播开始，他的主题演讲已经从公开议程上撤下。当天，这位刚刚重返英伟达 CEO 岗位的创始人在国会山接受闭门问询。GTC 的直播照常开始，接过话筒的是英伟达负责算力、企业 AI 产品、开放模型和物理 AI 仿真的四位高管。

超大规模计算与高性能计算副总裁兼总经理 Ian Buck 打头阵，讲算力基础设施；企业 AI 产品副总裁 Justin Boitano 接着讲 Agent 安全；开放模型与软件副总裁 Kari Briski 负责公布新一代模型；最后由物理 AI 仿真副总裁 Rev Lebaredian 收尾，展示机器人和工业应用。

直播进行到第三部分，英伟达开放模型与软件副总裁 Kari Briski 揭晓了这次大会最受关注的模型更新。

英伟达更新旗舰模型家族，最高吞吐量是现在的 5 倍

Briski 介绍，Nemotron 4 是一个面向长时间运行的编程和企业知识工作 Agent 的多模态模型家族。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b127705a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm4jbjzPWJH8fQVNxZqt9fSeljxibHzkEkLWs6GYIEufic1VCbvwd5pZ4qlVlQpdSrq7zYWykpGy4wVXcHdxLIY4h5DkuPSTcHQMQ%2F640%3Ffrom%3Dappmsg)

英伟达把 Nemotron 4 的三档模型分别指向复杂规划、专业工作流和高频常规任务。首发的 Super 处在中间，面向编码、企业知识工作和持续运行的 Agent。Ultra 和 Lightning 分别覆盖更复杂的推理、规划，以及大批量的例行任务。**Super 将在 2027 年初率先推出**，Ultra 和 Lightning 随后跟进。英伟达称，在编程、数学和多语言基准测试中，Nemotron 4 Super 的吞吐量最高达到对照水平的 **5 倍**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=edc12ebe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlYDricib2fsm4eT5pFIOjJhNDiaKq7vF3KKGEl8BLTsoY4ibbT0dO3OMvAJnicMpdqiaI9wEq4icGrBAm8oJqpy7P8iao2PddtWqy4K7HF489sRUic2I%2F640%3Ffrom%3Dappmsg)

三档模型的差别，可以放进同一项编程任务里理解。

假设 Agent 要给一个老项目升级依赖。梳理跨模块的兼容性问题、决定迁移顺序，属于复杂规划。修改代码、运行测试，再根据报错反复迭代，是需要持续推理的专业工作。至于给日志分类、提取固定字段，则是可以批量处理的常规步骤。三档模型给部署方留下了按任务分配算力的空间。

Super 最值得关注的技术线索，是它如何处理**越来越长的上下文**。一个编程 Agent 在第一轮可能只需要读几份文件。跑到第二天，手里已经攒了测试日志、工具输出、修改记录，还有被它推翻过的几套方案。

Briski 在台上提到，新架构采用**稀疏注意力**，让模型把计算更多地用在当前相关的内容上。英伟达在公告里给出的目标也很实际：上下文增长之后，Agent 仍能保持较高的运行速度，同一块 GPU 还能服务更多用户。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=764987c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlYDricib2fsm5fmJWY45XzbhyuRyyu43FiaaXMgZDWaRnMfuH3XBJFj6Qiagl3VtBgFA6aPiaq9neO6aNq3zD8ZibuVlEJpSqrmg3xHsVhrqicndj8%2F640%3Ffrom%3Dappmsg)

80 亿参数的小模型，负责判断什么时候该用大模型

介绍完 Nemotron 4，Briski 在台上又抛出一句：“**Stop overthinking.**”她说的是另一个新模型 **Nemotron 3.5 Decision**。它属于 Nemotron 3.5 系列，它只有 **80 亿参数**，负责替 Agent 做那些频繁出现、选项明确的小决定，它**也是 Nemotron 家族首款专门做决策的模型**。Briski 给出的推出日期是 **12 月 15 日**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d652a2b0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlYDricib2fsm6QFs6JLx2Y4j6L6rD1SMIDlokkTMjghOH7ORWEZv2oYnLicjgic86IKj468BCBiaRyBSDoibhzsY8qQ34NjHTvsedDn6diao6UsKFA%2F640%3Ffrom%3Dappmsg)

这款模型擅长**在给定的选项中做选择，例如**收到一份客服工单，它可以先判断它属于退款、物流还是售后。一个编程 Agent 卡在某一步，可以先选该查日志还是搜索代码。遇到更复杂的请求，8B 模型也可以判断是否把任务交给更大的模型或人工。企业能用真实工作流里的样例对它做后训练，把自己的分类、工具选择和升级规则放进去，再选择本地或云端部署。

Decision 和 Lightning 的分工也由此变得清楚。**Lightning 面向高频任务的执行，Decision 面向执行前后的选择。** 比如，Lightning 可以从一批工单里提取订单信息，Decision 可以按预设选项判断下一步该走普通退款流程，还是转人工复核。对这类系统，省下来的推理开销还要和错判之后的返工成本一起算。一次低成本的分流如果把任务送错了地方，后面可能要用更多模型调用来补救。

Nemotron 4 的合作伙伴名单，也透露了英伟达这轮研发在收集什么。**Mistral、Nous Research、Perplexity、NAVER、H Company 和 Baseten** 参与开发，提供数据集、Agent 运行轨迹、训练环境和领域知识。Cognition、Databricks、Cartesia 等公司也加入了 Nemotron Coalition。对于编程 Agent，运行轨迹尤其重要。一条完整轨迹能记录 Agent 先查了什么、在哪里卡住、如何根据工具返回的结果调整下一步。这些材料可以用来训练模型在任务中间做出更合适的选择。

英伟达还披露，CrowdStrike、微软、Rockwell Automation 和 Salesforce 等合作伙伴，用自有数据对 Nemotron 系列模型做后训练，在各自任务中报告了**最高 60% 的准确率改善**和**最高 3 倍的推理速度**。这些是已有 Nemotron 模型在合作场景中的结果。

企业用自己的数据改完模型，还得重新验一遍。英伟达为此宣布了 **Model Risk Bench**，基于与微软等合作伙伴开展的风险分类工作，覆盖数据保护、网络安全、人机交互、内容和偏见等方面。Briski 在台上说，首批包含 **65 项以上评估**。企业可以用它检查后训练带来的风险变化，再针对发现的问题做调整和复测。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73b388ff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm67ySyibrnqDxSRgTmiaj7F6Buibbc5w0IJkicicr5NED6cibVlZSAnd4vmk1LRZSLo39qhsLwBzwsQ3ZaibI5y4OiaYv4EibbgQibia6SCp4%2F640%3Ffrom%3Dappmsg)

英伟达也用同一份公告更新了几款面向行业的开放模型。

它们有不同的输入和输出，恰好能说明企业为什么会需要专用模型。**Kumo Transaction** 从结构化业务数据中做预测，适用于支付失败、交易欺诈和推荐等场景。**GR00T 2** 则接收指令和机器人状态，输出下一步动作，可以从人类示范中学习并把技能迁移到不同机器人本体。**Alpamayo 2 Edge** 把自动驾驶中的导航能力扩展到工业车辆和移动机器人，其中机器人版本为 **20 亿参数**。

机器人学新动作，英伟达亮出“五次示范”

最后一场演讲，**英伟达物理 AI 仿真副总裁** Rev Lebaredian 把同样的思路带到制造业。

他介绍了基于 NVIDIA Cosmos 的开放动作模型 **GR00T 2**。模型可以接收指令、图像和机器人状态，并预测下一步动作。会上最抢眼的数字是，英伟达称预训练模型可以用**五次任务示范**做后训练，并在该任务上达到 **95% 成功率**。这个数字对应演讲中的任务设定。工厂更关心的是，换了工件、光照或机器人本体之后，需要补多少数据，才能把成功率拉回同一水平。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6799a94&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm6rjRw80czcTicEUjnyibjUh8YGCFQMorOhFdbb8HFszPcMsdDadZTCWyCZzG4KgKy3z6qGMBCZ7LmOlZQt596wcmmDJDpEXYicBI%2F640%3Ffrom%3Dappmsg)

同场发布的 **Alpamayo 2 Edge**，把源于自动驾驶的端到端导航能力扩展到农业、建筑、采矿和物流等场景。现场还演示了用 Isaac Lab 和 Newton 在仿真中训练、评估机器人技能，再迁移到实体机器人的流程。机器人进车间之前，企业要反复验证它能否在不同条件下完成同一个动作。英伟达的产品因此也延伸到了训练、仿真和部署环节。

**此外，Rev Lebaredian** 介绍了机器人全栈安全系统 **NVIDIA Halos for Robotics**。它瞄准的是机器人进工厂之后的一个具体问题：当工人突然走进作业区域，机器人能不能及时发现，并按安全规则减速或停车？

“全栈”指的是，英伟达把**传感器接入、实时安全控制、现场感知和送检**串了起来。底层由 **IGX Thor** 提供边缘算力，**Holoscan Sensor Bridge** 接入传感器。软件层的 **Halos Core** 支撑实时安全功能。到了应用层，英伟达还提供 **Outside-In Safety Blueprint**，让系统利用部署在车间或仓库里的外部摄像头补充机器人自身的视野。比如，搬运机器人正载货驶向拐角，车载摄像头还看不到货架另一侧的人，场地摄像头可以提供额外的视角，让系统更早判断是否需要减速。

这套系统今年 6 月已经发布。本次 GTC 的新进展是，底层的 **IGX Thor 系统级芯片通过了 TÜV Rheinland 的 IEC 61508 功能安全符合性认证**。对机器人厂商来说，这意味着可以在经过评估的芯片基础上做系统设计。芯片认证覆盖的是芯片，整台机器人还要结合它的传感器、控制逻辑和实际工作场景做评估。英伟达的 Halos 检验实验室负责检查集成并出具报告，最终系统认证由第三方认证机构完成。

一个已经披露的例子是 **Agility Robotics 的人形机器人 Digit**。Agility 正把 IGX Thor 和 Halos Core 集成到自己的人员检测安全系统中，面向仓储、物流和制造等有人机共处的场景。对工厂而言，机器人会搬货只解决了第一步。员工突然进入作业区域时，整套系统能不能及时识别、按规则响应，并拿出经得起审查的验证记录，才关系到它能否在同一条产线上长期工作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=105081f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlYDricib2fsm5o1j9QuK9YjW9o7rqgib6hYSTX1CRaZc5riaz3EtcIxoJPfgTgxXKkfiboNc8GxahJQDCChQveP8Pt9LnMOZTAFObmI9A528YpPc%2F640%3Ffrom%3Dappmsg)

从 Cerebras 到 Anthropic，再到机器人厂商，这场 GTC 透露出的变化是，英伟达争取的已经包括 **Agent 完成一项任务时经过的每一层基础设施**。过去，衡量 AI 服务器常看它每秒能吐出多少 Token。到了企业 Agent，客户还会算另一笔账：一项任务从派发到交付要多久，中间调用多少系统、经过多少次权限检查，最后有多少能在授权范围内做完。这些数字，才能解释企业为什么要为 Agent 再买一套基础设施。

把 72 颗 Rubin GPU 带到太空

这场发布还有一台最容易记住的机器。英伟达超大规模计算与高性能计算副总裁兼总经理 Ian Buck 展示了一台为太空重新设计的计算机。它叫 Kyber Galaxy，由英伟达与 SpaceX 联合设计，沿用了 Vera Rubin NVL72 的计算架构，把 72 颗 Rubin GPU 和 36 颗 Vera CPU 通过 NVLink 连在一起。按英伟达的说法，整套设备的体积约为地面对应系统的三分之一。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=af4de66b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm6xe0Vlc1U3BCxMGsDJLqPNWLcH1NvEbt8zmErQloHFoU7lIA8dDf8ibbniciaW3F19s9ibDiaia0j1ibIiatGibqElDicLugTUDE4icJDf28%2F640%3Ffrom%3Dappmsg)

把机柜送上太空，是这场 GTC 最有画面感的一幕。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=92eacd21&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm5Nt2FNfC8YnQ9XzKxpknu1b16thOtv5BSe8WyicFJ2qicGibL5mlm4Rruk37gWCAQicLsffeXr6GjX5Oriaz6WZZyDricCNDjicKopkQ%2F640%3Ffrom%3Dappmsg)

那到底什么任务值得把 GPU 运到太空去做？

英伟达给出的一个答案是：**处理本来就在太空产生的数据。** 以地球观测为例，卫星拍下图像后，可以先在轨筛出值得关注的部分，再把关键数据传回地面。假如监测的是洪水，系统就可以先标记疑似被淹的区域，让地面团队优先查看相应图像和位置。对这类任务，需要比较的是从卫星拍到图像，到地面拿到能用的信息，中间到底能省下多少时间。

英伟达也计划把 **TensorRT-LLM、cuDNN** 等 CUDA 工具带到轨道环境。SpaceX 看得更远，希望借助 Starship 的完全可重复使用能力，把搭载算力的卫星成规模送入轨道，当然，那是更长远的设想。

**参考链接：**

<https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries>

<https://www.youtube.com/watch?v=RqZM1E16sDc>

声明：本文为 AI 前线原创，不代表平台观点，也不构成投资建议，未经许可禁止转载。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8b132ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlYDricib2fsm7NPhf6Vvm3nJdiaUW8SuJXffl12RXpWZ4BLYIfBknwDZuZf7zJTjAs65EicB22swTtgQqExibFNoo3lZd41MAo2DQ9R3lOEcVGO8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c84391f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm6Y6icHKwyyHLYX3b7yKX8zHTRYJonbdGHnMqNB8uf6awQZ8ZzjruWFjPQ80CwOHVgWriafW0x1pOpgBWicCD95Lb98OjicicQ3cjrM%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)活动推荐

“Agent 演示很惊艳，一进生产环境就卡壳？不可信代码暗藏安全风险，瞬时并发又扛不住？

🚀 告别执行环境难题，阿里云 Agent Sandbox 城市巡回沙龙首站落地北京！深度解析智能体沙箱核心技术与企业级 Agent Serving、Agentic RL 实践，更有 Qoder QCA BYOC（Bring your own cloud）模式 与 DeepSeek Harness in Sandbox 现场动手实操（完成即可获颁证书）。

🔥 锁定 12 月 11 日（周五），共同探讨如何让 Agent 安全执行与规模化落地！即刻点击【阅读原文】或扫码报名啦～

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1c1ebd4c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm6lSYgLibqoISapSx0TCiabLb0Kx6Ew0WbzoHowUpycefXL8RxlqF0h0Am66CnxGXVEUpXq3IJb9TbsSfGibWz9xQ3UGSHyPAiaQdQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

今日荐文

[“大多数在岗机器人都是负资产！”从终身教授到具身创业者，张巍直面三大终极拷问](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669886&idx=1&sn=dd4dcf74049f06fb78dece2be05a037d&scene=21#wechat_redirect)

[OpenAI和Anthropic底层架构接近Kimi，后训练全靠30人熬夜打补丁｜前核心研究员万字揭秘](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669876&idx=1&sn=217c1c9f73cbd4742791764f31017b5d&scene=21#wechat_redirect)

[刚转投 OpenAI，Claude Code 前核心成员反思：过去一年，我对 AI 编程的很多判断都错了](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669857&idx=1&sn=fa101edade1cb5631a9c5d0db05a0662&scene=21#wechat_redirect)

[英伟达暂停向东南亚四国出货服务器；DeepSeek新增增值电信业务；前OpenAI科学家王若宸疑似加盟混元｜AI 周报](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669838&idx=1&sn=f516aee504db77827c580016dbc38f0a&scene=21#wechat_redirect)

[Manus联创张涛北大复盘：为何Agent时代免费补贴必死？](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247669822&idx=1&sn=016076ac10a9a95b30ab500a364354ab&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d95b2fe8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZBjVrHIdkOnuwJnWZEgj3C0zJnf1iaYSvWWIkchT1kR9m13cSrszq2icExufMBR3wanOGRM3glOY8Z5RribVVsMUA%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)

你也「在看」吗？👇

[阅读原文](http://gk.link/a/12Np6)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=72f112ce&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU1NDA4NjU2MA%3D%3D%26mid%3D2247669908%26idx%3D1%26sn%3Ddc63fd6d4df82d1c0fa63a32ecbc4d4c)
