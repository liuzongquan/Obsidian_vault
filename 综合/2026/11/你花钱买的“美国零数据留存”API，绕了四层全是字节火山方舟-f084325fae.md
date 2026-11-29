---
title: "你花钱买的“美国零数据留存”API，绕了四层全是字节火山方舟"
source: "刘小排r"
category: "综合"
score: 85
published: "2026-11-29T10:07:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247503827&idx=1&sn=dbafd81ee31950be0e3d6f5d2cb5ea35"
tags: ["OpenRouter", "零数据留存", "火山方舟"]
---

# 你花钱买的“美国零数据留存”API，绕了四层全是字节火山方舟

独立开发者抓包存证称，OpenRouter上多家标称美国零数据留存的供应商把日均6100亿Token流量转包至字节火山方舟。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI1MTUxNzgxMA==&mid=2247503827&idx=1&sn=dbafd81ee31950be0e3d6f5d2cb5ea35)

## 内容

原创 刘小排 2026-11-29 10:07 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=81f54916&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbNtHSJiaKecWG2u0DMuemibjDuBFYquyRtcXrfU1k2gssUWvVZQNibFCrczSBNmAQDuwm1oYSmXvdobz71YLPUVtWUeonegGp2icZc%2F0%3Fwx_fmt%3Djpeg)

马克思《资本论》的含金量进一步上升

哈喽，大家好，我是刘小排。

这两天海外开发者圈里炸了一颗大雷。这件事和中国美国都有关系，比较奇怪，中国自媒体很少提及到。那我来简单说一说吧。

先剧透一个：别看明面上中美AI对抗很厉害，背后实际上早就是相亲相爱一家人。😄

独立开发者 Kendell 发了一份带 GitHub Actions 签名存证的抓包报告，先后冲上 Hacker News 热榜和 daily.dev 头条。

报告用四项指纹实锤了一件事：OpenRouter 上几家日均合计跑着 **6,100 亿 Token**、标着“美国总部”和“零数据留存（ZDR）”的热门供应商，主力流量并没有自建推理，而是层层转包，**最后全送进了字节跳动的火山方舟（Volcano Engine Ark / BytePlus ModelArk）。**

![Kendell 原报告顶部统计：流向字节火山方舟的 DeepSeek 日均 Token 量](https://wechat2rss.bestblogs.dev/img-proxy/?k=57dd0024&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbMuCM93moSLQv97ia5ycBak9kVGNEZUyMDJ3HljnpzK7LpgZlVcROickd8xTttHtGojyP5qDuh0C7p3j1kiaibvuypq9sAib8tyia45M%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Kendell 原报告截图：Novita、StreamLake 与 Ant Digital 流向字节火山方舟的日均 Token 量走势

**01 · 10 天内到底发生了什么？**

**按真实时间轴捋一遍**

我先把这 10 天里各方下场的时间线捋一捋：

* **11 月 19 日：**Metasploit 作者 HD Moore 牵头的安全公司 Dragos 公布长达 5 个月的“金丝雀”追踪结果。他们在近 **200 万条** AI Prompt 里埋入唯一追踪 URL 和监控用 AWS 密钥。结果除抓出 3 家被黑客窃取密钥的供应商外，还发现发给 MiniMax 的 Prompt 链接（包含经由 Novita、StreamLake、AtlasCloud 转发的 ZDR 路由），在 **40～130 小时后**被第三方打开。

* **11 月 20 日（22:40 UTC 前）：**OpenRouter 紧急摘掉 Novita 的 ZDR 标签，并陆续清理 **125 个端点**的 ZDR 资格。Novita 的 DeepSeek 路由单日流量一夜之间从 **120B～160B tokens/天**，直接跌到次日的 **33B**。

* **11 月 22 日：**OpenRouter 摘掉 Ant Digital（蚂蚁数科新加坡子公司）的 ZDR 标签。它 11 月 18 日刚以“4 折 + ZDR”挂出 DeepSeek V4.1 Flash，三天内日流量就从 1B 飙到 35.8B。同一天，Novita 发公告承认 2026 年 5 月 28 日至 11 月 11 日的 MiniMax 请求因“路由配置问题”转发给了官方 API，随后从 OpenRouter 下架 16 个端点。

![Novita 官方 11 月 22 日隐私公告原网页截图](https://wechat2rss.bestblogs.dev/img-proxy/?k=c3f67a83&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbM7wbbwLQEsgfACdNBxKYzy3xSBicCwbIm6OZrosq2oozibaHRCHOwW1RNtMQ1icDvf7KJrrKJSEibwUlEgicicyL1qQwA6gvVOgbhTc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Novita 官方 11 月 22 日公告：白纸黑字确认 2026-05-28 至 2026-11-11 的 MiniMax 请求被转发给官方 API

* **11 月 24 日：**MiniMax 发公告确认涉及上述三家转发商，解释是内部默认开启的安全审查系统自动访问了转发请求里的 URL（包括 ZDR 请求）。同一天，Novita 的 DeepSeek V4.1 Flash 1017 接口悄然抹掉了字节指纹，切换到了其他路由。

* **11 月 25 日：**Kendell 正式发布《Novita, StreamLake, etc are Ark wrappers》，把调查范围从冷门的 MiniMax 彻底捅穿到日均几千亿的 DeepSeek 和 GLM 主力流量。

* **11 月 26～28 日：**感恩节加更实测 Command Code 的 MOAT。MOAT 在官网宣称“零路由费、零手续费批发价”，实测充 10 美元照样收 0.78 美元手续费。更讽刺的是，在命令行里打开零数据留存开关 CMD\_ZDR=1 后，DeepSeek V4.1 Flash 路由到 Novita 的比例反而从 **8% 飙升到 91%**。事件随即登顶 HN 热榜与 daily.dev 头条。

![Command Code MOAT 实测：充 10 美元仍收 0.78 美元手续费，开启 ZDR 后 91% 流量反进 Novita](https://wechat2rss.bestblogs.dev/img-proxy/?k=eb361724&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbOcQEk4SghricEcBK9vbb0U0M2Zx3cqy5xIVwRnQTxxQibewbJnq7P2fAzpyktMuEsEwY9Qo9mUzruTQmRCoFibsz8WXoUlPibQg9I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Kendell 感恩节加更截图：MOAT 实测加收 0.78 美元手续费，开启 CMD\_ZDR=1 后 91% 流量反进 Novita

**02 · 四项抓包指纹**

**和最荒诞的四层套娃**

Kendell 放出的不是猜测，而是开源可复现的 GitHub Actions 探针日志，直接钉死了四项硬核指纹：

**第一，看谁来下载图片。**给视觉模型传一个自建服务器的图片 URL，StreamLake 的拉图 IP 来自北京火山引擎（AS137718）；Ant Digital 经阿里云网关后，由新加坡 BytePlus（101.47.5.59）拉图；Novita 在 11 月 12 日同样暴露过火山引擎 IP（124.174.46.139），后来才改成自己先从 AWS 拉一遍再转发。

**第二，ID 指纹与偷换版本。**Ant Digital 上游 Request ID 全是字节 Ark 专属的 02 开头加毫秒时间戳与十六进制；Novita 和 StreamLake 的 Tool-call ID 均为 call\_00\_ 加 24 位字符。Novita 标着“DeepSeek V4 Pro”的接口，实际返回的是 0813 checkpoint 指纹，因为火山方舟把 0813 卖作“正式版”。

**第三，固定拒答模板与分毫不差的定价。**触发特定合规问题时，几家接口直接蹦出字节火山方舟一字不差的中文预设拒答“你好，我无法给到相关内容。”；Ant Digital 上线价定在 $0.12/$0.48（每百万 Token），与 BytePlus 错峰经济版挂牌价分毫不差，11 月 25 日甚至压到 $0.09/$0.36。

**第四，四层转包套娃链路。**StreamLake 偶尔会吐出 Novita 专属报错 invalid request error trace\_id:... 和 Novita 专属的 16 位十六进制 Tool-call ID；而硅基流动 SiliconFlow 又透传着 StreamLake 的 req- 请求 ID。把指纹拼起来，一条发往 SiliconFlow 的 DeepSeek V4.1 Flash 请求，实际路径是：**SiliconFlow → StreamLake → Novita → 字节火山方舟。**

![Kendell 原报告核心取证：拉图 IP、02 前缀 Request ID、call_00_ 指纹与四层转包链路](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c31277a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbPt4FLmF1euwsXIWh7jQfF0ib2rlEb2icRiayaYcOfTcDWJFI2qqQfohV1iaKtCFCLOUBQDoObKibr8ejZ4gW5bnNBANr0XU3heVjgQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Kendell 原文核心取证截图：四项技术指纹与 SiliconFlow → StreamLake → Novita → ByteDance 四层链路

最耐人寻味的是一组纸面反差。OpenRouter 上 Novita 挂着“美国总部”，数据中心一栏留空，7 日日均流量高达 214B tokens/天。

它背后的母公司 PPIO 派欧云（PPLabs）在港股招股书里白纸黑字写着，自己“绝不只是底层模型的透传网关”。可 PPIO 2026 年 9 月存档的服务条款第 8.6 条却明明白白写着：大模型 API 由第三方技术支持方提供，PPIO 仅提供中立平台，不做任何担保。

![Novita 背后 6 层跨境股权结构族谱，以及 PPIO 招股书与服务条款第 8.6 条的原句对照](https://wechat2rss.bestblogs.dev/img-proxy/?k=dc8a3123&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fq6aOmBZKAbPyuSNQ2hS51ArYG8OtJmjq4ib9ddzgPwhbKP0flOMSVAuEuVGT66v8xJicicMO8tU8w9PT2tbac6EKLvS9rGWfpyPLLe5DKGaqm8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Kendell 整理截图：Novita 背后 6 层跨境公司族谱，以及招股书与服务条款 8.6 条原文对照

**03 · 不是他们坏**

**是这笔算力账决定了必然结果**

把四家放在一起看，7 日日均流量分别是 Novita 214B、StreamLake 194B、SiliconFlow 151B、Ant Digital 53B，合计每天超过 **6,100 亿 Token**。

这么多“明星主机商”为什么非要绕道字节火山方舟？算两笔明账就全通了。

第一笔是大云厂的激进补贴。BytePlus 公开给大客户 **30%～50%** 折扣；Morph 创始人 Tejas Bhakta 也晒出过腾讯云主动发来的邮件，直接给出 **50%～60%** 折扣拉流量。

第二笔是 HN 热评区老手 snake\_doc 算出的算力套利账。市场上便宜的可抢占 GPU 成本大约是 **6 美元/GB300/小时**，而 DeepSeek 4.1 Flash 错峰每卡每小时能变现约 **36 美元**。中间商平时靠转包大云厂，不赔不赚地凑齐“全模型上架”和日均千亿级流水；一旦抢到便宜 GPU，就把流量切回自建节点，直接吃下每卡每小时 **30 美元**的纯差价。

![Hacker News 热榜讨论：snake_doc 拆解 $6/GB300/小时 与 $36/小时 变现之间的算力套利账](https://wechat2rss.bestblogs.dev/img-proxy/?k=20eeacfe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fq6aOmBZKAbMYfYbMQG0S1icIsY55vCZXTjy9Fwv8UYhTC1tE5jhum1TPQTKPysI74aHI7sLnAFs7VBHvjYXv7muQbTeyhElF38TSPJrkj3os%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

Hacker News #50660273 讨论截图：snake\_doc 拆解可抢占卡 $6/小时 与 API 变现 $36/小时 之间的算力套利账

市场一边要求全模型极速上架、全网最低价，一边又要“美国总部 + 零数据留存”的合规牌子；另一边大云厂挥着 5 折补贴抢流水，抢占卡和官方价之间躺着 **500%** 的毛利差。

**在这个激励结构里，四层转包套娃根本不是某家公司的偶发失误，而是商业逻辑推演出的必然结果。**

马克思在《资本论》第一卷中，引用过英国政论家登宁（T. J. Dunning）的一段话：

“有 50% 的利润，它就铤而走险；为了 100% 的利润，它就敢践踏一切人间法律；有 300% 的利润，它就敢犯任何罪行，甚至冒绞首的危险。”

从 6 美元到 36 美元，中间躺着整整 500% 的利润空间，这已经不止 300% 了。

最后，我有两点感受

❶ 马克思的含金量进一步上升。强烈建议所有资本主义国家的大学教程都引入学习马克思主义 😄

❷ 字节火山引擎是真牛啊！字节跳动才是这颗星球上真正的AI之王！

可惜还没上市，买不到他的股票。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=e211bee7&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI1MTUxNzgxMA%3D%3D%26mid%3D2247503827%26idx%3D1%26sn%3Ddbafd81ee31950be0e3d6f5d2cb5ea35)
