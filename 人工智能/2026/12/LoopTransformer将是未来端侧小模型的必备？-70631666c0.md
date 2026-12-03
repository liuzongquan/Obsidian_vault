---
title: "LoopTransformer将是未来端侧小模型的必备？"
source: "大模型智能"
category: "人工智能"
score: 78
published: "2026-12-04T00:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557895&idx=1&sn=2310e08c33a7838e2beb8a4e1c8cf3c3"
tags: ["LoopTransformer", "端侧小模型", "层共享"]
---

# LoopTransformer将是未来端侧小模型的必备？

刘聪NLP分析Loop Transformer以计算时间换参数空间、共享层重复计算，探讨其是否天然适合端侧小模型。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU3NjE4NjQ4MA==&mid=2247557895&idx=1&sn=2310e08c33a7838e2beb8a4e1c8cf3c3)

## 内容

刘聪NLP 2026-12-04 00:00 吉林

以下文章来源于：刘聪NLP

**刘聪NLP**

不会rap的刘聪，在这里分享着AI的flow。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c149f20&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FrjiclujBklTwKSgicUtvpLnYzAxN3Zibz48ic5qepvCyopVllr83UsqCNhAR8QVIht08pHhW9uicwf07GSowN3T2m7KgaCq2vibSZmgY0yh36KXEY%2F0%3Fwx_fmt%3Djpeg)

一切皆Loop

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8777727&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FjXQJ6b7CBHqWcR3NuRDHQTIHe0eLQUFrREnufEp22trTOia1ibgkxPcMbITbjZ5JtVUqTsy8QE0msuytdMvkUCIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1)

大模型智能｜分享

来源 | 刘聪NLP

大家好，我是刘聪NLP。

前两天，我们在群里有讨论过一个问题，就是Loop Transformer是不是天然更适合端侧小模型。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=435821d1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeROIIBXjIkzrVLbt6elsTRdt87Vxre7r7zwlLjC1Pp0ucKnlY5FTxQ5ydrNricLOa9HOWD1r1sgibhJCNzX1aVPZNrTuE2PoKUkBw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D0)

为什么这么说呢？限制端侧设备现在其实是内存/显存的容量，想要部署更大参数的模型，就很难

而，**Loop Transformer 的本质就是用计算时间换参数空间**，在保持模型的权重参数大小不变的情况下，把模型中间的一组层共享起来，让在内部多算几遍，在不增加独立层权重的情况下，增加实际执行的计算深度，变相增加计算参数量。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=3829f177&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FoUDMrTdAeRMQTOHuALdpdu4CxnXKEUXib5avjBR8hbe6vTv9SZwcc7rnvuKbObOlOMdpxS5OEzJmsxGn29FeR6JpQwGZzxMYRJlYbTOayicwY%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%23imgIndex%3D1)

当然，这个在2019年就有提出，

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f1944761&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRP0PNTcJOwM2edqnL37UkZhicoxEFOz4LZt95czmU239w3cv3pd7Shef8OfmSHAQ8ZrmIsz6ZBYDHfibBzDEGtC5GZ1hQXiaKATnk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D2)

在这几年也一直有相关的研究，这里是一个 awesome，可以看看。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=dc3c975b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeROUTm9cibguKUdFrdpUlPVfTZKZ1pbspTaVbibEQeQkIeFgUncOjIOZp9yXsibI1ibeBwxalmFEJIL55q9y7PSS6m74jib2cMXDv31E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D3)

仔细想一下，**其实 loop transformer 跟现在思维链异曲同工，都是在做Test-time Scaling，**

一个是在输出侧，延长思考过程，一个相当于在潜空间（隐藏状态）里迭代思考，本质都是时间换智能。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=368fac60&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRNJDGd9GQshCEgSmzk3HXEfXNWvUmmDQEpTQYPL76h5tylaVuPQtJ6PmIibbIbom9MluLibEliahYzibqeMy7Lejn4Rdv0wuMcTsuA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D4)

当然，现在的开源的loop transformer模型，还都是以固定为主，

后面想更适配端侧，一定是结合Adaptive Loop Count（自适应循环次数）机制，就跟现在自适应思维链一样，

模型可以自己判断意图的复杂程度，根据难易，来觉得loop 几次，

比如，简单问题，“今天天气怎么样”，就只跑 1 轮，进行快速响应；复杂问题，如“做一个深度调研报告”，就自动跑 2-3轮，在内部多想几遍，

这才能让端侧算力能精准花在刀刃上。

然后我前两天在写[11 月开源模型汇总](https://mp.weixin.qq.com/s?__biz=Mzg5MTU1NTE1OQ==&mid=2247505325&idx=1&sn=78c492d5791ab06dfda345962ccedc34&scene=21#wechat_redirect)的时候，发现了个有意思的 loop 模型，商汤的SenseNova Loop-9B 。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=e70a5556&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeRNfQQS4KQkiaIOCrrg5uE3RXPTW04JovG4WxniaibgI78UGBO9HUKlUqeBeey1O5DPJN8ia9cic7hHiapTFjAnTHLib98MafAOKJ2UAgs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D5)

从benchmark 上来看，几项 Agent 和数据分析成绩，能跟 Qwen3.8-27B 碰一碰，

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc7209ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeROr3VzbxY6MW3ViaWataF8xuw7UzoalGDwYlRGVSLrgZ0hlACJc1pWl9pWX94VFIAichicL8ze5A22gWcnMZYv99eLsTXkpDQVmjA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D6)

还有一个更让我感兴趣的，就是是国产算力的适配，翻了一下，有寒武纪、海光、昆仑芯、摩尔线程、沐曦、昇腾等超过 10 家国产芯片完成了适配，有亿点东西。。。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=f43f07d4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRN3W7wq4nx6Dkcwt3IZg4nticSPEechUicyV3B6fAv7Et3pKDvRjrYOnB82kBNvmpRoRF2yt4qTDrY7hAcfibmA5LLyicnACice0VQg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D7)

先来看看SenseNova Loop-9B的模型架构，后面我也进行了本地部署和测试，有点长了，大家慢慢看。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=fd401d6c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRP2av7Yw2MH4Yd15LloYribjpIwdX2nOsCLRJiaRsficHTLNI1qAbPdxkYTKkfWxM1BgmoyicUs8NbTUx3xcia9Q2myWp9icThFvPQzg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D8)

SenseNova-Loop-9B 是多模态模型，支持文本和图片输入、文本输出，上下文拉到了 512K，

PS：Preview 训练长度是 256K，正式版通过 YaRN 扩到了 512K。

SenseNova-Loop-9B 注意力上用了 **3:1 的混合注意力机制，**每 4 层为一组，3 层线性注意力，配 1 层全注意力。

为了保证loop transformer在循环的时候的信息稳定性，在循环块内部引入了双流 mHC，[之前在介绍 DeepSeek 的时候有写过](https://mp.weixin.qq.com/s?__biz=Mzg5MTU1NTE1OQ==&mid=2247497777&idx=1&sn=1057b67ab685590d4fb10d09fc3fee29&scene=21#wechat_redirect)，大家自己看一下。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=caddd8d6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeRPUT6fXfbyhwwOBY1Rvuuj0luUEuGK88A3SshEGZkpopgt3zE7QWibpkDMJ62MO6XDk7WBUfeMoIEQ2SaJavGUibYQvsIEsHzfN8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D9)

简单来说，就是把传统的单条残差通路扩展成多条信息流，让模型学习不同信息流之间的混合方式，再通过双随机矩阵约束信号传播。为了解决数值爆炸问题，在流混合矩阵上加了 20 次 Sinkhorn 迭代归一化，强行把混合矩阵约束在双随机矩阵流形上，并且mHC 路由参数保留 FP32 高精度。

关于为什么选择 2 轮 loop，也做了实验，其实往上增加，到 4 层，指标还是有所增加的，但为了保证推理速度，暂定两轮，官方会所在探索Dynamic Loop 方向了。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=a04bc052&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeRNf07Et6eGuCxOAmT30ibso69wwp0CVFl2vgVT25R85NNKQyicDeks5iallxxLdgdFGnPkXotOvgEUvdE8tpBxGsjFXejuJU7kPek%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D10)

然后我再我 24G 的4090 上进行了部署，采用 vllm 的方式，采用了KaletoAI 开发的 vllm-sensenova-loop，基于 vLLM PR #64832 的代码，额外接入了图片输入和 MTP 推测解码。

<https://github.com/KaletoAI/vllm-sensenova-loop>

启动命令如下，插件会在 vLLM 启动时加载，开启 MTP=3，

```
curl -fL https://codeload.github.com/KaletoAI/vllm-sensenova-loop/tar.gz/d84dde39ceae95e814b984d54a79b9ef9af54724 -o /tmp/sensenova-plugin.tar.gz  
python -m pip install --no-deps --no-build-isolation /tmp/sensenova-plugin.tar.gz  
vllm serve /model --served-model-name sensenova-loop-9b-awq \  
  --dtype bfloat16 --max-model-len 131072 --max-num-seqs 1 \  
  --max-num-batched-tokens 2048 --gpu-memory-utilization 0.88 \  
  --reasoning-parser qwen3 \  
  --speculative-config '{"method":"mtp","num_speculative_tokens":3}'
```

整体速度如下，

| **实际输入（token）** | **插件版（已开 MTP=3）正文速度（token/s）** | **插件版首 token 延迟（秒）** |
| --- | --- | --- |
| 8K | **94.24** | 1.99 |
| 64K | 35.86 | 19.27 |
| 120K | 21.24 | 44.12 |

架构聊完，咱们还是得上手测测看，9B 跑起来到底是个什么水平。

前段时间，我不是帮我老婆他们打了个比赛吗？就是帮他们从邮件中收到的临床报告，自动解析，填入到已有的 excel 表中，其实规则还是比较复杂的，要从报告中抽取到PV接收日期、受试者编号、SAE报告术语、严重性标准、研究者因果关系等。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=ceebc2ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRNdnZBzDeaoJ07EQs0yF0kyI75MvtQCXD2VmiaoWvmB3BVoWfwhSseH0qq3kyEyRH5L2ynSsHXoufeqUWgseEXicWTGb2o3C3ibPg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D11)

因为本身数据敏感，用外部的 API 肯定是不行的，所以试一下本地方案，用sensenova-loop-9b抽取一下，

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=675945cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FoUDMrTdAeRMKDicpMpRCVVQYxMEEian7BZVqbicldqTHNVGoDWic0FPlvUZwN7IZwmqctJPJORAyGTDwWglcZicHcw5qzr3PnNDRJpeelKzsKHr8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D12)

整体效果还不错的，抽取内容都是准确的，并且多个 SAE 报告术语也按照规定分行抽取，在 skill 的执行上面没问题。

再看一个work 场景的内容，根据已有的数据，生成对应 HTML 动态页面，交个别人查看，

整体实现的效果还是不错的，页面风格、点击交互这些功能设计也是全的。

再来一个 OCR 解析场景词，把一张手写的需求分析工具对比图整进行内容的解析。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=6a768b41&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRNK6H6qvCYZFeQIqf6ePMXAEDSjS7qhtuqecpkwx0TLHRZFr7aor47V3d0WR9dCC3PuYWW8eqehgehNnNstYPyicZIavyRnicflA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D13)

两张表的行列关系读对了，左侧大手写表的11个维度和行列关系都识别对了，右侧小表的关系也识别出来了，比如“工程执行衔接”一行，私人 Skill、grill-me 和 Superpowers 分别是 3、2、5，也都识别出来了，不过右下方的无框线漏了 Superpowers 的“设计→执行”。

再来一个 3D 建模，用 Three.js 做一个可以拖动旋转、滚轮缩放的日式便利店街角。

```
请制作一个雨夜日式便利店街角的微缩三维景观：以第三人称斜俯视视角完整展示整个场景，整体像可自由拖拽、旋转、缩放观看的小型收藏模型，但画面中不出现任何界面元素、操作控件或说明文字。地面为完整正方形底座，所有元素紧凑布置在底座上，便利店位于视觉中心，街道保留明确的街角转折感，规模不宜过大，层次清晰、比例协调、细节精致。场景需包含便利店招牌、玻璃橱窗、自动门、屋檐雨棚、门口地垫、自动贩卖机、自行车、雨伞架、垃圾桶、路灯、电线杆与电线、路牌、街角护栏、停车位、排水沟、湿滑积水和反光斑马线，以及小巷入口、空调外机、小型公告栏或海报栏等日式社区夜景元素。风格为三渲二，呈现浓厚日式二次元动画氛围；材质干净、轮廓明确、色彩柔和，通过霓虹招牌、橱窗灯光、路灯与积水反射营造丰富的雨夜层次。
```

![Image](https://wechat2rss.bestblogs.dev/img-proxy/?k=202006fe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FoUDMrTdAeRPduqeIOskQNtpnqEoJtiaiaiblKRjutH7QFHgicergbcrriaW3KYo3MKcXvN5FGLicONgicuYvwmiadOlcqY6vnKpzfaFuf8rxc5OOky0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D14)

效果如下，模型把街角的一些元素都建模了。便利店橱窗里的货架、自动贩卖机、自行车、电线杆和斑马线都有对应的建模代码，也还为湿路面做了倒影。但整体上建模效果还是不够细致，主建筑旁边的内容只是彩色方块。

9b 这种尺寸的模型，我还是建议做一些简单 work 类任务，会更好一些，

如果你有什么更好的使用场景，欢迎评论区讨论！！！

最后，

再聊回开篇那个问题，

**Loop Transformer 会是未来端侧小模型的必备吗？**

我的感觉会是，

为了降低更多的显存/内存的占用，它大概率会变成端侧小模型绕不开的一条主流路线，

但它也不是免费，loop 带来的延时已经需要承担，

模型的智能变高了，但速度变慢了，这就看其中的取舍了，

**所以，Adaptive Loop一定是必须的。**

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

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=0f878df3&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU3NjE4NjQ4MA%3D%3D%26mid%3D2247557895%26idx%3D1%26sn%3D2310e08c33a7838e2beb8a4e1c8cf3c3)
