---
title: "四场盲测力压英伟达和谷歌，TensorOrbit 让 Physical AI 迈入「经得起测」时代"
source: "AI科技评论"
category: "人工智能"
score: 78
published: "2026-12-03T17:53:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750661&idx=1&sn=a5555794b0747916edd31b0b40a196ad"
tags: ["TensorOrbit", "物理模拟器", "具身智能"]
---

# 四场盲测力压英伟达和谷歌，TensorOrbit 让 Physical AI 迈入「经得起测」时代

物原科技发布物理世界模拟器TensorOrbit，宣称四场盲测胜过英伟达Isaac Sim与谷歌方案，支持全闭环训练。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750661&idx=1&sn=a5555794b0747916edd31b0b40a196ad)

## 内容

原创 幸丽娟 2026-12-03 17:53 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=52b6bab5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafNICoalSz3ePvcAZ11eJx46yictFZbu9u77t00iaGVbrG9zgf3CbuM06iaKCiaINlkgSlU6O3EYwibDoPOOmoWyuuclmKiayuN151RmU%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=00a607c4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafN35dpqnlxWlc8sDMWVGWmT2CaVicdVkw9K1oGsEGTdkayms7tutHhhjqPQPWwBNyzvB5G5wMficYmlx9wRkLxC02ETPgzXzhHaE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

一个物理世界模拟器，解掉物理真实性、训练闭环、具身智能 Scaling 三道行业级大题。

    作者丨幸丽娟

    编辑丨岑   峰

****![](https://wechat2rss.bestblogs.dev/img-proxy/?k=404aa831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FcNFA8C0uVPuQzlZAjS66ZEYbDkdc0DAaC7AvbxPrUmFpdQ5eozPic4tSVCN0YvwfgRX5AIqSHKx8mic2s2a0DjoQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)****

Physical AI 的叙事，已经从“概念期”进入“落地拷问期”。

AI 走出数字世界，真正去操作、执行、完成物理世界里的真实任务。但第一步就撞上一笔铁账：物理世界的试错太贵。真机上摔一次，赔掉的是钱、是时间，甚至是一条产线的停摆。

行业的解法很直接：让 AI 先在数字世界里预演、试错，练好了再上真机。

一些团队开始把目光投向数字训练场，比如英伟达开源的 Isaac Sim。

但数字训练场本身跟真实世界 gap 太大。绝大多数只做到“看起来对”：画面越来越逼真，物理规律经不起推敲，仿真里练出的策略，上了真机就失效。

在错误的世界里练，练得越熟，也错得越稳；练到最后，砸进去的算力、数据、人力全部作废。这是一笔越练越亏的经济账。

这笔账，资本市场最先算明白。潮水退去，资本不再为概念买单，行业第一次有了一把锋利的标尺：你建的数字训练场，到底“经不经得起测”。这把尺子筛掉的是拿着概念融资的玩家，留下的是真正解题的团队。

这道题的解题者本就不多。TensorWorld 物原科技绝对是其中一个不容忽视的新面孔：成立五个月，一个月内连续两轮融资过亿美元。它不仅拿到一张更严苛、也更稀缺的入场券，还率先交出了答卷。

物原科技给出的答卷，是 **TensorOrbit****，一个从真实观测出发、构建可交互世界的物理世界模拟器**。它解的正是行业这道“测不过”的难题：做到物理预测与真实世界无差，还能提供全闭环演化训练让策略越练越强，且经得起检验。

从“看起来对”到“经得起测”，**物理交互的可信度正成为 Physical AI 的一道分水****岭**。

TensorOrbit 推动的正是这一转变：让模型中的反复练习，转化为真实世界中可验证的能力提升。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**01**

**数字训练场为何没人敢用？**

**“世界”不够真，标尺也空位**

在看懂 TensorOrbit 对行业的意义之前，先要回答一个问题：数字训练场概念很火，为什么没人敢真正用？

**第一个原因，“世界”本身不够真。**

策略在仿真里练习，成果能带走多少，取决于仿真的物理真实性有多高：模拟的物理越接近真实，练出来的经验越能用；一旦仿真里的布料、接触、形变和真实世界对不上，策略练得越熟，就偏得越远。

具身智能的短板清单很长：数据少、算力贵、本体不够灵活，每一项都能靠投入慢慢补。唯独“世界对不对”，是所有环节的地基：数据、算力、训练方法，全部押在“仿真里的经验等于真实世界的经验"这一个前提上。

前提塌了，下游的投入一起归零。**行业把物理真实性当作第一道卡点**，原因就在这里。而这个前提恰恰最难兑现：物理世界具有不可约简性，没有一套总结出来的规则能描述物理世界的全部复杂性。

规则写不全，人工编码的仿真就注定有裂缝；越难规则化的部分，裂缝越深。流体、柔性物体这些物理特性，就是裂缝最深的地方。

**第二个原因，测量标尺的“空位”。**

具身评测的榜单并不少。RoboTwin、LIBERO 等评测考察操作任务的成功率，RoboDojo 已经把仿真和真机放进同一套评测体系，操作泛化、世界生成、综合理解，三类榜单并行，试图把具身智能的能力测完整。

但拆开看它们各自量的是什么：操作类榜单考的对象是策略，那套仿真环境，是默认可信的前提；世界生成类榜单考视频预测的质量，则聚焦画面质量本身。

**学出来的世界物理真实性到底如何，至今没有一个榜单能够直接回答。**

就在10月份，学术界更是下场发布了一个评测基准WorldFailBench，检验了包括 Cosmos 在内的七个主流世界模型。研究发现，模型即便在成功率上与真实结果对得上，对失败过程的判断仍然系统性失准：策略失败的真实原因是什么、失败发生在哪一步、哪种场景变化，模型普遍答偏了。其中在 RoboTwin 的 420 个模型–场景对比中，有400 个（95.2%）低估了真实成功率差的绝对值。终点能对上，过程对不上。

然而训练场最核心的恰恰是过程：策略要在里面迭代成百上千步，每一步的世界都得对。

这次评测也再次说明，测量策略学出来的世界是否符合物理真实性，是绕不过去的一步。**可信的模拟器，必须能够准确呈现失败。**

测量这个问题难，最大的难点在于“一果多因”。同样的画面，可以由不同的材料、接触和受力组合产生；模型只要拟合出画面，就能在感知评测里拿高分。但它拟合时选中的那条“因”，未必是真实世界的那条。真机上换一个动作，模型随时面临失效的结果。

以机械臂抓取物体为例，它的成败就在夹爪合拢的时机：合拢时物体还在爪心，被稳稳夹住，随机械臂一起离开桌面；合拢时机械臂已经开始回撤，爪子合了个空，物体原封不动留在原地。两段画面里，夹爪都完成了一次由开到合，肉眼几乎分不出区别，物理后果却是天壤之别：一个抓住了，一个抓空了。

所以，光看画面，甚至最终结果对了，依旧分不清模型学到的是“夹住”所需的接触与摩擦，还是只学会了“合拢加位移”这个视觉模式。

要分清，测量的标尺**必须能回答这个反事实问题**：把动作的时机换一下，比如让夹爪晚半秒才合拢，物体会不会掉在桌上？世界会怎么响应？

世界不够真，尺子又空位，代价就是：痛点解不掉，投入也停不下来，行业往数字训练场里砸资源，换来的收益却不容乐观。这么多数据、模型产业链玩家下场做数字训练场，却没人敢放心地用，说到底，是没人敢替一张“高分截图”，对真机的结果“签字担保”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**02**

**TensorOrbit 的解法：**

**动作驱动的世界模拟**

TensorOrbit 的解法，是直接换一套学法：它以机器人的动作为入口、以场景的物理变化为输出，学的就是**“物理世界会怎么响应动作****”**。

效果可以先看一眼。让机械臂整理一件 T 恤，它既能按指令让夹爪抓住衣领或下摆，也能控制往外拉的距离；每换一种动作，它同步预测正面相机和左右腕部相机三个视角的画面，从夹爪碰到布料，到拖动时布面泛起的褶皱，逐帧对得上。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1d9982c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FXqAicMdcoiafPYAEPIkhX20VAJzlTv4e8mCDiboZ4t8e9ohaOmH10IiasfMIub4K5d9BvbILFacHZroibTKv6M8hTlQBTqUxORjNjm8s6icXlISx0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

再以机械臂使用不同颜色的笔在白板上写字为例，模型能否区分笔尖接触白板与悬空移动，并准确呈现接触、受力和摩擦对笔尖运动及书写痕迹的影响。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=45085116&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafOxVI01B34e4BfxPhmqsBusvPvoUzNBoafsYmt7y5fvb67TcUcrFJGlDMVGa8Ca8Ycl6yia82SOEVz0ksBOmL6R3lmQn3axxUc4%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

这是一条与传统仿真截然不同的技术路径。传统仿真把物理定律、数值方法和工程经验**人工编码为可计算的系统**，场景构建、材料设定、参数校准都要专业工作逐项完成。

而**TensorOrbit 把对物理世界的认知，编码进一个物理原生的潜在空间**：从真实观测中提取初始条件和边界条件，机器人动作给出外力的作用方式，动力学规律则由物理原生预训练习得。所有预测都由端到端神经网络完成，无需显式重建场景，也不用数值求解器，却能推演出**几何、接触和物体状态如何随动作持续演****化**。

这套学法，还让模型可以直接做反事实推理。过去的模型只有一个画面出口，你没法问它“换一个动作，世界会变成什么样”。TensorOrbit 以动作为入口，同一个场景，换一个动作，它就能推演出一版新的结果。想检验它的物理对不对，换个动作问一遍就行：答案和真实世界对得上，物理就是真的。光看画面分不清的物理机制，就这样直接体现在**动作与后果的对应关系**里。

此外，数字训练场里的策略要迭代成百上千步，模拟越长，越考验模型能不能持续跟踪先前的动作如何影响后续结果，让场景每一步都符合物理规律。TensorOrbit 交付了近 2 分钟的连续交互：期间每一次场景变化，预测都保持准确。据悉，这是**业界首次实现长达 2 分钟的稳定****精确****模拟**。

更值得注意的是这两种技术路线在物理真实性“演进”方式上的差别。传统仿真器是人工编码的物理，每想要前进一步，都依赖于人类知识的沉淀；而预训练出来的物理，则能随数据与算力增长。练大模型靠堆算力，把**“世界”练真，同样可以靠堆算力，进行递进式提升**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**03**

**跟英伟达和谷歌打擂台，**

**四场盲测全胜**

经不经得住检验，TensorOrbit 把裁判权交给了四场成对盲测，对手名单里，有英伟达，也有谷歌。

每场成对盲测中，以真实机器人操作录像为共同参照，让两个模型从同一场景出发，预测未来 30 秒里同一组机器人动作会得到怎样的响应；第三方评审同时看实拍录像和两段预测，挑出更接近真实的一段，依据是任务执行、机器人运动和物体动力学。评审不知道模型名字，两段预测左右随机排列，分不出高下就各计半票。

信息方面，每个模型拿到的都是充分的：Cosmos 3 和 TensorOrbit 能直接接收动作轨迹，评测就把末端执行器的轨迹交给它们，夹爪在哪、朝向哪、何时开合，一项不落；Kling 4.0、Seedance 2.5 和 Genie 4 只接受文字输入，评测就用详细的文字提示，把同一组动作逐步描述一遍。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b8b8e9cb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FXqAicMdcoiafMeZbwnwSIpYYP5aiat9uIufz7w3wricBrAYNFFoMY6gSbvNEicpiaA46VwcSgxTBibUzPZwI9n2rwu1fXmRcIBGgG1gwasoKibyUoyw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

四场成对比较中，TensorOrbit 拿下全胜战绩：对英伟达 Cosmos 3，72.6% 的评审票投给 TensorOrbit；对 Kling 4.0，77.6%；对 Seedance 2.5，80.7%；对谷歌 Genie 4，92.3%。

这份名单值得逐个看。Cosmos 3、Genie 4 分别来自英伟达和谷歌，Kling 4.0 和 Seedance 2.5 是视频生成领域的头部选手。视频生成领域的领先者全部到场，没有一项跑赢TensorOrbit。

这几乎等于宣布：“画面好看”和“物理成立”是两条赛道。视频模型沿着“生成得更像”优化，TensorOrbit 沿着“推演得更对”优化，画面逼真度上的领先，并不能转化为物理真实性上的优势。

盲测之外，还有一场**效果实测**：10 项操作任务，每项 10 种场景布局，用同一套任务和成功标准，对比 TensorOrbit、传统仿真、真机学习和直接执行四种方式的表现，四者统一由同一个编程智能体迭代策略。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8842c642&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FXqAicMdcoiafOBEVxqCwDLx9Ks81GcJzZ31z9XaAbe8toibbhAFVorO1omJrU1jP6GOianmexZAhA7TuL5fCgC1FkhHOfEVLjHVSJjcTbdqu6RQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

结果是：任务成功率上，TensorOrbit 与真机学习同处高位，差距在柔性物体上拉开得最大。同一块布料，仿真里夹得牢，真机上会滑脱，机器人就可能学到一种仿真里有效、真机上失败的抓法。柔性材料和接触条件下的稳定模拟，恰好是传统仿真多年没解决的卡点问题。

真正的分量，要放到产业的位置上看。

四场盲测的对手名单，本身就是一张产业地图：英伟达、谷歌，加上视频生成的两家头部选手字节、快手。他们代表的是过去两年 Physical AI 最主流的叙事：世界模型沿着“生成得更像”往前推，算力堆上去，画面越来越真。TensorOrbit 盲测中拿下最高 92.3%的投票率 ，说明的是另一件事：物理成立与否，是一条独立的评分轴，不会因为画面逼真而“自动达标”。

这对产业格局的意味很直接。过去一年，具身智能的算力、数据和资本，大量流向“能生成”的模型，它们演示效果好、传播成本低、融资故事好讲。但数字训练场的订单不认画面，认的是策略放进去练完，上真机能不能用。

成对盲测和效果实测合起来，把这条分界线划在了明处：视频做得漂亮，换不来数字训练场的订单；**物理规律推演得对，才接得住具身行业真正的投****入**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**04**

**物理真实之外：能练，能规模化**

**▎能练：全闭环策略演化，策略越练越强**

“世界”够真，只是及格线。数字训练场真正的价值在练：策略能不能在里面练出真本事？

过去，这类模型大多只被当作静态评估器：策略在别处练好，放进来打个分，仅此而已。世界只负责评价，不参与训练，策略本身从来不会在那个世界里变强。训练闭环，缺的正是这一环。

TensorOrbit 补上的就是这一环：**全闭环策略演化。**

智能体观测物理状态、选择动作，模型预测动作后果，智能体再基于新状态做下一步决策，生成的交互轨迹直接喂回策略训练。环境生成、交互预测、策略学习在同一个模型里首尾相接，全程不调用传统仿真软件，也不接入真机。它因此成为**第一个完全在模型内部完成闭环迭代的模型：策略练好，即可直接部署**，具身策略从数据、训练到真实部署的成本随之大幅下降。

练的过程看得见。编程智能体 Astra 先写一份机器人控制程序，放进沙盒运行：机械臂左夹爪试着抓起桌上的绿色瓶子并放上置物架，模型预测放置点偏右侧，瓶子无法放稳；Astra 依据反馈，换右夹爪接过瓶子，换个角度重新摆放到置物架上，反复试验后得到一个可复用的程序。

**这样的程序拿回真实工作台，无需再训练，超过 80% 的试验直接完成任务，**明显优于在重建仿真环境里练出的策略。

**世界会不会越练越散？**三组结果进行逐一验证：

**▪ 崩不崩：**单次试验连续 20 多轮交互、近 2 分钟连续操作，模拟依然稳定，累积误差不影响决策。

**▪ 能不能规模练**：超过 100 个 Astra 在并行沙盒里同时尝试不同策略，练出覆盖刚体、铰链、柔性物体等 30 项真实机器人任务的策略。

**▪ 学到的是物理还是记忆：**训练数据里没见过的 UR 和天机机械臂，模型直接预测其动作后果，无需微调。

承受得住持续迭代，探索经验能沉淀成真机可用的技能，这才是“策略越练越强”的完整含义。

**▎能规模化：100 万个可交互世界，具身迎来 Scaling 时刻**

机器人无法真正走向开放环境，一个重要原因就是**模型的泛化能力还不够**。练得强，可能只是在见过的地方强。开放世界的考验，要求在没见过的场景里也能做对。

先看行业的数据是怎么来的。具身数据的一条常见路线，是通过头戴相机记录人类行为（ego 数据）、通过遥操作还原人类运动轨迹，为模仿学习提供示范。短板是物理环境丢失、缺乏真实交互、成本高、难规模化。

TensorOrbit **对交互数据的用法做了重新定义**：除了记录“人做过什么”，还在于保留“人在怎样的环境中与世界交互”。任何一段高质量的交互片段，无需预先绑定具体任务，都可以被转化为训练场景；**智能体得以尝试示范之外的动作，并从反馈中学习**。

人类示范依然重要，只是用法变了：以前只学轨迹，现在把人类轨迹放回真实的环境里，让智能体去发散、去试错。数据竞争的焦点，也从轨迹的数量与质量，延伸到环境的丰富性与可交互性。

环境的构建由此走向规模化。TensorOrbit 从真实观测直接构建可交互世界，一张图像或一段视频，10 秒完成转换，逐场景建模、材料设定、参数校准都被省去。

效率的对照很直观：传统仿真重建同样的桌面场景花了 3 小时 42 分钟，是 TensorOrbit 的一千多倍；传统工业仿真建一个汽车碰撞级别的场景，需要高级工程师团队调参几个月。目前，TensorOrbit 已完成 100 万个场景的转换。

100 万的意义，在数量之外。过去行业的核心资产是模型权重和数据集；这 100 万个可交互场景，是第三种资产，即**环境资产：它们可以被反复进入，每次交互都在产生新的状态转移。**

模型会过时，数据会贬值，**环境资产却随着使用不断增值**。谁拥有环境，谁就拥有具身训练的分发权。具身智能的竞争维度，正在从“谁有更好的模型权重”，延伸到“谁有更丰富的可交互世界”。

当策略可以在 100 万个可交互场景中并行演化，泛化会在足够丰富的物理交互中自己涌现出来。**具身领域的 Scaling Law，第一次有了可以画出曲线的横轴。**机器人走向开放世界环境，泛化能力也终于有了直接靠规模化涌现的路径。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4e6f92a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FXqAicMdcoiafNFib0ukl70HppZqbrZCrCt5JdYhZr4r3QgsB17RrRolWlcoPtrzH4aVpka2vUILoPqLesCRQO95Smhg7avHCIVWKic9Bke8mT4M%2F640%3Ffrom%3Dappmsg)

**05**

****一张答卷，****

****回应 Physical AI 三道行业****级****大题****

**物理真实性，正在成为顶尖研究者技术路线的交汇点**。李飞飞反复强调，世界的本质是几何、物理和动力学；Yann LeCun 押注 JEPA 路线，在抽象表征里学物理世界的变化；前苹果空间智能首席科学家权龙二次创业，目标直指物理原生基模。

把“物理真实”做成产品这件事，TensorWorld 物原科技比这个共识，出发得更早得多：2023 年，创始人吴海旭就在物理场求解器 Transolver 中提出“Physics-Token”概念，相关框架被纳入英伟达 PhysicsNeMo 开发体系；今年年初，他与 MIT 何恺明合作提出物理仿真预训练范式 GeoPT，让模型自主学习可迁移的物理规律。**解决物理真实性问题成为行业焦点之前，这家公司已经站在这条路上。**

如今，它第一个交出了答卷。物理真实性卡点问题如何解？数字训练场能不能让策略越练越强？具身智能能不能找到自己的 Scaling Law？这张答卷，回答了这三个行业最关心的问题。

Physical AI 下半场的胜负手，由画面“看起来对”，转向物理真实性“经得起测”。率先落子的，是TensorWorld 物原科技。

//

推荐阅读

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8bd3e988&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FXqAicMdcoiafMEJF1XInP3nOgq9HKQldtoVLQotTBS71oYCDNMSe0yM369gl8D28Izuu9McLz85rQTkzIJ4G9V7Wib7Fiass6RYY3rdglcPKWPE%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750637&idx=1&sn=b35408156931046501eaa3a0dcd86bbe&scene=21#wechat_redirect)

[AI 与机器人 50 强榜单申报丨GAIR 全球人工智能与机器人大会](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750637&idx=1&sn=b35408156931046501eaa3a0dcd86bbe&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=12323a58&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FXqAicMdcoiafMhQuNQicaFWwXqV6zoYOSccRBdBHfswlWpib8jKlrvd7GUH1o3wsiaq1oamSkfrvU7Q207Ik7NAianwvBButMwFWriaY70gVQz6gNQ%2F640%3Fwx_fmt%3Djpeg)](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750567&idx=1&sn=c98d2bae43da9bcb823a03aa5d39d6f2&scene=21#wechat_redirect)

[首批嘉宾公布：GAIR 全球人工智能与机器人大会](https://mp.weixin.qq.com/s?__biz=MzA5ODEzMjIyMA==&mid=2247750567&idx=1&sn=c98d2bae43da9bcb823a03aa5d39d6f2&scene=21#wechat_redirect)

# 未经「AI科技评论」授权，严禁以任何方式在网页、论坛、社区进行转载！ 公众号转载请先在「AI科技评论」后台留言取得授权，转载时需标注来源并插入本公众号名片。

[阅读原文](https://research.tensorworld.com/blog/tensororbit)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7df4f4ee&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzA5ODEzMjIyMA%3D%3D%26mid%3D2247750661%26idx%3D1%26sn%3Da5555794b0747916edd31b0b40a196ad)
