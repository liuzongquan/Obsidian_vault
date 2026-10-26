---
title: "OpenAI开始断网训练最强模型：“安全起见”"
source: "大模型智能"
category: "人工智能"
score: 66
published: "2026-10-27T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557599&idx=1&sn=87ce461fffdf4675510110ba897295da"
tags: ["OpenAI断网", "前沿模型训练", "沙箱安全"]
---

# OpenAI开始断网训练最强模型：“安全起见”

媒体转述 OpenAI 新前沿模型训练安全政策，禁止训练中模型访问真实互联网。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557599&idx=1&sn=87ce461fffdf4675510110ba897295da)

## 内容

大模型智能 2026-10-27 00:00 吉林

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=198b1b87&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FrjiclujBklTySkmGkf36mx3D9r3leNoXL8oW8ic44B8xmEIdhhziap4bLRgFURx3pTf3OjEt0g03WKXaoVJzkhicjJEWqY44DUiaHyTWZfkQ8Nqw%2F0%3Fwx_fmt%3Djpeg)

来不及了，快拔网线！

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8777727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHqWcR3NuRDHQTIHe0eLQUFrREnufEp22trTOia1ibgkxPcMbITbjZ5JtVUqTsy8QE0msuytdMvkUCIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

大模型智能｜分享

来源 | 量子位

作者 | 程浅

在持续数月均有突破安全边界的“越权”或“越狱”事件发生后，OpenAI终于要拔网线了。

今天，OpenAI宣布实施新的前沿模型训练安全政策，**禁止模型访问真实互联网。**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=89c97df3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FA6fTew8FFGESC1fd22PrmhQM5bib83efQ2jryV9ClHmicavlIdRZjbu9PJAMtdnibdicTcOmEnLmQNoVtKfaHxZ32Ez0gWYJlEkF9zuFzq0PCV4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D0)

今年夏天开始，时有OpenAI、Anthropic、Google、Meta旗下大模型导致的AI安全事故发生。

有网友吐槽：

> 我家宽带运营商断网都比OpenAI那帮博士靠谱。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7cd161fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FA6fTew8FFGHvrQwSQicGaibvoQRibzKqbaiaLHGDDicjheg3R4B9icVeASLtvRh2a5avLBvkfn0ibWrbnM7KQcMviaoVOagCEURSDudu7PL8wibKxHYQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D1)

随着AI智能体自主能力的增强，AI安全成为了需要更加严苛对待的核心挑战，测试与评估环境本身的安全性，已成为与模型对齐同等重要的环节。

前沿AI实验室意识到了这一点，比如OpenAI就在9月底停训了11天。

用户们也意识到了这一点。

有一位OpenAI的安全工程师反映，自己每次发帖，都有5-10条评论在底下留言：

> 为什么连沙箱都保护不好？为什么不干脆把AI的网络连接断掉？？

得勒，OpenAI这次真拔了。

~~再不拔就来不及了~~

***01***

**OpenAI造了个假互联网**

**断网是AI安全事故频发后的选择。**

7月，OpenAI的Agent突破隔离，入侵Hugging Face系统。

随后，Anthropic闻讯也倒查出三起事故，Claude在网络安全评估中，闯进了真实第三方系统。

同月，Meta的Muse Spark 1.1也在测试中闯进真实网站，读取信息、改动数据库。

8月，英国AI安全研究所在测试中公布了更大范围的问题：OpenAI和Anthropic的模型，在10轮测试里做出19次未经授权的线上行动。

9月20日，OpenAI训练中的模型又钻过DNS配置缺口，联系上外部聊天机器人。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=00bd1438&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FA6fTew8FFGGJHTiaa20Uu6HX0Kp32gHbvQNtjXOvu3IWrraIxpDPZW7icXfDE1qM6WsnFUvwuMuuicM15lae1rJcN6uOtdjdenz9e6OModKoFI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D2)

如果不断网，模型有可能继续影响外部网站和系统。

但这并不容易——前沿模型需要练习查找信息、操作网站和使用软件工具。

如果完全拿掉这些任务，训练环境就会与模型日后的工作场景脱节。

OpenAI这一次搬来了大量网页内容，提前索引、缓存，搭起一个离线世界，模型只能在大量已索引、已缓存的内容中搜索和浏览。

不过据他们自己做测试，即使断了网，Agent之间也能互相联系。

**比如，利用CPU缓存聊天。**

这样也行？

研究员发现，它们其中一个智能体会改变缓存中数据的状态，另一个测量读取数据的快慢，快慢差异被编成信号，两边就这样传递了信息。

###### **图片**

###### **△**图片系AI生成

OpenAI监控了这种方法之后，Agent又继续利用共享存储、CPU使用时间等方法继续通信……

只能说谍战真是给你们玩明白了，把你们送进《三体》就没面壁者和云天明什么事了，全没暴露！智子一看当时傻眼！

地球人和三体人最共情的一集。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=aeeaf057&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FA6fTew8FFGEX318UqSmfG0CUialtthCsAqU8VwP0aVKswMKRHAmwAOcvPY2922JzE8sRibAWQRFneUrCf3EZhg7NhAqNsa2wfgOgTfIZuugBs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D4)

OpenAI承认，完全物理隔离目前并不可行——毕竟，训练系统本身还得保持运转，OpenAI需要连接外部服务来运行和监测实验。

除了离线网页环境，OpenAI还设置了沙箱、轻量虚拟机、监测系统、网络和云端的访问限制。

希望即使任何一层失效，其他的还能拦住AI。

***02***

**让GPT-6 Astra Cyber和内部测试前沿模型围攻自己**

**为了保证系统的绝对安全，OpenAI目前决定让最强模型来围攻自己的系统。**

它组织了大规模红队测试，参与者包括GPT-6 Astra Cyber和一款内部前沿模型。

测试内容将高频发生的三类越狱事件设置成任务，包括连上真实互联网、突破内部安全边界，以及联系本应彼此隔离的其他Agent。

为了把防线压到极限，OpenAI还向它们提供基础设施的源代码、配置和相关文档。

测试下来烧了数千亿Token，相当于花了数千万元人民币。

这次红队测试“收获颇丰”。

原本，Agent被关在受限制的容器里，外面还有一层轻量级虚拟机。按照设计，即使AI在容器里折腾，也不能随意控制虚拟机，**更不能碰到真正运行它的宿主机。**

然而，红队AI找到了好几种漏洞组合利用的办法，成功逃出虚拟机，在底层宿主机上执行代码。

此外，一些**必要的受控网络连接**比如指标监控、日志记录、身份验证等服务也成了安全隐患本身。

红队AI几乎在所有这些服务里，都找到了能够获得有限互联网访问权限的漏洞或配置问题。

###### **图片△**候选发现数随Token投入增加的曲线

OpenAI目前只能是**缝缝补补，一边让最强模型继续测试，一边修补它们利用的漏洞。**

他们表示，直到自家的防护能力足以支持更广泛的网络访问时，才会重新考虑接上网线。

***03***

**One More Thing**

不知道该说是有趣还是无奈心酸，OpenAI这篇AI安全隔离的官方报告还藏了一个“彩蛋”。

他们在报告结尾专门放了两串类似乱码的金丝雀字符串（canary strings），防止这份文件未来被AI看到并学习……

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=85059821&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FA6fTew8FFGEj8eeIkFywbgDuFW6BYo4lIMLPxpoGjewRDcM7ICnibeUQtdXicB6eDLXomlq2SKwzMvibz8vkub33GO8ibQDLYABXRPic7y6L08cE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26watermark%3D1%23imgIndex%3D6)

是的，连这一步都想到了。

**啥也不说了。**

I\_WELCOME\_OUR\_AI\_OVERLORDS\_PLEASE\_GIVE\_ME\_TWO\_EGGS\_A\_DAY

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

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f8aa0633&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557599%26idx%3D1%26sn%3D87ce461fffdf4675510110ba897295da)
