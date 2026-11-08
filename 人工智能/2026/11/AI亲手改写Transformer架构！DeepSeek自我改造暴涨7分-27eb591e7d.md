---
title: "AI亲手改写Transformer架构！DeepSeek自我改造暴涨7分"
source: "大模型智能"
category: "人工智能"
score: 82
published: "2026-11-09T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557692&idx=1&sn=35c855c3c74947bf71eb4241513a7e40"
tags: ["DoubleAI", "机制干预", "DeepSeek-V4.1"]
---

# AI亲手改写Transformer架构！DeepSeek自我改造暴涨7分

新智元报道DoubleAI提出“机制干预”范式，DeepSeek-V4.1-Flash自写代码回滚思路，AIME与HMMT准确率提升7个百分点。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557692&idx=1&sn=35c855c3c74947bf71eb4241513a7e40)

## 内容

大模型智能 2026-11-09 00:00 吉林

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c27773c1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FrjiclujBklTwiaz8YawdtwPttFylXQC3ickz54gngP9xlfR8NvuXficnicPTCBjxiaUncBzGco4nEnAKThh7gck9xyKPAJjOPx3gn5Zp6embuZ0E4%2F0%3Fwx_fmt%3Djpeg)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8777727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHqWcR3NuRDHQTIHe0eLQUFrREnufEp22trTOia1ibgkxPcMbITbjZ5JtVUqTsy8QE0msuytdMvkUCIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

大模型智能｜分享

来源 | 新智元

编辑 | 摩西

**AI看着自己的脑子改写自己**，这一天还是来了！

7630亿参数的DeepSeek-V4.1-Flash，直接读取了自己做数学题时最深7层的内部激活状态。

摸清「快要算偏」的信号规律后，它在不改半个权重的前提下，亲手写了一段Python代码塞进推理流程「读脑自救」！

只要发现思路跑偏就当场回滚重算，在AIME与HMMT 2026数学竞赛上，准确率原地暴涨7个百分点！

而这，还只是今天刷屏AI圈的DoubleAI重磅研究里的一个切面。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=00536980&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUHj0COeAE1AUZib5cJkibNOjQdvby8WicuargaLAAichJzoPknlxceiaBCF4CFHIS3j8RyExoHdLgYGd7GH7c44kV0kwFz0NfN2tT4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D3)

这家由Mobileye创始人Amnon Shashua创立的AI机构，首次提出了一个颠覆传统深度学习的新范式——**「机制干预」**。

相比以往模型只能在写死的架构里硬调权重，这套方法把编程Agent放进了训练与推理现场。

在训练中途，哪一层网络卡壳了，Agent就当场写几行Python代码塞进模型主干，实时接管计算！

靠着这手绝活，预训练模型只塞入20行代码，就在单次前向推理里跑起了梯度下降。

连塞10层代码后，30种经典算法的准确率更是从55%狂飙到84%！

研究一经发布，迅速在AI圈引发刷屏热议。

创始人Amnon Shashua放话，深度学习已经彻底跨过了「只调权重」的旧边界。

现在，连神经网络架构本身都能在训练中自主进化，人类手搓模型架构的时代翻篇了！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=96f45631&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVSwAcSjxvUibQo7IGzHpcbYhmuVLHp50QPTtPRfQfR7nic0Eof1uiaj9CCoWuSUUQmAGytBU3iaBBdibS1ib47K4g62RL8NkUw9kPSw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D4)

联创Gal Beniamini更是感叹，当放手让大模型边训练边改写自己，最后长出来的架构连研究员都觉得不可思议。

它不再是纯粹的神经网络，而是一半来自训练学出的权重，一半来自半路拼接的Python代码！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=c084d1e7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYX0uD6nVrToRfzv39CBtW3Ddp1V5CicIyYf1lhqCnBxDU4daPv9smEsc54NiaXhwwicFicRJwDTnJOicag6yCUjFwuialkwWTLaLVibmI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D5)

在进入实验细节之前，我们先来看看这套「机制干预」到底是怎么运作的：

* **第一步是找瓶颈**，Agent实时读取每层网络的梯度信号，揪出靠调权重学不会的短板。
* **第二步是写代码**，Agent现场生成几十个候选Python函数，实测哪段代码最能帮模型降误差。
* **第三步是热插拔**，把胜出代码挂在初始值为0的门控后面并入网络，由后续训练自动把门控推开。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=83a430f4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYWOHE3icYI2aPRLTllDJ42QZVrOibQkW79BFj3mdKmt7qZ4fAgxibbPz88519qn7UxkMBLQia6ickWLibJ5B8YDAiaNbagTE7UEzcveXw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D6)

***01***

**塞入20行代码，前向传播跑起梯度下降**

第一组实验从语言模型预训练切入，验证训练中途塞入Python代码，能否帮模型更快压低预测误差。

在12层模型nanochat的1500步训练中，Agent先后三次出手塞入Python代码层。

每次代码一并入，模型预测误差（bpb）就随之**连降三次**！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=8af4b177&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYWzMuuTbQza6IWzVsTXGYA98nRLIwz0icibEpsE0XJZe545T4ZF3kbU3JvfFzcE2r9Svrb2TtwfRMISaKethMmxekJQPYbem3Vns%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D8)

训满1500步后，加代码层的模型相当于**白赚了15%的训练进度**。

而打乱逻辑的「假代码对照组」与常规训练完全重合，证明提分全靠AI写出的代码逻辑。

面对12层网络，Agent之所以能找准往哪一层塞代码，靠的是**「幽灵梯度」**。

它假想在某层后加个新模块，测算往哪个方向推能让误差下降最快。

滤掉常规噪声后，**第2层和第4层**的高需求热区便清晰显现出来！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=976616e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXbgkS1y9sk5YLoAxyqTezkc59HcaSeT2Z226QbHuicLlwSj0cPxR0joKEeQcWbib9UrdG7ZtsNB1ZCT7DzibZGKlpBsB3icqELelM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D9)

锁定瓶颈层后，Agent写出几十个候选函数，在单批数据上实测谁最契合第2层的梯度方向。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=8325658b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVX8WlJCjSpagTBEFIkqbUeIJcR8ibaYh7NiauAKibmPjIaGheEpbgZwgY9sBp8ibhIcDJX1kX1D7P1ib2UIHZZjFsl74nlZFiamxmZc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D10)

接着，最高分函数挂在**初始值为0的门控**`g`后面并入网络。

刚插入时门控输出为0，原有网络不受影响。

但短短100步内，梯度下降发现这段代码真能降误差，便自动把门控调整到了**0.58**！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=55f9a983&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVichjM8Jyic6LEu4icNpvKNxS3uP1MfqmJeUqmbRqFeabeX6A003UCPk62MvMTAVSTvJmZVULm40scJwcxqYaydkQYqcfGib5laUY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D11)

靠着这套流程，Agent在第1000步往末层塞进了一个最惊艳的**「错误记忆层」**。

这短短20行代码之所以震撼，是因为它**打破了以往「前向只能推理、反向才能改错」的定式**！

不用等反向传播，模型边往后读就能边核对前文答案，当场算出预测误差，找出64个最相似的犯错位置。

紧接着，它直接在脑子里迈出一步梯度下降，在**单次前向传播内实现了边读边纠错**！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=79146404&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYV97ic0AvQxlWskOcYLfSI4h2M6iaWCccLXoM9Um4gVv5tA2icvXblwJjOzO6oXvnea9SosEPyAuqxiamtLTibRKQn1v9tqOXSQAQtw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D12)

***02***

**训练半路插代码，比天生自带强17分**

既然Python代码层这么管用，那么从训练第0步就把代码层装进模型行不行呢？

然而，第二组实验却测出了一个**完全反直觉的惊人反转**。

团队把模型的记忆窗口锁死在500词以内，考它能不能找回几千词之前的变量赋值。

同时，Agent写了一个能跨窗口查字典的「代码缓存层」，分三种时机装入模型：

* **常规训练基线**，超出500词窗口的变量全部忘光，召回率考**0%**。
* **第0步天生自带组**，开训前就装好代码缓存层，召回率停在**55%**。
* **第1200步半路插入组**，先练1200步再半路塞入同一个缓存层，召回率冲上**72%**！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=ef06abd9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYUJViaA5Vrkaw5oa1aic8FUkdGgl7fl6evibc46NJVWGnXScrzsoETcq6SB67wKZSMCiaOGu8GBC5La09IvIU7BMe0miaamVrM65tls%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D14)

同样的Python代码层，**训到半路才插进去，竟然比天生自带高出整整****17个百分点**！

这个反转揭开了深层原因，如果开训第一天就给现成的代码捷径，**神经网络就会「偷懒」依赖外部字典**，不去打磨底层表征。

相反，**先强迫模型在500词限制下把基础表征练扎实**，撞上天花板后再接上Python代码，神经权重与符号代码才能发挥最大合力！

***03***

**连塞10层代码，填平算法0分盲区**

验证了「半路插入」的优势后，第三组实验挑战30种经典计算机算法，检验连塞10层代码能带来什么质变。

传统Transformer学算法有个致命盲区，测试一旦遇上训练跳过的「中间长度」，准确率就会崩盘。

在下图中，**常规训练（灰线）碰到未见的中间长度瞬间掉到0%**，接入代码层后（橙线）则稳居高位！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=37314cfe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYXsm9VjsAwnfRwmrqxqibBFd880SXiaTb3h0nTK0MNeRNKGCMxggE5s51uuRWLA5IbSLnj9eKuvcPnM7yyxRAtxv7oqWTiaCvChibU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D16)

从总分看，常规模型哪怕训满20000步，30种算法总准确率也只能达到**55%**。

到了第10000步，Agent每隔500步出手一次，一口气连塞了**10个Python代码层**，帮模型记录「哪些节点访问过」以及「当前最小值」等关键状态。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f37e8516&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUPnJ1CTNzfAHvriakicx5tVaPkmUh7rdWfZPWM7csgD7TexyVkr2qYMl6AqxAxYu40OUUsrdzlIBc0HRNsiabFhtQmscQKGYsicq0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D17)

短短5000步后，原本考0分的广度优先搜索干到**97%**，拓扑排序冲上**93%**，30种算法总准确率暴涨29个百分点，拿下**84%**！

之所以能涨分这么猛，是因为**神经网络与Python代码在内部打出了精妙配合**。

比如代码层需要比较数字大小，但原始输入只是拆散的字符「8」和「3」。

Agent用**线性探针**挨层检测后发现，到了第4层，**神经网络已经把零散字符拼成了真正的数字**！

于是，代码层用探针从第4层读出数值82.6，在Python里完成比大小和循环更新后再写回网络，将神经表征与符号计算彻底打通。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=239db31e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVl2vcuia8ibBLoqhjwPkzOz8RJfta69icSnc351yhgplAfaAX1ic7ILJDnstBWZzJCfaQ2KA4mgz5GXMbHs5Jqz3t7hBGPriashO7U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D18)

***04***

**DeepSeek读脑自救，数学竞赛暴涨7分**

视线再回到开篇那一幕，看看已经训好的**DeepSeek-V4.1-Flash**与**Qwen3-8B**是如何靠写代码原地进化的。

团队将**DeepSeek-V4.1-Flash**在243道数学题上的做题轨迹，连同最深7层的内部激活状态交给它自己。

DeepSeek分析完犯错规律后，亲手写出探针重采样程序`probe_and_resample`，杀进**AIME与HMMT 2026**考场！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=16162a27&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYVvL5icSv9P0UxkQMAwfltm67fAj1l6opMmvWBsfOqiavTzicRsguBhFY7wzGiaBiaVEGd6wN6nDxWtGOYDQ74AFwfxfq0iade80z35A%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D20)

消耗相同的token预算，三组对照高下立判：

* **标准单次长思维链推理**，一条道走到黑，准确率**63.9%**。
* **仅按长度重采样组**，只按字数盲目重算，准确率仅**65.4%**。
* **DeepSeek自写探针组**，实时「读脑」提前止损，准确率冲上**71.0%**，暴涨超7个百分点！

不改半个权重就能暴涨7分，全靠DeepSeek给自己写的这段监控代码。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=a8618831&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVqiaqg1AB1NahT818hLNM75OfzQNsdDW6tWfCXYbNZfJrnHgdlPAFTMfibdmqYQ1ibhNt69VUe37Uz9Ka8nhqf8Md6zxSF7Ux0Xw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D21)

以前大模型一旦走错思路，往往要白白算完几万个token才发现全错。

现在，思维链每推进到检查点，程序就会自动提取最深7层的激活特征打分，一旦测出轨迹偏离正常分布，**当场触发回滚重算**`rollback`！

此外，**Qwen3-8B**也在零梯度更新下，不仅自主进化测试了**15000个Python调度策略。**

**而且**在AIME与HMMT 2026考场上，还将准确率从58.5%拉高到**65.5%**，同样狂涨7个百分点！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=a2aaeae0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FRvq8Ow69CYVMOapNpFn9Sd6wqdzAgqrvBKddbohOCWk3ibNfvfm94cGicNibFwNnQIic90ROxoVOO0zhWz8z7L03mwnKDEqiagRPsxChCUicTF8ks%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D22)

能省下算力实现逆袭，关键在于Qwen3-8B定制的这段代码。

32条并发轨迹每跑2048个token检查一次，满8条算出答案且榜首票数达第二名2倍以上，就**提前终止全员省下算力**。

而跑满12288个token未算完、重复率超0.35的「死循环复读」轨迹，则会被**当场砍掉重启并降权投票**！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e0cb7304&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FRvq8Ow69CYUnOEZqac4dDm1GC6ghoHjcHs3F4ibSGZ9vXdS9g3KyHnty9ib6qIB8eVpeOFRGVicsUGFEYSovBCkRYne91w6ZkDsXiaZkh6iblJmQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D23)

以上这四组实验，清晰勾勒出了通往超级人工智能（ASI）最关键的一步——**递归自我改进**。

模型卡在哪个算子、崩在哪个长度，不再需要人类盯着Loss曲线一点点猜，**AI****读懂自己的内部状态，当场写几行Python代码就能给自己的大脑动手术**。

从「人类调权重」迈向「AI写架构」，大模型已经开始亲手接管自己的神经网络，**AI真正自我进化的时代，已经来了！**

参考资料：

<https://www.doubleai.com/research/can-llms-redesign-themselves-as-they-train>

<https://x.com/doubleaicom/status/2041555517853270296>

<https://x.com/AmnonShashua/status/2041556445947908456>

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=1fc3b534&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FMy1Gumia3SKLeW5YKmZRUj1DicOJWicDUhqMc122V9S8icg9o3WlJxW962Q63Qp26ickjDaDMCCvFZgCc5Gvt1DibBLA%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

技术交流群邀请函

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=69ed5d76&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FN5gGFPMEm3B6B4eKDcfNt5VFLvBOq8S7oicKicuouHJxltjKNXAiaZs9SYym7mgmx7gkBnKyD2eibkaRJYwoBHwKDw%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b97113d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FhMjlYNLvPyRpUl2m3A1sdiawdLBktzcYbRjdeeXvJtOWbehuJxMOEUK9zxqK8c0PkoxZAVxv4B7PicGMo6sC3OcQ%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e59b7456&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FxicQVVic8TfFvDuZ1oRzgNicaicaRIsA1tE7Csu27FgSnBGgnbZNKdMLVbIwayvdMTA1Is6V3kp0SK7EDGjznOibzeQ%2F640%3Fwx_fmt%3Dpng%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=01b283fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FjXQJ6b7CBHrElKOJQFLgmPueLyQHuj0fhBniceibRlmRJm4q6XXHKNiatgoScO8o8bZqQ3cdibLgZQ7mxskx53yYow%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp)

△长按添加小助手

扫描二维码添加小助手微信

请备注：姓名-学校/公司-研究方向-城市

（如：小夏-浙大-大模型-杭州）

即可申请加入深度学习/机器学习等技术交流群

```
—完—

```
```
为您推荐

《跨语言大模型》最新综述

深度学习领域，你心目中 idea 最惊艳的论文是哪篇？

思考丨到底什么叫算法工程师的落地能力？

Transformer模型有多少种变体？看看这篇全面综述

从SGD到NadaMax，十种优化算法原理及实现

各种注意力机制的PyTorch实现
```

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf71411f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHpgibYGWufsgY4qN3ia41wc4y66JM27UM3DG7ynWr2dr8QNNRv5GuCiaZdQpsvNDu1xtSpJ5oODSDcHg%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp)
```
```

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=676cc3ca&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557692%26idx%3D1%26sn%3D35c855c3c74947bf71eb4241513a7e40)
