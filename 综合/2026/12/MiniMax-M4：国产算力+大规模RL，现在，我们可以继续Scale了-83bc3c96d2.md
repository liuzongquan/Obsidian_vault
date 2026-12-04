---
title: "MiniMax M4：国产算力+大规模RL，现在，我们可以继续Scale了"
source: "硅星人Pro"
category: "综合"
score: 82
published: "2026-12-04T11:26:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=1&sn=f91437f3bb7b25da03fbcde403c3997c"
tags: ["MiniMax M4", "国产算力", "大规模RL"]
---

# MiniMax M4：国产算力+大规模RL，现在，我们可以继续Scale了

硅星人解析MiniMax M4技术报告，称其以国产芯片为默认设定，通过软硬协同与大规模RL继续Scale。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=1&sn=f91437f3bb7b25da03fbcde403c3997c)

## 内容

原创 王兆洋 2026-12-04 11:26 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=636ae135&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FgdEn3pxzatR4RBWqWsz29pYuuLibiavfibichCwVdOKT8Wy80sbJ8cxWyO3SaevC0Lpiadt1wPv73sJArblZ8nyicZXPu0nYUGe7UwSgBOepicvbJE%2F0%3Fwx_fmt%3Djpeg)

这就是给“国模停滞”的第一个正面答案

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9a84b013&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatTFAxjxhDlJ2F9pno6jCEdibd8kUvELNW9znpIORnDy1LvcIXNpaEAlRrDQknAQTb0xNBWgX65iaLCLIicXLSTTmZcvibl8vX4yX3k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

作者*｜*王兆洋

先看一个让我们有些惊艳的成品：

prompts：

> 做一个能在浏览器里玩的中文活版印刷台。开场落下两块木字模，一块刻着反写的「氵」，一块刻着反写的「每」。让观众推动木块，拼好后拉下压杆，翻起纸，看到一个带木纹和缺墨痕迹的正字「海」。再放几组能拼成「明」「林」「好」的字模。木块有重量，撞到一起会歪一点。

笔墨纹理细节到位，木板嵌入装置时会有适时的声音和特效，模型也理解了提示词中的“反写”是左右颠倒。

再看一个：

一枚能报时的网页怀表 SVG。可以看到，向右拖动表冠，怀表会沿一根轴展开，松手时各层又依次合拢。原本遮在表盘背后的金色机芯已经完整露出来并且还在运动，观众可以对照着看这几层零件在表壳里的位置。

还有下面这个各位可能都已经刷到过的，在社交媒体上疯转的高级鹈鹕骑车的视频：

这些作品都是MiniMax M4 用一段Prompt 做出来的。

12月3日晚间，MiniMax 终于正式发布了外界期待许久的M4模型。根据官方最新技术报告，M4 是一个开源权重的原生多模态 MoE 模型，总参数量达到了 2.74T，激活参数 66B，上下文窗口 1M。这也是 MiniMax 第一个如此大尺寸的模型。

在官方发布文章里，MiniMax表示，“在大部分我们能观测的任务上，包括编程、专业知识、RSI、芯片设计、金融和商业、设计（3D 建模、游戏、视频制作）以及 Computer Use 上，M4 都站在了国内模型和开源模型的智能前沿”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2a01dafc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatRzbRdQVVnZdDJqt4pyYfasIr5j3hX1rBcI9gbrT4817b9z34Desee47QjKTniaC0iafj3ZppGHic94OvE8MkXFafa3cmrmxSm1Ps%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

关键的还是体感。从我们提前的体验感受来看，它已成为最强的国产模型之一，尤其延续了很强的多模态基因，前端与 3D 生成、Code2Video、办公、金融和代码安全能力都很扎实。

但更重要的是，它是最近很长一段时间来最让我们感到兴奋的中国模型。

**最近几个月，中国模型事实上集体“停滞”了，英伟达高端****GPU****的获取和作为重要追赶方法的外部蒸馏同时被快速掐断，打乱了很多节奏，而今天最需要的就是一个正面答案，一个完整的落入真实模型生产环境里的解答。**

**M4 第一个给出了这个完整答案。**

1

**1**

此次 M4 发布，一如既往放出技术报告。这份技术报告信息量极大，但主线非常清楚：

**以国产芯片作为默认设定而非事后替代品，在此基础上软硬协同做架构和大规模RL创新，来证明在受限算力上，智能依然可以继续 Scale 下去。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=68ae2cd0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatTVwlKkJFrnJJeW21DNnmWfFFr8q5rDDA5l51ohrJNdOoSen9fr8VzzibLbmbiasUkV6VcJHrrzz9nabzRm1FmIicCh6VIC0s8OMA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

国产算力+大规模RL，这其实是一个很巧妙的思路。

**过去大家习惯把大模型分成“训练”和“推理”两个阶段，现实困境是国产卡拿来做推理已经基本跑通，但受限于集群互联与显存规格，似乎很难在前沿模型的训练上真正发力。但仔细想想， RL 恰恰打破了这道墙——当 RL 成为抬高模型智能上限越来越重要的训练环节时，它的算力大头，比如海量 Rollout 采样与专家打分，在底层运转方式上本质就是一种推理。**

所以从技术报告来看，M4背后MiniMax的一个非常重要的技术判断就是，**RL 的收益还没见顶，必须持续往 RL 里加算力，而国产算力已经可以发挥关键作用。** 在 M4 的算力分配中也体现了这个判断。数据显示，它的后训练 RL 消耗了预训练 21% 的计算预算，而核心 Agent 基准的表现仍在爬坡，没有饱和迹象。

把这个判断落实的过程没那么简单，当你往RL里增加算力，很快就会撞上两堵墙。一是RL 真正的瓶颈在轨迹采样（Rollout），而长程 Agent 的 rollout 本质上就是超长上下文推理，这是LLM过去几年一直在面对的核心挑战。与此同时，另一个现实挑战就是国产模型手头可用的芯片在显存容量和算力上全面受限。

所以，从这个角度来看这次M4 所有的架构、系统和算法创新，其实可以理解为它的很多工作都在回答一个问题：**怎么在受限的芯片上，把更多有效算力灌进 RL。**

为了这个目标，M4 做了两件重要的事情。

**首先是把每条 rollout 做便宜，这涉及架构和推理栈的改进。**

长程 Agent 交互几十上百轮，不断膨胀的 KV cache（历史状态缓存）会迅速撑爆显存、压低并发，在显存砍半的国产芯片上尤其致命。

M4 的解法是新一代稀疏注意力 MSA2，以及与它配套的缓存系统 MFlashKV。可以把长上下文理解成一间不断扩大的资料室。M4 每生成一个 token，先由轻量索引挑出本层计算需要查看的历史片段，再进行注意力计算。完整历史仍然保留，只是较少使用的部分可以放到 SSD。关键在于，索引提前两层开始工作，让系统有时间在中间层计算时把资料取回来。模型架构与存储系统由此配合起来，用更小的显存维持更长的交互。这种配合甚至细到存储块的尺寸：一个 KV 块恰好对应 SSD 的一个 4KiB 页面，减少了读取无关数据的浪费。

同一目的下，极高稀疏度的 MoE（384 个路由专家每次只激活 4 个）、DSpark 推测解码，以及让训练前向、RL 采样与线上部署共用同一套 FP4/FP8 量化方案，这样既把单条采样成本压到最低，也减少了训推精度错位导致 RL 训崩的隐患。

在报告里有一个很有意思的信息，就是这套软硬协同甚至把芯片直接推到了物理“功耗墙”极限，团队通过功耗感知编程跨算子省电提频，从物理边界里又榨出了近 6% 的延迟红利。

**然后MiniMax还提出了先Scale-Out，再 Scale-In，由此扩大 RL 总投入，实现 Scale-Up的方法。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=45f73283&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSBhD8oFLibEGxJX0P8qsUgibgUkgYM9YxnDPMUkUoqLv4o8QQ7QO1raXTUZqn9U3Dl3Ms2gTYTLRQPDib9nrycgfzfcxoSmvUH6o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**先把能用于 RL 的算力做大，也就是Scale-Out。**

单卡效率拉满后，怎么把总量做大？把代码、办公、安全等差异极大的任务混在一个池子里做 RL，不仅互相干扰，还强依赖单一超大同构集群。

M4 从同一个 SFT 冷启动模型出发，将 RL 拆成覆盖代码、终端与 Agent、计算机操作、设计、科学、网络安全和金融等领域的 28 条专家训练线。

每条线互不干扰，可以灵活分散到不同集群、不同型号的芯片上并行推进，也可以把手里能调动的国产芯片和存量 GPU 无缝整合成庞大的 RL 总算力池。

接着把分散的成果收回来，也就是Scale-In。 28个专家训出来后，M4 用 MOPD（多专家在线策略蒸馏） 把它们无损合体回一个主模型。

团队采用分阶段拉长轨迹长度的策略——先在短前缀上快速对齐破题思路，收敛后再放开到全长学收尾校验，只用常规蒸馏一小部分的 GPU 小时，就让主模型追平甚至微超了各个单项专家。

押注这套 RL 体系，同样对商业化破局有直接帮助。与 Forge 配套的 AFlow 框架在网关层做到了零侵入抽象，也就是说无论外面接的是 Claude Code、Codex 还是企业私有业务沙箱，改一行接口地址就能直接接入 RL 循环。今天企业越来越需要结合私域环境自己训练模型，一个把推理与后训练彻底打通的模型底座，也在为企业提供更强的自主后训练能力。

**这是一个很完整的构造，它在此刻尤为重要。因为在包含国产芯片的异构算力上找到 RL 的 Scale 方法，就是在让国产卡开始在模型训练环节真正发挥核心价值。**

**这可能会成为接下来国产模型和国产算力绑在一起继续向上 Scale 的一个决定性方向。**

1

**2**

这些技术创新的设计很聪明，但实现过程可以看出来非常繁重。

**每个模型团队都有自己的北极星目标：你可以用更短的周期、更讨巧的配方，快速放出擅长营造“第一印象”的模型去影响一小拨人；也可以花更长的时间、冒更大的工程风险，去死磕那个终究绕不开的底层难题。**

可以看出来M4追求的是后者。根据这次的技术报告，一个 2.74T 参数、从头开启稀疏注意力并叠加 FP4 量化的庞然大物，整个训练过程没有出现一次 loss spike。这背后是一连串极其琐碎的工程工作。这些底层的脏活累活换来了实打实的效率优势。

在它给出的稀疏注意力核心算子的横向实测中，无论是 BF16 训练（前向、反向）还是 FP8 推理（预填充、解码）四个维度，M4 的 MSA2 实际算力吞吐全部排在第一，领先于 DeepSeek-V4-Pro（CSA）、GLM-5（DSA）和 Qwen3.8-Next（QSA）等同行方案。相比它自己上一代 MSA，训练前向和反向吞吐分别提升了 3.98 倍和 1.54 倍，FP8 解码吞吐更是直接做到了 8 倍。

**这些就是它可以大规模RL的根基，这个过程没有捷径。但就像LLM这个技术最吸引人的地方，当你一旦真正解决了一个系统级瓶颈，一个“足够大的问题”，你就能享受到 Scale 的复利。**

**而足够大的问题从来不是某一家公司独有的问题。今天所有中国模型厂都面对着同样的现实约束，就是算力和蒸馏。在行业内部，这早已可以预判，只是在窗口期彻底关上之前，是继续沿惯性抢发过渡版本，还是早点放下幻想、把资源砸进底层架构与 RL 体系的重构，选择就完全不同了。**

此刻再去回看这一轮的模型周期，此前 M3 的曲折其实反而让 MiniMax 更早放下了幻想，更早开始闷头啃所有人都注定要面对的这块硬骨头。于是在此刻，M4成了目前国产模型针对“受限算力如何继续 Scale”给出的最完整的一份答卷，也给沉闷了一段时间的行业带来一些难得的刺激和启发。

**据 MiniMax 披露，在单卡显存容量和带宽只有英伟达 GB300 一半、FP8 算力仅 1/5、FP4 算力仅 13% 的华为昇腾 950DT 上，2.74T 的 M4 跑出了单卡 1589 tokens/s 的解码吞吐和单用户 100 tokens/s 的生成速度，吞吐和延迟甚至反超了不少跑在 GB200 和 GB300 上、尺寸更小的同行模型。这可以算是目前国产算力scale的最强证据了。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=97674673&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FgdEn3pxzatSZS5VznW5aFX1hpOwU4G5BkI33Cb9KHScCabgVX31IjwdUPhm3fjWzJqvOXdHITcUNxZKNYffs3NmShDKVWgZU3fnrhg1nqPY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**算力约束仍然存在，并且会长时间继续存在下去，但我们要就此放弃追逐更前沿的智能了么？****在此前M3 发布时的官方推文结尾，MiniMax 曾这样写道：“今天的模型更新速度之快，很容易让人忘记这依然是一件日拱一卒的事情。它有自身客观规律，也会奖赏循着规律扎实前进的团队。”**

**现在，MiniMax获得了它的阶段性奖赏。我们也该继续scale下去了。**

![](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636174&idx=1&sn=f91437f3bb7b25da03fbcde403c3997c)

**[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=620445c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatRdKFFzSlYfuDicofeZ9FjLCtAoq46cpJAkFGPbtEUps8ujfoxUflG9600Fl1LI1Q7ibibY5yAyia3UcSmq0azguzyM1NyLkPR6nbc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247635756&idx=1&sn=a0b196f6124b720a5dff502eb40ff1dc&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb7e6c6c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FgdEn3pxzatSicT1KbUaicEPk7OJ1N7ly3kVe7JBgvlbY8XCiaGWyibLS8Mzmce1b24sMNiaGicYcdpicymg44BKQ1zYibFHIX1OQVv0yibL7p3QibmP5c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636136&idx=2&sn=c28e0b61777ced1ab8544aa2c7edf562&scene=21#wechat_redirect)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1973aa5e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FgdEn3pxzatSCFHlHglHa6Bf15DHvQzibvOIJOw1ASPK74LbrY4wBLGEd48K1WaRBat8zVVWNxGcFxiaiaDT8kknSrhspDI89XGuh4KSzVxLT3A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)](https://mp.weixin.qq.com/s?__biz=MzkyNjU2ODM2NQ==&mid=2247636064&idx=1&sn=9eb41ea68e167710d1a893ecf219eaa4&scene=21#wechat_redirect)

**点个**“爱心”**，再走吧****

[阅读原文](https://www.pingwest.com/a/320243)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=5ed5da55&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzkyNjU2ODM2NQ%3D%3D%26mid%3D2247636174%26idx%3D1%26sn%3Df91437f3bb7b25da03fbcde403c3997c)
