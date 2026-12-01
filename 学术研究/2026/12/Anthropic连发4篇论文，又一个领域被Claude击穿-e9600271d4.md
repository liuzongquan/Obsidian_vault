---
title: "Anthropic连发4篇论文，又一个领域被Claude击穿"
source: "PaperAgent"
category: "学术研究"
score: 85
published: "2026-12-01T11:26:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514141&idx=2&sn=2043281fccb24b58a4024b2fecf130bb"
tags: ["Anthropic", "格密码", "Lean 4证明"]
---

# Anthropic连发4篇论文，又一个领域被Claude击穿

Anthropic称由未发布的Claude研究模型完成4篇格密码论文，主要定理均附Lean 4机器证明。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247514141&idx=2&sn=2043281fccb24b58a4024b2fecf130bb)

## 内容

PaperAgent 2026-12-01 11:26 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5d99284&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAAw5YFGbibg5GZOW8vmRYtry6hllxGkESIw8T8Cz9oWPcCbzficibInwlDyibUFhQCHib9EhUaq4p8NmJUWgvIaEw8U4BN4Vibkib43E%2F0%3Fwx_fmt%3Djpeg)

刚刚，Anthropic官宣：一次性放出**4篇格密码论文**，结果由**尚未发布的 Claude 研究模型**发现，全部主要定理配有 **Lean 4 机器证明**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=780b2c94&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAV9Fzib60skOruzcmxNL8ecOg02qbtETiblyoREGhQLclJ5YbzG1NHpPZW6GRZ8cdHgM1z04v7VibmCGj1onLicZqnglaTyibOEqhI%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

格密码不是冷门分支，它是 ML-KEM、ML-DSA 这些**后量子国家标准**的数学地基。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a066da0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwBTGASjo6rh0DsibncomAia7RvmTwzpWo9wQsgwwURJX3FjcpMHibuJTI4Log0DOm7SQ0y7YhReI8b1RaMiaeXOr3SNcD0X694032U%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## 四篇论文，一张作战地图

先亮全貌：**一篇主攻，三篇主守**。

* **论文1，283页**：针对结构化格的拟多项式时间量子算法，是本轮攻势核心。
* **论文2、3，共209页**：把 SVP 到 SIS、LWE 的归约推进到平滑参数以下，并证明对偶攻击的逆命题。
* **论文4，49页**：经典计算下 GapSVP 到 LWE 的新归约，把逼近因子从 Õ(n²) 压到约 Õ(n)。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=775f3d75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwAySKQHYHSZ05gibvZa9ZSGvBRKtlSzEicdO8CBaGOWuJ6ahsedxjIgsqibQO6jb3THYHpl8KZKXGOSuzRSHicznTibJcHa1RgfN6ibs%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*论文1的主定理依赖网络：离散高斯采样器是总电源，Module-LWE、NTRU 等结果是末端的灯泡。*

## 量子算法首次在渐近意义上超车

论文1的主工具，是**在对偶格上采样离散高斯**，宽度压到 O(√m)。

由这一件工具，引出一串连锁反应：任意旋转整数格的正交基、分圆域理想格的短向量、模块格上 SVP 与 CVP 的线性因子近似，以及**随机 Module-LWE 实例的拟多项式时间量子求解**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=061ef925&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDOfHtNUCD3QHiaRtI0XIibdIDvjBm62nb10S117d2kyv0so7KMBRa8nnB2iaEo8VGiaSnn7S8dXhdvDRg6xRg0AbOribwI7v1Uk3oE%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*论文1 Table 2：模块格上的主要算法结果，Module-LWE、Module-SIS、NTRU 均在列。*

**ML-KEM 和 ML-DSA 的安全性正建立在模块格之上**。在此前的知识里，没有方法能在渐近意义上跑这么快，这是第一次有人把理论曲线压弯。

## 先别慌：你的加密并没有裸奔

但作者亲自给算法贴了标签：**galactic，银河级**。

* **渐近更快，只在超大密钥尺寸下成立**，远超现实使用的参数。
* 对真实密钥尺寸，新方法**仍远慢于现有攻击**，团队实测也无法把它扩展成实际威胁。
* 外部密码学家组成的 CIRG 给出独立评估：即便**2的1000次方次量子操作**，也远低于攻击最小参数 ML-KEM-512 所需的成本。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=fe65dc4d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwC43EVhBicIoqnfpYu7YOOZ3icxCib5xfGfAX9dg2NicicKourlgvKfnVLecPmPm88lniaClMvFPVrPMsE9deMALT03ZgtGMLTztc5FY%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*论文1 Table 1：所有结果均为渐近界，作者在摘要中明确标注对 ML-KEM、ML-DSA 的现实参数不实用。*

所以结论很清楚：ML-KEM、ML-DSA 依然是**最强的公钥算法之一**，后量子迁移继续，别踩刹车。

## 另外三篇：给非结构化格递上护身符

如果说论文1让结构化格蒙上阴影，其余三篇则反向加固了**非结构化格**的地基。

* **论文2**：把 Ajtai 与 Regev 的经典最坏到平均归约扩展到**平滑参数以下**，回答了 Lyubashevsky–Micciancio 的公开问题。
* **论文3**：证明**对偶攻击的逆命题**，并在低噪声率下给出 SIVP 与 LWE 的量子等价。
* **论文4**：公钥加密的经典归约因子从 \*\*Õ(n²) 改进到约 Õ(n)\*\*，刷新多项式时间归约的纪录。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=58c5b94b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwAtXEgLxF24UZy3e4icJD3n1wticr1o1m6r55OKyfkA6qdTQFpiboWq58ls4icOLkBQYxZesZyEibibibct2bRJOS9Y0p5AAicqG7xnbqQ%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*论文2 Table 2：经典与量子归约的主结果一览。*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8b586526&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwA7aoz6B82rGngPfRnv7CeiaiastibuEjrUpeadNvUU25ibtlZgmxHibebeiboXw8Qg0iaEibwaq3Q6stW7Ov9LuIBfw05Vxa0GcHydOvM%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

*论文4 Table 1.1：与 Regev 09、Peikert 09 等历史结果对比，逼近因子显著收紧。*

**攻的一面是警报，守的一面是信心增强剂**。

## 比结果更值得记住的：Claude 的工作方式

* **发现**：全部结果出自未发布的 Claude 研究模型。
* **验证**：Lean 4 形式化同样由 AI 撰写，覆盖**132条主定理与190条中间定理**，核心证明不依赖任何未证明假设，只基于3条标准公理。
* **披露**：11月16日草稿先送外部密码学家与美国政府审阅，30日论文与证明全文公开，交给整个社区检验。

数学攻防的下一幕，很可能是 **AI 找裂缝，AI 打补丁，人类当裁判**。这一次，被击穿的是格密码的渐近理论；下一次，会是哪里？

```
https://github.com/anthropics/formal-math/tree/main/lattices
```

[动手设计AI Agents：（编排、记忆、插件、workflow、协作）](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247492838&idx=2&sn=1e25832e7300ef312721325d0def30b4&scene=21#wechat_redirect)

Loop工程已死，Graph工程永生

[一篇Loop+Harness的自进化Agent最新综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508769&idx=1&sn=1c079514aee90450f55fccb41c7ec282&scene=21#wechat_redirect)

[2026，做Agentic AI，绕不开这两篇开年综述](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247508495&idx=1&sn=309c84ca5c2822416fddc1a9dd4f6048&scene=21#wechat_redirect)

已经读到这了，不妨点个👍、❤️、↗️三连，加个星标⭐，不迷路哦~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=3097cc1e&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247514141%26idx%3D2%26sn%3D2043281fccb24b58a4024b2fecf130bb)
