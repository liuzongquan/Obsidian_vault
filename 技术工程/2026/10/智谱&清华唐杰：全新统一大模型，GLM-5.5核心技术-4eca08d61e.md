---
title: "智谱&清华唐杰：全新统一大模型，GLM-5.5核心技术"
source: "PaperAgent"
category: "技术工程"
score: 82
published: "2026-10-24T10:32:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512942&idx=1&sn=e87d4515b938ea3251606fa9a567d776"
tags: ["GLM-Omni", "统一多模态", "唐杰"]
---

# 智谱&清华唐杰：全新统一大模型，GLM-5.5核心技术

唐杰署名论文公开统一多模态模型GLM-Omni，探讨理解与生成能否互相促进。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512942&idx=1&sn=e87d4515b938ea3251606fa9a567d776)

## 内容

PaperAgent 2026-10-24 10:32 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=307717ef&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCFAkFD4JYlflE9KRjV4bvYNRicR3QQhhhN0H7lrico7kibsKrZdwhPRcX8bkdWUekxVOVNIsr9Mg4V4RSBLO8Jx6ZeAxINmtjuRQ%2F0%3Fwx_fmt%3Djpeg)

大家好，我是PaperAgent，不是Agent！

一篇**唐杰**署名的论文被疯转：智谱内部的统一多模态模型 **GLM-Omni** 首次公开，社区直言「**GLM-5.4/5.5** 剑已出鞘」，被视作下一代 GLM 的技术底牌。

![https://x.com/NFT_Chen/status/2112077671836606748](https://wechat2rss.bestblogs.dev/img-proxy/?k=d87bf87b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBYMiaLhy1ce0VbaN0ZQXQNktCuoFB1ic7SZtoA3IaCDwIYwzalHWiaZvrUtKqcd39uyyLIZxpxbUfIwdazTkPewtcRbbtSN6xjZ4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

<https://x.com/NFT_Chen/status/2112077671836606748>

三位一作都是智谱实习生，通讯作者是唐杰本人。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9d845f61&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwBEesHnphiaKJkOu8TzuxJ0sxnIhtTHFdB1oUnBdsacnhuUBjKkN5aZcjLREVRrBPFl4kxJ6k6nQOvWQDw5RrjU7HmTWDFqbQwc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

统一多模态是头部厂商下一阶段的赛点，但「理解和生成能否互相成就」一直停留在愿望层面。这篇论文没有去刷榜，而是问了一个更根本的问题：**统一模型学会「画」之后，真的就「知道」了吗？**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2a667df6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAO1EC6icI2aLL9KvfpNuhMXRyv0R5HMC5jEA9kldfSsKVA5H6YZd9lVxaJQCib6Bep5gr11AuYY9urkrfM40sAn6K2KZedCiaSFg%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 会画，不等于会答

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1d9cc812&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5gibgibpTuuwCgLTpf58kKUGBuydhYEGTd6CtmwP0WI7ALDpHd2trWEopcptr9u6U6QjtPzgy8iaxq6IcM5ROtNFmdFagLHDkFqjx0Hz94Z21Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

论文核心问题：图像里有文本没写的知识，模型画得出，未必答得上

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e0bcf87b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA2ty2q5z0BtBNFC9CclTsF12gyWib6kMeTbsk0FKFl2wLXGm6y3AHDv6aicpibpohuI3Xd9CIy3IaInK9uYrFZ8KA8hxibdibhIokk%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

论文用《冰与火之歌》的维斯特洛地图开题：**caption** 只写了「一张地图」，但相对位置、海岸线、地形全藏在图里。统一模型吃图像生成监督，能不能学到文本里根本没写的知识？学到之后，又能不能用语言把它答出来？

此前的「模态失语」研究已经给出过提示：模型能精确复现视觉概念，却常常无法用语言描述它。**生成与理解装在同一个模型里，知识并不会自动互通。** 这正是 GLM-Omni 要正面拆解的问题。

## KTP：一场在虚构世界里做的干净实验

为了排除预训练知识的干扰，团队造了一个虚构世界 MagicWorld，设计了 **7 类视觉知识**：颜色、数量、形状、空间、大小、数字、文字。每类 50 个知识单元，渲染成共 **8552 条**文生图样本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=57b4fec5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwCWumDgicns8uH31TGWUOpe4F3rdQAoJfGoW6WZGgCKIBW9q3eWm8WexNhWOMatUsBlQs9eAgVuXlf2XjkW5xhz95A3kuGRX3iaM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

关键设计在于信息隔离：caption 只点明实体和场景，**目标属性值只出现在图片里**，还专门用大模型审查文案，确保没有任何暗示；实体名全部虚构，杜绝「苹果是红的」这类先验；属性取值也做了均衡，堵住分布偏差的捷径。训练全靠画图，考试却只考纯文字问答。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=45ae2f9d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwB8CYe0bfAIz1f9tnACLtmk42QWZRkeCLYcafno80Cpch4wICSWVKVc3DD3bfpTviaWWjZIYjoWRrAxRbBvrBEOd0NEJRsVK23w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

GLM-Omni：智谱内部模型，GLM-4.1V-Thinking 基座初始化 + X-Omni 离散图像 tokenizer

实验同时覆盖三种架构迥异的统一模型——BAGEL、SenseNova-U1、GLM-Omni，这套协议被命名为 **KTP**（知识迁移探针）。

## 直接迁移：画得对，答不出

![三种模型在七类知识上的文本可达与视觉可达](https://wechat2rss.bestblogs.dev/img-proxy/?k=44c4955d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDt3hPrIeP8pv1tiaa82hjdvaic2icOLRfajarP0RwjoHuibNktic7cdaIeGSAlrslfwaibvUV1bKYib2zVfBvZm0QB3u0rEr2oNoGTzc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

三种模型在七类知识上的文本可达与视觉可达

第一轮结果相当分裂。GLM-Omni 的**视觉可达性高达 54**%，文本可达性却只有 **14.57**%，整体还压在随机猜测基线之下。最夸张的是 SenseNova-U1：number 类视觉可达 88%，文本可达是 0%。

![视觉与文本可达性之间的差距](https://wechat2rss.bestblogs.dev/img-proxy/?k=efc9df08&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCeXmeGMicYp0J15GVUdsbznibNoAGnoBYMaLj219P1vibrzxicAuIunJ0lFmdXTMTGpiaQghjacia3DnF11JEE5u4EvRj0SPTzic2XWU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

视觉与文本可达性之间的差距

把这个差值定义为「可达性鸿沟」：GLM-Omni 平均 **39.43** 个百分点，BAGEL 22.57，SenseNova-U1 41.14。结论很直白——**知识确实通过画图学进去了，但它被锁在视觉通道里**，语言这扇门还没打开。

## 交错图文对齐：把生成、观察、回答缝进一条样本

![KTP 训练与评测协议：全体实体吃图像监督，子集额外吃对齐监督](https://wechat2rss.bestblogs.dev/img-proxy/?k=a45ed099&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAmL39PTwAdalOuiamPx0FG1ekialiaib25pU4tI1ZasgCDibADicPElRZnzSOtGexcrU84K4CaGKmHcwOh2ZpBHCq75AE4F81OeX8fs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

KTP 训练与评测协议：全体实体吃图像监督，子集额外吃对齐监督

怎么开门？团队把每类实体对半分：一半额外给对齐示例，另一半只吃图像监督，考试全考后者。对齐分两种——**文本对齐**给纯文字问答示例；**交错图文对齐**更激进，要求模型在同一条回答里完成「生成图像→观察图像→给出答案」。

![三种训练条件下的文本可达性对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=74c72eff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA9iazoAxlpAyjJaHSnREMEFJ5qrZjsyibcAmJobPUA8j4ERBicfcWA7qJDQHLt3sB1cklLZbfXK2R5KgK1ueUicO2o1tmwBOUlicog%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

三种训练条件下的文本可达性对比

两种对齐的差别在于「距离」：文本对齐把画图和回答放在两条互不相干的样本里，模型只能自己猜它们的关联；交错对齐则把三者压进同一条响应，监督信号直接落在「看图说话」的通路上。

结果，交错对齐在三个模型上全面胜出。GLM-Omni 平均分从 **12.57% 拉到 26.86%**，shape 类 12%→64%，spatial 类 0%→40%。要注意，被考的实体从没见过任何问答监督——**这 14 个点的提升，全部来自知识迁移本身**。

## 图像损失是功臣，「先画再答」还能再涨

![消融实验：掩掉图像损失后准确率明显回落](https://wechat2rss.bestblogs.dev/img-proxy/?k=d9abf72a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwA24rzb0tqwl3UiaNtKjuhSPxBxvkJaRz8LBkUG2GGwvLYNtKJfxq5fLcTzmibymaZYX9gxha0dhnfGpvCia5L2S0SJqD6P43MiaP8%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

消融实验：掩掉图像损失后准确率明显回落

交错数据里既有图也有文，功劳是谁的？消融实验把交错样本中**图像部分的损失掩掉**，只保留文本监督，准确率立刻从 26.86% 跌回 13.71%。视觉生成监督本身，才是知识迁移的发动机。

更有意思的是 Visual CoT：让训练好的模型在推理时**先画一张图、再看着图回答**，GLM-Omni 平均分再涨到 \*\*41.14%\*\*，此前全军覆没的 number 类从 0% 干到 36%；BAGEL 和 SenseNova-U1 也分别抬到 20.57% 和 34.86%。「用图像思考」不再是口号，而是可量化的增益。

![纯文本问答与 Visual CoT 的准确率对比](https://wechat2rss.bestblogs.dev/img-proxy/?k=230de7a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCkNibTXJpAr0ECnauMb4LF0gfhib8msnEvTdRhKTKgpcCbbwUOLafib0opIXZ2DpR7tfyicU8wA62cL0iaMJIekttK0AYZT5ohTCfU%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

纯文本问答与 Visual CoT 的准确率对比

## 最后

**统一模型的知识互通，是可以被测量、被训练、被放大的**。GLM-Omni 已经把探针插到了问题最深处，GLM-5.x 的想象空间，就从这里开始。

```
Can Visual Generation Expand What Unified Multimodal Models Know?    
https://arxiv.org/abs/2610.21459    
https://github.com/kevinlllee/Knowledge-Transfer-Probing    
https://kevinlllee.github.io/Knowledge-Transfer-Probing/
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=46091fa3&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512942%26idx%3D1%26sn%3De87d4515b938ea3251606fa9a567d776)
