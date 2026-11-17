---
title: "最强GPT-6 Astra只对26.7%，Einsia AI发布的Visual Cipher Bench难住顶级AI"
source: "大模型智能"
category: "人工智能"
score: 80
published: "2026-11-18T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557766&idx=1&sn=a09e3130a68ef876de2ba07d8ef0860f"
tags: ["Visual Cipher Bench", "长程视觉推理", "Navers Lab"]
---

# 最强GPT-6 Astra只对26.7%，Einsia AI发布的Visual Cipher Bench难住顶级AI

Einsia AI旗下Navers Lab发布Agent视觉推理基准Visual Cipher Bench，40道看图题中最强模型GPT-6 Astra仅答对26.7%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557766&idx=1&sn=a09e3130a68ef876de2ba07d8ef0860f)

## 内容

大模型智能 2026-11-18 00:00 吉林

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=954c9a5b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FrjiclujBklTxN4ia8ib3lfuxJ8YaAlI3ia3iaoIpnzjNuE4lFibqic0ibjhObref3VCsWfrryIUqGIicUDqLgfWXUf6zXuuswNCZZKEV2MuiaeV3PW1x8%2F0%3Fwx_fmt%3Djpeg)

DeepSeek、Qwen、Kimi视觉推理任务竟一题未对

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8777727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHqWcR3NuRDHQTIHe0eLQUFrREnufEp22trTOia1ibgkxPcMbITbjZ5JtVUqTsy8QE0msuytdMvkUCIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

大模型智能｜分享

来源 | 新智元

修 bug、写功能、跑长任务…… 今天的 Agent 几乎都能做。因为要求有文字说明，做错了有测试报错。

那如果规则只画在图里呢？

一张黑白线稿，几个编号，几条箭头。没有题干，没有选项，做对做错也没人告诉你。

所有线索都在图里，很难转成文字，只能反复看图、提假设、再回到图里验证。这就是长程视觉推理。

8 个前沿模型、3480 次尝试：最强的 GPT-6 Astra（max）只答对 26.7%，DeepSeek V4.1 Flash、Qwen 3.8 Max、Kimi K3.1 Pro 三个模型一题没对。

更戏剧的是：只要用一句话点明规则，总体准确率立刻从 12.2% 跳到 51.1%。

近日 Einsia AI 旗下 Navers Lab 发布 Agent 视觉推理基准 Visual Cipher Bench。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=8ce4e7da&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqEiaPjakiaibptmgiamEXUl2uibicNsuqnkthdl8hqICVuibJDjT3D2vPCszyJicI6wicibxYbF5nwRCVcWXiazgpfDJ1SpqtOZnuFm1Lg3Gc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D1)

40 道原创视觉谜题，67 张黑白线稿，它考的是长程视觉推理，正好卡在现有评测的空白上：

* 视觉评测大多是单轮问答，题目问什么写得清清楚楚，推理链很短
* Agent 评测几乎都在文本和代码里，就算用到图像，也能靠试错拿到环境反馈
* Visual Cipher Bench 两头都不给：线索只在图里，对错没人告诉你

40 道题共用同一句指令：看图，把最终答案写进文件。

哪些图形是样例、哪些是待解的输入、答案是单词还是数字都得自己看。

40 道题分为四类，每类 10 道：

* 空间操作与模拟：折叠、旋转、投影之后长什么样
* 逻辑约束与规划：从图里读出约束，走通唯一方案
* 规则归纳：从几个样例里悟出这道题独有的规则
* 知识解码：认出摩斯码、盲文、文字游戏这类 “暗号”

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=aefb4e6a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqEttHIDnQU4L0ePxS0HcWQYIqCtKtOykTOp4VWs6s4Va3CMOU4xfDPC9yaWiaO2X5vango6Db9EOMicmia7xibvxpgZbCqOuMfX7yQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D2)

* 论文题目：Visual Cipher Bench: Benchmarking LLM Agents on Long-Horizon Visual Reasoning
* 项目主页：<https://lab.einsia.ai/visual-cipher-bench/>
* arXiv：<https://arxiv.org/abs/2611.16861>
* GitHub：<https://github.com/Einsia/Visual-Cipher-Bench>

***01***

**成绩单：榜首不到三成，三个模型 0 分**

8 个模型、29 种推理强度配置，每种配置跑三遍。按各模型的最佳配置排：

* GPT-6 Astra（max）：26.7%，平均每轮解出 40 题中的 10.7 道
* GPT-6.1 Sol（max）、Claude Opus 5.5（xhigh）：并列 21.7%
* GPT-6 Luna、Claude Sonnet 5.5：0.8%，三轮 120 次尝试，各只对了 1 次
* DeepSeek V4.1 Flash、Qwen 3.8 Max、Kimi K3.1 Pro：0

29 个配置，没有一个摸到 30%。

而且没有中间地带：前三名每轮能解 8.7～10.7 题，后五名几乎为零。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=01dd9295&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqEiajdS2dpgQ5MFR7yInzOeJRFBugrLjVqMLuXBVKhMDUvTj6GwuRWDKC1BB7vWV8Fo7ofDYW1KeaIicpuzQG1f2jcvtGkiaXQiamo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D3)

***02***

**规则归纳，870 次尝试只对 5 次**

29 种配置 × 40 道题 × 各跑 3 遍，一共 3480 次尝试。按题型拆开，偏科偏到离谱：

* 空间操作：22.8%
* 知识解码：3.3%
* 逻辑规划：2.4%
* 规则归纳：0.6%

榜首 GPT-6 Astra（max） 在空间题上能拿 80%；换到另外三类，没有任何配置超过 13.3%。

在规则归纳这个类别的 10 道题里，870 次尝试中只对了 5 次。

区别只有一个：空间题的规则通常直接画在图上，照着做就行；规则归纳类的，得自己悟。

更扎心的是，那 5 次里还有靠蒙的。这些谜题的答案大多是一个英文单词或短语；有的模型根本没找到规则，只是手头凑出的几个字母刚好能拼成一个和题面主题沾边的词，就把它交了上去，碰巧对了而已。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca8ed29b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5L8bhP5dIqH9f32odfiah7lBknROK1TbGnIN9fVAY3qec1U0s9QDSG4FzpyDd65qliapcyKnx4U8yevjmxp8YsBYa5643IlticwQIpT7heyfZw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D4)

***03***

**一句核心规则提示准确率从12.2%提升到51.1%**

既然卡在 “找规则”，那直接把规则告诉它呢？

Einsia AI 研究团队挑了 10 道题，给 GPT-6 Astra、GPT-6.1 Sol、GPT-6 Luna 各加一句提示：只点明核心规则，不给中间状态，更不给答案。

* 总体：12.2% → 51.1%
* 规则归纳：0% → 85.2%
* GPT-6 Astra：23.3% → 70.0%
* GPT-6.1 Sol：13.3% → 66.7%
* 超时次数：90 次尝试里，从 51 次降到 29 次

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=23fcfbe6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5L8bhP5dIqF3mfBaut5RPJS1vicic0sVxK4xDArY57ubparic7RYbLXvVSJJrcHCUEOIXoedCBn3BicicjDSxoTtx4lcsJkSKW3wTiaSfDNNaUoHw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D5)

会不会只是 “多给一句话” 本身有用？团队做了对照：另写一句只讲 “怎么表示题目状态”、不讲规则的提示，准确率只到 16.7%。

起作用的不是提示，是规则本身。

不过规则也不是万能药：逻辑题给了规则也只有 22.2%，因为对于这些，执行本身就是困难。

***04***

**AI 的两种输法：赌徒和苦力**

翻开失败的轨迹，输家只有两种。

赌徒，押一把就走。 找到一条只能解释部分样例的规则，剩下的看都不看就提交；实在悟不出来，干脆按题面主题押一个词，有的还一边承认 "没解完" 一边交卷。

苦力，埋头算到底。 不缺工具调用，缺的是收网：要么在通用规则里大海捞针，要么明明找对了机制，却把所有组合挨个枚举，就是不用题目的约束剪枝。直到时间耗尽，答案也没解出来。

赢家两样都不做，而是先写下几个候选规则，把每个样例当成一道验证题逐一筛，只剩一个才动手求解。

赌徒只用了一部分证据，苦力拿穷举代替证据。可图里的样例，本身就是测试用例。

***05***

**真实世界，从不给题干**

一句话提示，准确率就能从 12.2% 跳到 51.1%。

很多时候，AI 和答案之间只隔着这一句话。

可偏偏是这句话最难。文档会写需求，测试会报错，真实世界什么都不说，没有人会提前告诉你，眼前这堆线条该按什么规则去读。

自己看，自己猜，再回到图里自己验证。因此长程视觉推理，是 AI 接下来要补的课。

从 “看图找不同” 到密室逃脱，人类一直拿解谜来丈量聪明。现在轮到 AI 站到这把尺子前，第一次量出来的成绩是：26.7 分。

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

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=fc002f10&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557766%26idx%3D1%26sn%3Da09e3130a68ef876de2ba07d8ef0860f)
