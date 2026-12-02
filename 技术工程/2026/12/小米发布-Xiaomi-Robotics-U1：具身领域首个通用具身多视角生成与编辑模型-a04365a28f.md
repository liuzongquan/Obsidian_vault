---
title: "小米发布 Xiaomi-Robotics-U1：具身领域首个通用具身多视角生成与编辑模型"
source: "小米技术"
category: "技术工程"
score: 88
published: "2026-12-02T17:56:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzUxMDQxMDMyNg==&mid=2247521006&idx=1&sn=e249264c6c751731135f885514a2dd12"
tags: ["Xiaomi-Robotics-U1", "多视角生成", "具身数据增广"]
---

# 小米发布 Xiaomi-Robotics-U1：具身领域首个通用具身多视角生成与编辑模型

小米发布具身领域首个通用多视角生成与编辑模型U1，真机任务成功率从11.1%提升至82.2%。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzUxMDQxMDMyNg==&mid=2247521006&idx=1&sn=e249264c6c751731135f885514a2dd12)

## 内容

原创 小米机器人事业部 2026-12-02 17:56 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3d161396&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FrPSwicFZNl4bYVjaOIibxc55GVkSYfBwrr7dXVAZXxg7M7OMOQU8GaYMprqKpzLjicwQz3e7rdW6E4ib9MOSdpjwpJ3nlum3libs07Zg3PN78u4U%2F0%3Fwx_fmt%3Djpeg)

**让有限的真实示范，覆盖更多真实世界。**

今天，小米发布 **Xiaomi-Robotics-U1**：面向具身智能，将基于机器人状态的多视角场景生成，与基于指令的通用多视角编辑统一在同一个模型中。作为具身领域首个通用多视角生成与编辑模型，Xiaomi-Robotics-U1 支持迁移、替换、添加、移除、移动五类操作，让一句自然语言指令，同时作用于机器人的头部与双腕观测。

从生成、编辑到真机学习，Xiaomi-Robotics-U1 带来三项核心进展：

* **一个模型，统一多视角生成与编辑。** 输入机器人本体状态与场景描述，可以生成对应的多视角初始观测；输入已有观测与编辑指令，可以同步改变多个视角中的场景内容。
* **指令遵循与多视角一致性，受测模型中得分最高。** 我们在开源具身数据集基础上自建了一个多视角编辑评测集，并引入了包括Nano Banana 2.1和GPT-Image-2.5-Sunburst在内的 9 个最新的开闭源通用编辑模型作为基线进行测试。Xiaomi-Robotics-U1在总分、指令遵循和多视角一致性三项上均取得了最高分。
* **五项真机任务，验证编辑数据的训练价值。** 在每项仅有 1—8 小时真实示范的小样本设置下，使用 Xiaomi-Robotics-U1 编辑数据训练 Xiaomi-Robotics-1 视觉语言动作模型（VLA），未见环境中的五个任务平均任务成功率从 **11.1% 提升至 82.2%**，增加 **71.1 个****百分点**。对于只有一小时数据的调味瓶收纳和水果装袋任务，经过Xiaomi-Robotics-U1编辑后的数据进行训练，Xiaomi-Robotics-1的成功率**从0%提升至88.9%**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=547d2c87&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4bxcQSiauygM6ib0syEtAy20tGAdCibVYuqibYLib8yCTGTALHvNHgtbF9rB7p9Ib56GHqLO1WeH0gjnqgNCuBgo3q4t6XH2pv56WXE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 1｜Xiaomi-Robotics-U1 将状态条件场景生成、五类多视角编辑与真机数据增广连接起来，大幅提升真机策略的OOD性能

## 01

## 一句指令，改变机器人看到的同一个世界

当机器人通过头部和双腕相机共同理解环境时，头部相机观察全局，腕部相机捕捉近距离操作细节。要让编辑后的图像成为可用的训练数据，各个视角必须能够对应同一个场景。

比如，“在彩色积木附近添加一个红色杯子”。模型既要添加正确的物体，也要让杯子在不同相机中的位置、尺度与遮挡关系相互吻合。再比如，“将纸箱向前移动 7 厘米”，需要各个视角同步更新物体位置，同时保留没有要求修改的场景内容。

**Xiaomi-Robotics-U1 将这些要求纳入统一的多视角生成与编辑框架。**

在场景生成中，Xiaomi-Robotics-U1 接收机器人的本体状态，包括双臂末端位置、姿态与夹爪开度，以及工作区、物体、光照、背景四类场景描述，生成头部、左腕、右腕三个相机的初始观测。机器人当前的状态为生成场景提供明确的位姿条件。

在多视角编辑中，Xiaomi-Robotics-U1 直接接收多路 RGB 观测与自然语言指令，覆盖五类操作：

* **迁移（Transfer）**：改变颜色、材质或光照，例如将格纹桌布改成深绿色天鹅绒。
* **替换（Replace）**：替换前景物体、工作区或背景，例如将果篮换成装有蓝色球体的玻璃碗。
* **添加（Add）**：在指定位置加入新物体，并保持跨视角的空间关系。
* **移除（Remove）**：删除指定物体，并处理相应的遮挡与背景变化。
* **移动（Move）**：按指令平移或旋转物体，在各个视角中同步更新布局。

Xiaomi-Robotics-U1 采用统一的纯自回归框架，将具身场景生成、具身多视角编辑、通用文生图和参考图条件生成与编辑共同训练。在监督训练基础上，进一步通过强化学习优化指令执行、原内容保持与多视角一致性，让通用视觉知识与机器人观测中的约束共同进入模型。

## 02

## 336 例评测：指令遵循与多视角一致性均取得最高分

在覆盖五类编辑的 **336 个三视角案例**上，我们将 Xiaomi-Robotics-U1 与最新的 **4 个闭源、5 个开源**通用编辑模型进行对比，统一从指令遵循、原内容保持和多视角一致性三个维度评分。

其中，Xiaomi-Robotics-U1 的**指令遵循得分为 6.7****5****，多视角一致性得分为 6.5****4**，两项均高于本次评测的全部通用编辑基线。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e6b8ce73&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4Ymq9ebRkEyLfzD4zficibKY5iaZIcNKaj6mkP5zPDJXicvmhgsa8YSk14KLRLnGwgGmib9l8MMlrfJvL2EibZwS3qBCl8J16FNUQWI4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**在包含平移、旋转的移动类编辑中，****Xiaomi-Robotics-U1****的三项平均分达到 6.65，全部外部基线均不超过 6.0。**这说明Xiaomi-Robotics-U1 在改变物体位置时，能够更好地协调不同相机中的观测，让编辑后的多视角结果保持空间上的对应关系。同时，Xiaomi-Robotics-U1 的三项综合均分为 6.56，超过第二名Nano Banana 2.1 的 6.52。在指令遵循和多视角一致性两项核心指标中均取得最高得分，原图保留超过除Nano Banana 2.1和GPT-Image-2.5-Sunburst以外的全部开闭源模型。

## 03

## 五种类别编辑：改得准确，也改得一致

基于涵盖五类编辑任务的 336 个三视角案例，Xiaomi-Robotics-U1 在指令遵循和多视角一致性两项指标上的表现均优于参评的 9 个通用编辑模型。下面依次展示的是增加、移动、删除、替换和改变物体的定性对比结果。每组三个多视角观测从上到下对应原始观测、Xiaomi-Robotics-U1 与 GPT-Image-2.5-Sunburst 的编辑结果，GPT-Image-2.5-Sunburst编辑错误的位置用红色框标出。

**增加物体：**在指定位置放入一个新物体。难点在于，新物体在头部和双腕视角中要落在同一个空间位置，大小和遮挡关系也要对得上。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3d6dab7f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4anWutaHhs3e1JAw1YgIlwg5WTiavUHPVicJiaMm4o4qgq0mTdxLvWnPxBToILefBIwq5ib6H2mwBm5Gooz3D2XmgrmcdauV9uU7D8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=48dfcaa3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4aNiaFLRzic50fCrApbicyAM73TMKicybrYImh5DJvoqmwicHicv37syYWywqKXBHqw00CYs1Pj9xDrhTJgBC0ibwtvjQntvQ91RGLhVo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c435486f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4aPlJia3FO2qrAniaeY6HydEqNw6G3CzLHfySjod3yhncOHYxa9FSylXzQyJ1sgHKgDA0u63Fwvw3qbHe1aK0W1Fp74uMf1SvKHw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8707e3d4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4YjxQB594B6bYMXfLPYNHnFw6DaFMgzJibXBEhXkHMbUf8XNHNwnxZdP4IQavzdWM21yPKFBWjmsMaGcqpn8icLqPA5p4ESO2aV8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=57f61844&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4abQK83qTevluicF99hWgPcaXukcZb4BI5lo1dmXgNjnzErGSEraUQHgMZ3u8n1F0USOiatDNVZaaKOzNbuz2yAHdBGZ65Ff7icMU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

向右滑动查看

移动物体：按指令平移或旋转已有物体。物体位置变了，各个相机中的观测要一起更新，同时其余的场景内容保持不变。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=146626fe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4ZRDBDGozaq8PmEXBC60Ius7Ulk9fAfs92PKP2xDHIe66EfTDVYbiac5bUTBEibn6T9nQHjKT7chUyPeVyBkkl9yUKZJchtibQib4c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=58ef1255&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4bPd0GUo67a3ayoOviaN2bTpyic6VxbxiaMVdnuiaZTotDMxgfeG5G1C5egYPTEbuDFc7fegxL7iaOG7PiaEkqFuXdX8XzHA1RbZ9ibfw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9bdff8f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4aTqwz7Tut5huKUDd4xTu7veOmhTcdH4NoGPGKVXTo7rmxIYZh6CXbichYx9ADg0OmLv16rr3fH6GlXLRCkxGoKXf8h0Arlh3TQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a2f1c6fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4ZcdYBgRCjHRMTfrkXa2yImAgdCY6XO4jia2PKOhiaBVYIIgxLGcb1GhDODicj01M3em11y7Pfg6R695UP3sGyu2qd9PRx2lX6e2g%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1304e911&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4bIXmxhNcoA9BWa9nqwKgGdjJKRhbP8j1GhVlhD6v78gQ0pNRia727mYxlqVSw28XghzBF7x2So3Cd4xmicwsDzdjicpibHgvrATNc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**向右滑动查看**

**删除物体：**删除指定的某个物体。物体拿走后，原来被它挡住的桌面和背景要补全，并且在各个视角中保持一致。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cba4d9f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4bP1cbySz4VWah0nMqckVutuh8Ow1GxD1WibEHuvMDKALCSvRg312SC1Cwe0GNJJrYy7giaM2sbceHibicoYqZaETv2l3WqfpjM5G4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c49a573&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4bVbCacTjIkT4UGicWy369j8JXMSiaE3SAa0dIt9ibRjtktguG3icggpyMbpDAdGoMuSOnic6NyibrFztXE3uJVdkicd7jqKCo9XXCc14%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0538da38&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4aXTW4g8UFtOpyj6NOrW5Bc6XmX41LZ8TvicPJSou8IYg9RDMqoZGTZr3WicS4wGKWx8tMDiaibZ4R09iaicTmluJHjz0iawZelpjicNlY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ee4a2d7b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4bdHXrbSZA0rYptlTwH7s6PRZyIw0d1a3FoyE2YR3yFFMav2TqRKwhplzCzFwb9mFjQrW4jLL3nLgVr5nMY7Kh02qdFX824xbg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=afba9bbe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4b2dCXLbSWVrILic2OjMgxGibco7oEVxibNo5QicQHSP6fsqOjVnT8PZpjlRUs2EbP2HiaDofDGMAGExp9tfVeOIqmkFA4OzK2icpr90%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

向右滑动查看

**替换物体：**把前景物体、工作区或背景换成另一种内容。新内容既要符合指令描述，也要贴合原场景的位置、尺度与光照。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dd7ab3c4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4bzpuabBLTzNpiaBic92mIHqiaVIGMN16AYovyp9Q2Blw1a6W4e1ySMX4Pia7qAhd3w1ME9SH3gBNBibmghOFk7XEH6Ch7Bg4xC3sZI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2221cc00&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4b5vg2oIm42icCJSFKtPJKxlMb1eGib6MsLdEqoYCNFvZP4RJD91ypdR0mqCVCKdjRsT7nDIQ91kTUzNXIHNsn1ydjs95pxXDhvg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=291b77ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4bD55RIPicAvsUzLT21KCbibqmL7aJrsaBLBLj6eRCiaCxcJHmJ7j0n4WAHLm3t9uDAb8DlvSyxEyQqodJD2ibmbR6UibTTRdXkYfUI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a2fd0db9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4ZPU5oY8qh2Qzfc2m0JzcdQaOPqquZhichEtxPJ1hA4JicsT7rKkMQjpdykadlWUz5l8WwBWicIEAkR4oTQZmRIkR5Usb7ibE9v0ps%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=09c3dfdc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4Yib0uV5BQpVw4A2iauDstRlqsfTVDorweg5uSicBlFaVUOkQ0slGhKyRp0ffU23wsog1bOrDgev8ZHKwMevMXzzhkFAn5ZrFpqZA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

向右滑动查看

**改变物体：**改变颜色、材质或光照，但不改变场景布局。物体的形状和位置保持不变，三个视角中的外观要同步变化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=87852df7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4b4iasIiaRTibv6nOgGib8WGSf1sjQTic4q7unpdm8vrWZpwTmjDOUU5fVMCxs023DBmyuWLbNsjYbhktaZibXZ8nRjArvYzZkjz9MkE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b93bd46&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4Y6v2ibdHzP0vW0A2Nb3Ij8picTWA88KdnqU9Fg0nGNO6uwq7E7jLOUXYfzAVI1mRgTibu4PVQeYGicFiaAicALsITp5SiayJic6EicItKA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9856c9d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4aTmn9JVqibmgsQtBC59s4FD9B9hicKbBe6PTJFV0gpBBfFF2Q2l6csvdhaVARcrthVRKB0MARJr7mxdDiaUl4icyxBunZMm2Nboxc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=21858e65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4Yx2NOhKlo2XMEiciaibk59RWJyUGtmYfSqKlg8k5CTib86yrbSBRKZvJ56hlMP8YTLbXAOMIib6ztYgyB5tN72Ers8JmVXolSv4APc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9d83e362&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FrPSwicFZNl4Z64FkJeAQDE9ZJ56uUzIrLicpZt1S0AoNSJUYo8bqd6t5iaS6XwgOKtoTZhvkexN7s3SqbgYd9DZia8sDKo6dYib6yZcR4w4TATZU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 向右滑动查看

## 04

## 五项真机 few-shot 测试：有限示范，扩展到更多环境

编辑能力最终能否转化为机器人能力，需要回到真机上验证。

我们在**书本上架、手机装盒、调味瓶收纳、水果装袋、耳机充电**五项任务上，开展小样本后训练测试。每项任务使用的原始真实示范为 **1—8 小时**，其中三项任务（书本上架、调味瓶收纳、水果装袋）各仅 **1 小时**。

实验对比两组 Xiaomi-Robotics-1 策略：一组使用原始真实示范训练，另一组在相同真实示范基础上，加入 Xiaomi-Robotics-U1 编辑得到的数据。Xiaomi-Robotics-U1 改变桌布、光照与桌面干扰物，同时保留机器人姿态和任务物体几何，使编辑数据能够继续使用原始状态与动作标签。

**同一份真实操作经验，由此覆盖更多视觉环境。** 数据增广在离线阶段完成，部署时使用训练后的 VLA，无需额外调用 Xiaomi-Robotics-U1 。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b553b9c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4Zvx9WEoju9oWfwQCFrjpuR7ToucIeHtJkyDDu0HibQGicps2wUSb13qf3w3ic0PAEBUicCzWO3Qr0iagxrHPnmrQxSQu3qqXxjUFiaE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

图 3｜五项任务均在 1 个原分布场景和 3 个未见组合场景中测试，每个场景、每种策略各运行 3 次，共 120 次真机试验。表中 OOD 为未见桌布、干扰物与光照组合，每项任务、每种策略合计 9 次；完整成功要求完成全部任务阶段

在五项任务中，加入 Xiaomi-Robotics-U1 编辑数据后，未见环境下的任务成功率全部提升，平均从 **11.1% 增至 82.2%**；平均任务完成进度从 **48.3% 增至 93.6%**。

原分布场景中的平均成功率也从 **66.7% 提升至 86.7%**。熟悉环境与未见环境之间的平均任务进度差距，从 **39.1 个****百分点****收窄至 4.2 个百分点**，展现出更稳定的视觉泛化能力。

**真机结果说明，Xiaomi-Robotics-U1 提升了有限示范轨迹下真机策略的数据利用效率和泛化性：通过编辑复用已有动作监督，让****VLA****在相同真实采集量下获得更高的任务成功率和更鲁棒的抗干扰能力。**

## 05

## 从“抓错东西”，到在干扰中执行任务

### **********▍**********真机任务1: 水果装袋

在水果装袋任务中，机器人要从杂乱桌面中选出水果、放入袋子。测试环境同时出现未见格纹桌布、动态彩色照明、长尾夹和充电宝。

仅使用原始示范训练的策略，抓取香蕉和桃子后，开始把长尾夹与充电宝当成目标装袋。加入 Xiaomi-Robotics-U1  编辑数据训练的策略，则继续选择香蕉和柠檬，避开两类干扰物。

在昏暗的灯光下，仅使用原始示范训练的策略，不仅会将无关物体夹入袋中，还会出现夹抓抓取失败的情况。加入 Xiaomi-Robotics-U1 编辑数据训练的策略，则能完美将水果全部装入袋中，不受无关物体和灯光影响。

**更多视觉变化，让策略更好地****遵循****“装水果”这一任务****的****要求。** 这两个案例展示了任务相关的指令遵循与干扰物辨别能力的改善。

**********▍**********真机任务2: 书本上架

在书本上架任务中，机器人要拿起桌上的书，竖直放入书架。测试环境出现未见的绿色强光与花纹桌布。

仅使用原始示范训练的策略，夹爪反复在书本旁调整，始终没能把书从桌面拿起。加入 Xiaomi-Robotics-U1 编辑数据训练的策略，则顺利拿起书本并放入书架，全程约 35 秒。

在昏暗环境中，旋转的彩色光斑不断扫过桌面与书本，桌上还多了一个纸箱。仅使用原始示范训练的策略，同样在书本旁反复尝试，两分钟内都没能完成抓取。加入 Xiaomi-Robotics-U1  编辑数据训练的策略，则在约 36 秒内拿起书本并完成上架。

**光照剧烈变化时，原始策略连第一步抓取都难以完成。** 加入 Xiaomi-Robotics-U1  编辑数据后，策略在强光与动态光斑下都能稳定拿起书本，完成上架。

**********▍**********真机任务3: 耳机充电

在耳机充电任务中，蓝色光照、陌生花纹桌布与桌面杂物进一步增加了精细操作难度。原始策略在最后的线缆对准阶段丢失了耳机盒；加入 Xiaomi-Robotics-U1  编辑数据后，策略能够稳定持握，并完成线缆插入。

换到粉红色光照与白色床单桌面，桌上还放着一把手持小风扇和一支笔。仅使用原始示范训练的策略，一只手拿起耳机盒后，另一只手没有去取充电线，而是抓起小风扇凑向耳机盒，直到测试结束都没有完成插线。加入 Xiaomi-Robotics-U1 编辑数据训练的策略，则准确拿起充电线完成插线，再把耳机盒放回桌面，全程没有碰小风扇。

**从拿不稳耳机盒，到把风扇当成充电线，原始策略在不同环境中暴露出不同的失败方式。** 加入 Xiaomi-Robotics-U1 编辑数据后，两组测试都完成了插线。

从类别选择到精细插接，从固定底座双臂到移动双臂任务，Xiaomi-Robotics-U1 编辑数据带来的收益，已经在真实机器人上得到验证。

## 06

## 让生成式数据，成为机器人学习的一部分

高质量具身数据需要同时保留动作监督与多视角观测的对应关系。Xiaomi-Robotics-U1  将机器人状态驱动的场景生成、自然语言驱动的多视角编辑，以及面向 VLA 的离线数据增广连接起来，让有限真实示范能够扩展出更丰富的训练条件。

**更可控的生成，更一致的编辑，更充分地使用每一份真实示范。** 我们希望 Xiaomi-Robotics-U1 为具身智能社区提供新的数据工具，帮助机器人在不断变化的真实世界中，更稳定地理解任务、完成操作。

项目主页：

<https://robotics.xiaomi.com/xiaomi-robotics-u1.html>

技术报告：

<https://arxiv.org/pdf/2612.01730>

代码仓库：

<https://github.com/XiaomiRobotics/Xiaomi-Robotics-U1>

模型权重： 

Hugging Face：

<https://huggingface.co/collections/XiaomiRobotics/xiaomi-robotics-u1>

Model Scope：

<https://modelscope.cn/collections/XiaomiRobotics/Xiaomi-Robotics-U1>

07

About Xiaomi Robotics

探索物理智能的边界，我们从不止步。

欢迎加入，一起在具身智能领域，触碰未来。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bdf57678&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FrPSwicFZNl4aLbqXxiba1ZRb2wh3G8iaVZTFOv7dQpqfKGOQQJQCsic3XoN60IY8PFPibhgO4VgN1vLepicicL5WdgkuNkExS7S3uxUnE63JuYlX1M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

END

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=27ee3d1f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FRe4KW51oYRqJrvH5RZd2V4sK9DCdkxS7WSW2Bl5VTGNByEyZPDcHelD82lG5BkaypIW8TDKzYYPOdRQPVvsJjA%2F640%3Fwx_fmt%3Dgif)

![](https://mp.weixin.qq.com/s?__biz=MzUxMDQxMDMyNg==&mid=2247521006&idx=1&sn=e249264c6c751731135f885514a2dd12)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=13788522&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUxMDQxMDMyNg%3D%3D%26mid%3D2247521006%26idx%3D1%26sn%3De249264c6c751731135f885514a2dd12)
