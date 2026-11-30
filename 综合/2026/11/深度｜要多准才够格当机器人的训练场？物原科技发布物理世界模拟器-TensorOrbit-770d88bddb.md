---
title: "深度｜要多准才够格当机器人的训练场？物原科技发布物理世界模拟器 TensorOrbit"
source: "Z Potentials"
category: "综合"
score: 82
published: "2026-11-30T12:58:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI4NTgxMDk1NA==&mid=2247519732&idx=1&sn=c9e6a365d621b0ca3083e3cf9b61ecbb"
tags: ["TensorOrbit", "物理世界模拟器", "具身智能"]
---

# 深度｜要多准才够格当机器人的训练场？物原科技发布物理世界模拟器 TensorOrbit

物原科技发布物理世界模拟器TensorOrbit，从单张照片或视频构建可训练机器人的物理环境。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI4NTgxMDk1NA==&mid=2247519732&idx=1&sn=c9e6a365d621b0ca3083e3cf9b61ecbb)

## 内容

Z Potentials 2026-11-30 12:58 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c624ade8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Ff95SMEAicvFsiaUEryiaNto6wh1BdeO7M7gykiabYSnr6mLBj5BAERIPAyDv73FOYFhf506CopLBNw0tlc40JjrUFRr2rznnY2jvMbVz0ZNxUmw%2F0%3Fwx_fmt%3Djpeg)

成立一个月融资过亿美元，具身智能走出 Demo

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=906d8786&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Ff95SMEAicvFttdkR840dCs89Ngp6vv6p3RnP63CYdM5ucdBj4ia0YWkKicx1Dky5PcM8Dzl28S8gJEHM5SMBwYZI2u57p654vEQwwe9MF56luU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwxpic%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D0)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=53371ca5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Ff95SMEAicvFv4QL2lva3a6AcR4xOMxkZqzbiaib6hzTsxkiasU4HVpaHgA2RNca842Q6cL1icB14wV02epxs3gnemdic0W262mC2mXsnhnTFl4DGY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

几周前，伯克利发布了 SuperMimic。以前人形机器人的全身控制训练要 128 张 GPU 跑 7 天，**它用一张 GPU 跑 3 个小时，效果还更好。**它的做法是**先学出一个世界模型，再让机器人在模型里练习，**不再依赖大规模仿真集群。

SuperMimic 能这么做，有一个前提。它的世界模型是从刚体仿真器的数据里学出来的，训练也只在平地上进行，学得准不准，随时可以拿仿真器核对。训练过程中，策略还要不断回到仿真器里采集新数据，仿真器从没离开过这个循环。**换句话说，它参加的是开卷考试。**

**真实世界没有这样的参考答案。**杯子被推一下会滑多远，布料被夹住会不会滑脱，引擎可以算，但得先知道杯子和桌面之间的摩擦有多大、夹爪和布料是怎么接触的。**模型只能从观测中自己学物理，学没学对，也只能回到真实世界去检验。**

这也是世界模型在机器人领域长期的处境：**可以用来评测策略，****但****不能用来训练策略。**评测只要分出好坏，训练却要求每一处物理细节都对，**两者之间隔着一道精度门槛。**

11 月 30 日，TensorWorld 物原科技发布首个模型 TensorOrbit，针对的就是这道门槛。**TensorOrbit 的定位是****“****物理世界****模拟器****”****：一张照片或一段第一人称短视频就能成为训练环境的起点，**给定机器人的动作，它会预测场景中的物体如何接触、运动或形变。这家今年 7 月成立的公司，核心团队长期研究神经物理仿真和物理基础模型预训练，此前提出的**物理词元（Physics Token）等方法已被英伟达等公司采用。**

比起罗列这款模型的功能，更值得看的是它交出的答卷。题目有三道：**一个从观测中学出来的世界，能不能****精确建模每一步交互的后果****；这个世界能不能跑通“观测—****推理—****执行****—****改进—再观测”的全闭环演化****，真实到足以独立训练策略****；这样的世界，****又给智能迭代带来了多大的加速度****。**

### 01 **要多准才够格当机器人的训练场？**

此前，DeepMind 把视频模型 Veo 改造成机器人模拟器，用来评估 Gemini Robotics 的策略，排出的高低和真机表现高度一致，只是预测的成功率整体偏低。打分时策略是固定的，**只要名次排对，绝对数值偏一点没有关系。**

**评测器要分辨的，是好策略和坏策略，两者差别往往很大；训练场要分辨的，是夹爪偏左一厘米和偏右一厘米。**假设让机器人学端杯子，偏左一厘米还能抓稳，偏右一厘米就可能抓空。如果模型对动作不够敏感，两种抓法给出的结果差不多，机器人就很难学会该对准哪里。

**训练还会主动放大误差。**在强化学习里，策略在训练中不断变化，而且会想方设法拿高分。OpenAI 做过一个捉迷藏实验，智能体在反复对抗中学会了站在箱子上“滑行”，钻的就是物理引擎的空子，研究者事先完全没想到。那还是一个规则写死的仿真器。**换成从数据里学出来的世界模型，边界更模糊，能钻的空子只会更多。**

一次训练，模型误差会沿不同的路径被放大。首先是交互：不同物体之间交互依赖极其细致的接触判定、摩擦建模，柔性物体的动态建模更是开放难题；然后是迭代：每一步动作结果的预测都是下一步的输入，交互越长，误差越容易累积；此外还有**探索****带来的OOD问题****：**策略越会探索，越容易走进训练数据稀薄的区域，模型在那里最容易出错，也最容易被钻空子。**一个在真机上只会擦过杯沿的动作，****如果****模型预测杯子跟着夹爪抬了起来，****策略****就会把它当成成功经验记下，到真机上还照着做。**

所以，什么才是成为训练场的重要前提，要回到开头那三道题。**第一题看真实：动作差一点，后果能不能跟着变对。第二题看闭环：模型****能不能支撑得住数十次的“执行-预测”迭代，****在模型里****迭代****的****策略****回到真机上还成不成立。第三题看****效率****：****一个极其准确的可交互世界，需要什么样子的代价才能构建出来****。**

### 02 “像”和“真”之间，隔着一道巨大鸿沟

**生成一段看起来不错的****视频，****就可以当作交互训练环境吗****？**DeepMind 等团队做过一项叫 Physics-IQ 的测试。在他们测试的榜单中，一个场景只会有一个动态过程，**很难判断****是模型的记忆，还是****模型****真正理解了物理世界****。**

TensorOrbit 的反事实测试是这样的：**场景保持不变，只改变机械臂的动作，看预测结果会不会跟着变，变得对不对。**比如叠衣服时，夹住衣领还是衣角会带来完全不同的褶皱；

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9b2df28f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Ff95SMEAicvFtujV6CicXNAe1dNUWHSvxb9l3WrIopnITcicusWQtxAssIVYuAff0hrA9lqLOJdcwxhiaia0eZte8BiaXqClckIDs2K8EVcjNBCplI%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fa17a88a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Ff95SMEAicvFvgiaB8rmicFWUyRQCoekAia8kKWbTZyG74N3VHhCJcIWzOibJZfSGnN5AxnfzuiaOxr9PGA65u4OVBznnvJT0sv03oXujibHhlGQoFM%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

图注：TensorOrbit预测

写字时，不同颜色的笔写出来的结果完全不一样，一厘米的高度估计误差都可能让笔尖接触不到白板；

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1aedad4b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Ff95SMEAicvFst80muxIXfUql75f0vjvhkDRyUJMibibYdOlHRZwKXnSLPZiaDu0aOALwibuRh9hFqiaB6ngV4BI2aIAfzFWz52IXQo9qeQEHibSp2Q%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

图注：TensorOrbit预测

扔垃圾时，夹爪角度和开度差一点都可能夹不起来塑料瓶。

一个只记住“手伸过去东西就会动”的模型，分不清到底有没有可能夹住；一个只记住“拿起笔会写字”的模型，三种推法会给出差不多的画面。**TensorOrbit 在同一个场景里对不同动作给出了不同的、符合物理的反应，答的正是第一道题：分得清细小的动作差别。**

物原科技还做了一组成对偏好评估。第三方评审以实拍录像为参照，在相同场景、相同动作下比较 TensorOrbit 和另一个模型的生成结果，判断哪一段更准确地还原了任务过程和物理行为。评估时隐藏模型身份，左右位置随机。在与 Cosmos 3、Kling 4.0、Seedance 2.5 和 Genie 4 的四组比较中，TensorOrbit 被选中的比例依次为 **72.6%、77.6%、80.7% 和 92.3%。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3c8acf4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Ff95SMEAicvFvEK194kTEVTH05Q3IJBYrkfa6hicwXOfzF5dv0x3Vice7LtebOdicbiaAJKxTz3bUjektPicicTMCV1n9iciaJtSeJINibYgcRnhAnNcGg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Kling 和 Seedance 是目前画面最强的一批视频模型。以实拍为参照比较时，观察者大约每五次就有四次选了 TensorOrbit，可见画面好看和物理对得上是两回事。这也意味着TensorOrbit让物理智能越过了视频生成这个已经发展了3年的“大山”，迈向「物理真实」时代。不过偏好评估仍然只是“看”出来的结果。一个世界模型够不够格当训练场，最后要看在里面练出的程序，上了真机管不管用。

### 03 不碰仿真器、不碰真机：策略在模型里练完直接上岗

**模型****的准确性上限****，要在闭环训练里才看得出来。**

实验从一张场景照片开始。TensorOrbit 会把照片变成可交互的沙箱环境，OpenAI 的 GPT-6.2 Astra 扮演程序员，按任务目标编写机器人控制代码并执行。之后每一步看到的画面都由 TensorOrbit 预测，Astra 根据执行结果修改代码，然后回到TensorOrbit中再试。**观测、推理、执行、改进，再回到观测，整个循环都在 TensorOrbit 里完成。**控制程序在TenorOrbit中改好后，研究团队将策略部署到初始场景，直接运行，看是否可以成功执行。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=13d3e118&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Ff95SMEAicvFuFGYicEBCplWXdVo48oeoKwZz1fib630ibicMFAqWnj9Htwpib7WnACzicn5bnu8Tdr3embVATftlEibu3k3a6T3TU69jWmC4gmib3DFQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

比如学拉拉链。拉链头只有指甲盖大小，夹爪如果没捏牢，一发力就会从指间滑脱，TensorOrbit 给出的下一帧就必须是拉链头还停在原处、拉链仍然敞着。Astra 据此修改 Python 脚本里的抓取位姿，换一个角度捏住拉链头，还会调整感知阈值和运动控制逻辑。模型在这里只要放一次水，Astra 就会把错误的动作写进代码，到了真机上照样会失败。

图注：真机实测

要知道，**这样的预测准确度得维持十几轮才能迭代出真正有效的策略代码，这也是此前模型跨不过去的坎。**

这一步回答的是第二题：**模型到底能不能扛得住训练带来的长程、动作泛化性考验****。**TensorOrbit 是**目前****第一个不经过任何传统仿真器或真机迭代、完全****实现****闭环迭代的模型，策略练好后直接部署。**

此前，行业熟悉的路线是 real2sim2real：先把真实场景重建进仿真器，在仿真里训练，再迁回真机，靠着沉淀了几十年的数值算法扛住长程迭代，然而**每经过一次转换都会丢掉一部分真实****，稳定性是有了，但是不一定准确****。**TensorOrbit 省去的是逐个场景资产显式重建、物理系数估计的步骤，直接在模型的表征空间中推理，完全跳出了传统仿真器对物理现实的简化与假设，**属于real2real****。**

在物原科技的实验中，**100 多个 Astra 同时测试不同的控制策略****在TensorOrbit中迭代****，**做同一项任务的智能体还会互相交流已经验证过的结果。最终，**它们在 TensorOrbit 里开发出覆盖 30 项操作任务的可复用技能，**从搬动刚性物体、打开铰接盖板，到叠衣服、拉拉链，**学出的控制程序****可以****直接部署到真机上。**

**令人惊讶的是，****即使场景更换为训练过程中从未见过的****机械臂****：UR 和天机****，TensorOrbit****也可以直接泛化，为任务提供训练场。**在TensorOrbit中，照样可以迭代出有效的控制程序。

物原科技还在 10 项代表性任务上对比了四种学法，任务目标和成功标准相同。**直接上真机边做边想**，省掉了学习环节，但机器人每走一步都要等 Astra 做决定，执行明显更慢。在**真机上反复试错，**成功率高，但每次尝试和复位都要在硬件上完成，学习周期最长。**在传统仿真器里重建场景再练，**要额外搭场景、调参数，到了布料任务还会出问题：在仿真里被稳稳夹住的布，上了真机会往下滑。**在TensorOrbit里练，按团队估算约需2小时，是三种预先学习技能的方法中最快的；上了真机，执行时间与另外两种预先学习的方法接近，成功率和直接执行、真机学习同处较高区间。重建仿真在布料任务上掉队，说明real-to-sim这一步确实会丢掉真实。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=403ee1f8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Ff95SMEAicvFt8WN19v3tTj2A3htTXrAJicW0KW0qv9jFynVaIFbbiaeia2ZxkapYyOGYIXfAsia7hCPOKm356pH8rYbQOHED5iagDaOXWS7gME7YE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

### 04 一张照片、10 秒钟：任何地方都能变成训练场

**具身落地最难的往往不是实验室演示，而是到了每个客户现场重新调试：**物体、摆放、光照各不相同，每换一个工位，就要从头试错一遍。TensorOrbit给出了另一种做法：**拍下机器人要上岗的工位，在它学到的副本世界里把策略练好，再回到原工位执行。**这意味着一部分原本要靠着真机做的试错，有机会提前在模型里完成。

在物原科技的测试中，**TensorOrbit 用 10 秒就把一张照片变成了可交互环境。同一个场景，让 GPT-6.2 Astra 在传统仿真器里重建，耗时 3 小时 42 分钟****，两者差了1000多倍****。**差距来自做法不同：重建仿真场景需要先采集几何信息、把物体一个个分离出来，再猜测摩擦、重量等物理参数，同时优化碰撞体；**TensorOrbit 不做显式重建，直接从****观测学习物理表征，****推断场景会怎样响应动作。**

**“任何地方都能变成训练场”，落到产业里就是这个意思。****极致的泛化性与场景转换效率，让策略在部署前能够提前接触到****多种实际作业场景****。**物原科技已经用 **TensorOrbit 把 100 万个场景转化为可交互环境，**这些环境起点非常简单，可以是一张照片，也可以是一段第一视角视频。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4230c452&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Ff95SMEAicvFuicpFCOCVgExyXCq6X01vxtqWJsApMyZLN3ibWbYY86c7eQKqdrO3wR9JupWyZ3YHJAnicyjaEp2zbfickWzt0XWIpfbSnPsXPTyg%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

这可能会改变具身数据的估值方式。过去几年，行业花大价钱采集人类第一人称视频和遥操作数据，记录的是人怎么干活，关注的是人的行为。这些数据很贵，而且一**条轨迹里只有一种做法、一个结果，模仿学习用过一遍，剩下的价值就不多了。**同一段视频被改造成可交互的世界之后，**智能体可以在里面尝试人没做过的动作，同一份素材可以反复使用。**也许第一人称数据不会过时，但估价方式要改：**一段视频值多少，除了看****人做了什么****，还要看它****带来了什么样的场景信息****。**

### 05 物理智能可能迎来了Scaling时代

在大语言模型领域，“智能会随着算力Scaling持续增长”已经成了行业共识，然而**这条规律在物理世界迟迟没有应验，因为****多了一层物理世界时间的限制****。**机器人想要尝试一次抓取，就得在物理世界中实实在在地抓一次；抓失败了，还要有人把东西摆回原位。**GPU 再多，也快不了这一步。**

**TensorOrbit 想****解开****的就是****这层枷锁****，让原本要****等待的****真机试错，能在AI模拟器里并行进行****。**物原科技凭借TensorOrbit 叩开了一百万待探索场景，这会带领着物理智能通向何方，我们拭目以待。

——点击阅读原文链接可跳转。

****[![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c0b743ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Ff95SMEAicvFt0bD6ia0hbRb15J3JWR4ypqNgpiaLAtVibgKaZYUV1oyp1SskLY79wjrkcQOC4XLUqcIicpPOUI3HcbdaEROkh07xzyNcLmSMkmZU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwxpic%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D2)](https://mp.weixin.qq.com/s?__biz=MzI4NTgxMDk1NA==&mid=2247506405&idx=1&sn=29bdac1ee34aaceade9e66e9b0867d8f&scene=21#wechat_redirect)****

[![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1143836&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Ff95SMEAicvFtq7fm5rR6ZzS5uRX6ggGbFhrsbraeadINrP8XjAMhDnBQXbBkEoBVuXJuG44JADQjU2RY8x1RwDJEGP6GibuCQXicR8dick9WyPs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwxpic%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D3)](https://mp.weixin.qq.com/s?__biz=MzI4NTgxMDk1NA==&mid=2247503698&idx=4&sn=ade3fdbb8a82ca59be3212c4843bb1a0&scene=21#wechat_redirect)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f1de0150&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Ff95SMEAicvFvPmMdPeYeYr2Dq71cVGbvl5jMSgFP4OaX15I0nnWdRXzFH3U50I5qeOcOHt2Qpt35rwibTcADVCYsibcJjibDYbXBW9ySsH4lGgU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=861e8f94&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2Ff95SMEAicvFuQjScd1SxNvZbjN0ZUPiaePcCsalMFWFhPYfrIPfc0icIDADYJL02DhIT9OXUR6UOteic2pIOVtFm4HDOTOVQzE3l6AEDtiaQfEj8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwxpic%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D7)

[阅读原文](https://research.tensorworld.com/blog/tensororbit)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=cc6dae83&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI4NTgxMDk1NA%3D%3D%26mid%3D2247519732%26idx%3D1%26sn%3Dc9e6a365d621b0ca3083e3cf9b61ecbb)
