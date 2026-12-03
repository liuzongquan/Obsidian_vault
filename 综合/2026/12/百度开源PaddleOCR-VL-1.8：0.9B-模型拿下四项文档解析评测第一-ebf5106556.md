---
title: "百度开源PaddleOCR-VL-1.8：0.9B 模型拿下四项文档解析评测第一"
source: "魔搭ModelScope社区"
category: "综合"
score: 82
published: "2026-12-03T15:52:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516370&idx=1&sn=1b694922ce6d63a66e329d3d1935c7da"
tags: ["PaddleOCR-VL-1.8", "0.9B模型", "少数民族文字"]
---

# 百度开源PaddleOCR-VL-1.8：0.9B 模型拿下四项文档解析评测第一

百度开源 PaddleOCR-VL-1.8，0.9B模型在四项文档解析评测取得 SOTA，单张 A100 每秒解析4.34页，新增8种少数民族文字支持。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247516370&idx=1&sn=1b694922ce6d63a66e329d3d1935c7da)

## 内容

魔搭ModelScope社区 2026-12-03 15:52 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=45e6fb7d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fia2awwZLWFZSN7FHjZiaaqeia7b1nblRZPhCewVMfV4M6FvdWAUmictibVNUgeDJA12pXe0bwPsnrd5U2Nq4XWsm48GJVaZNFu9rjrMmcefGcBzI%2F0%3Fwx_fmt%3Djpeg)

百度开源PaddleOCR-VL-1.8：0.9B轻量模型在四项文档解析评测中夺冠，支持8种少数民族文字，单张A100每秒解析4.34页，刷新轻量级OCR能力上限！

过去一年，PaddleOCR 推出了 PaddleOCR-VL 系列模型，**服务了全球 193 个国家和地区的开发者**，成为 AI Agent 应用落地与大模型训练数据生产中广泛使用的文档解析工具。在持续吸收社区真实 Case 反馈的同时，飞浆团队也在推进下一代模型的研发。

**今天， PaddleOCR-VL-1.8 **正式发布**。百度千帆、****PaddleOCR****官网、开源社区同步上线！**

这一版延续了 PaddleOCR-VL 系列“版面分析 + 区域识别”的两阶段架构与 0.9B 紧凑识别模型的设计，重点攻克了实际落地中最棘手的两类难题：**复杂拍摄与形变场景下的版面解析错误，以及识别模型长尾内容。**在 OmniDocBench v1.6、Real5-OmniDocBench、覆盖17种语言的MDPBench 与 Wild-OmniDocBench上**均取得SOTA成绩**，**刷新了“轻量级模型”在文档智能领域的能力上限**。此外，PaddleOCR-VL-1.8推理速度表现惊艳，在单张 A100 GPU 上每秒可解析 4.34 页，**综合性能全球领先。**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=407fa20e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fxg63YSqNBKdic2Y12rynufmtxv2t4Kcps62KujXOWNjllvbcTibc79vEBlTmictA4xVBw1JoNpDea7tuG7TGR4IfqwqwHxia7um2TajiarG2gvP8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D1)

**01**

**亮点速览**

相比PaddleOCR-VL-1.6，本次模型升级的最大亮点为：

* 基础识别能力刷新纪录。

  PaddleOCR-VL-1.8 在文字、表格、公式三项基础 OCR 能力上实现显著提升：在综合文档解析基准OmniDocBench v1.6 上取得 97.44%的高分；在针对真实退化与复杂场景的衍生基准 Real5-OmniDocBench 和 Wild-OmniDocBench 上均位列第一；在多语言评估基准 MDPBench 上得分突破 91.02%，成为全球首个在该基准上突破 90% 大关的模型，大幅领先第二名。

* **长尾场景识别实现跃迁。**

  针对中文生僻字、手写体、单行文本、多语种古籍等长尾难点，PaddleOCR-VL-1.8 进行了专项突破。其中，单行文本识别精度由 80.00% 提升至 86.43%，生僻字识别精度更是从 47.92% 大幅跃升至 98.91%。

* **版面分析与几何矫正能力升级。**

  全新研发的 PP-DocLayoutV4 支持原生四点框（Polygon）预测，在复杂报纸、古籍、手写稿、杂志及真实拍照文档等场景下，版面定位与阅读顺序预测更加精准。同时，模型可在单次前向推理中同步输出原始版面坐标与退化拍摄文档的四项几何形变参数（平移、旋转、错切、透视），实现文档的“零额外开销”自动矫正，直接赋能下游识别精度的提升。

* **首次支持 8 种中国少数民族语言文字。**

  PaddleOCR-VL-1.8 新增支持藏文、维吾尔文、哈萨克文、蒙古文、壮文、白文、凉山规范彝文及朝鲜文共 8 种少数民族文字识别，平均精度达 86.8%，领先第二名 Claude Opus 5.5 达 16.5 个百分点。据我们所知，这是全球首个原生支持传统蒙古文与凉山规范彝文的通用 OCR 及多模态模型。
* 推理吞吐成倍提升。

  通过引入多阶段异步流水线与细粒度并发调度、视觉多图合批编码（Batch Encoding）、融合视觉旋转位置编码（Fused Vision RoPE）、多前端分摊、CUDA Graph 与 Prefill 调度间隔优化及显存协同管理等一系列工程加速技术，PaddleOCR-VL-1.8 的端到端推理吞吐达到 4.34 张/秒，大幅领先当前主流 OCR 专精模型与通用多模态大模型。

**02**

**模型地址**

PaddleOCR官网：

paddleocr.com

百度千帆：

console.bce.baidu.com/textmind/application/textParser/create

Github：

github.com/PaddlePaddle/PaddleOCR

ModelScope：

modelscope.cn/models/PaddlePaddle/PaddleOCR-VL-1.8

技术报告：

arxiv.org/pdf/2612.04209

百度千帆上线了文档解析 PaddleOCR-VL 1.8 的限时优惠活动。12月3日至12月31日期间，49.9元可购买原价440元的万页解析资源包，每账号限购1次。了解详情及入口见：

<https://cloud.baidu.com/product/OCR/doc_parser.html>

**03**

**模型架构和数据**

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d8086703&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fxg63YSqNBKdMxBAQtJrMcJlWjiaxaNibVdjk49kVNrP1Zl72PPUU2bp5h9sqOox10M97Sj7rabfhPrabiaicibqmlick4ljG4IFDf3wc1syf8PUQI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D5)

**为了降低紧凑模型的幻觉率，同时兼顾推理精度与速度，模型整体依旧采用两阶段架构。**

* **在第一阶段，我们将版面分析模型从 PP-DocLayoutV3 升级为 PP-DocLayoutV4。**

  单模型支持一次前向推理同时输出版面框、阅读顺序以及文档的四项几何形变参数。除版面检测与阅读顺序恢复外，它还能实现零额外开销的版面矫正，从容应对复杂畸变场景。此外，我们自研了双关系阅读顺序算法，不仅推理速度更快，在极其复杂的版面结构下也能更精准地还原阅读顺序。
* **在第二阶段，识别模型结构保持不变，我们将重心转向构建更极致的数据引擎。**

  数据构建流程划分为候选挖掘、近重复过滤、分任务标注与修复、定向合成四个环节，并通过块级识别诊断指导下一轮优先补充的数据分布。借助这一闭环流程，高价值与长尾样本得以精准召回，带动模型在特定任务与长尾场景上的能力显著跃升。

**04**

**case展示**

### 版面分析

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=650ba76a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKfRQAtVmI5ibvpU70Rz2Mn3r8QQMBerZNmyVtib5I529ia2rQuGCjeo7BfeViahu6kfujdicYiaMOeFrFVtbrOjRtInRScMicJeNsdB4I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D7)

a. 版面矫正

![b. 版面检测](https://wechat2rss.bestblogs.dev/img-proxy/?k=214d3d7c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKe1L6w5FzaTD5j4mvDw6e1B3DSibXgLaFoc9Ivqu1wiaORbkesBiaoLgC6LF7GLOl18gYurIktAjWficojBE3cazne3SF2GjicnzISM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D8)

b. 版面检测

![c. 版面阅读顺序](https://wechat2rss.bestblogs.dev/img-proxy/?k=0645a060&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKduJEcqPA5zXbaUIrWLsvsxaOPTt3Mwia4YR7kOWNrnjwUgpzxXq8TDcdyjUx41xMxSXBXib9eId1dBoVOE6rKqicyDL6hWMMXzpQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D9)

c. 版面阅读顺序

左右滑动查看更多

### 识别模型和其他模型对比

#### 文本行

![文本行示例](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b965496&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKeUceyMEHrIUN6X63xhcCURexibOMDO6saE9YzL50Xb18LvaNqYmtC3Uo5lR8TglxAqibxMS83kia0WTAERVolWJQoLia7ZdPh8JibE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D10)

#### 生僻字

![生僻字示例](https://wechat2rss.bestblogs.dev/img-proxy/?k=df0f61ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKdPrKZkI72h7Fj9MiaTEO5jV0LXNq1zckvkgjvMgkGiaH4qjDN0ClCJt3Y87LUQ5LIYF03H6KHmCXJ6rYYnF3gfLia0SKk1gSuboQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D11)

#### 手写文本

![手写文本示例 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=4367f62e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKfwQO6FmQKHXcwDequmHKUrne2icoHiaWUlBYtCNf8VDRzahGiaqtBtJW49hYqyQM9h2VKJ4rKZu04dC1dSYGQoqjTrv2ibibCOOWQU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D12)

![手写文本示例 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=553bfd54&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKe5ORaoHKNuQYibH7tibah06uGfZ7iaF770JBFd4UI6eFibNstS4xK8Gy7ae8Hq2Dia7eGVLicYF25QkkM3M9ZIsArFia2R1hZAuvxDhs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D13)

![手写文本示例 3](https://wechat2rss.bestblogs.dev/img-proxy/?k=d1459ee4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKeZuibRhsViaW2Rrd2DIDjhIC8XCUEEqZeMfoFNRxic84mMqV8PrA0G0SUuib9hSRrKtWSDFlIabibHmhkZVLe2BJOa7CHl0xbCP6go%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D14)

左右滑动查看更多

复杂表格

![复杂表格示例 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=b5a9ec6c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKdEIEUs2yVJ9XJWncJj1WclHez1Yhq21ib78h7PonwoWonMUPu5Jsr7omiah3uvdryn4s7zdkiaKqMcx6gUWcEsicnoHxj7O0nl81g%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D15)

![复杂表格示例 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=e693f192&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKdmOZ2XoqQQAP4jSu4tZK44TK3IhteY8dzIvdLgKLaGLeQ4G9cs0QBq4xZJmEu1bb5XVo1GRYUoYKsUicMG7O7kbOHPtZ2lcibc4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D16)

![复杂表格示例 3](https://wechat2rss.bestblogs.dev/img-proxy/?k=a2fbce4a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKdpCXRjvMxzn74RwTAOSR4ExqMHzY2ibSusoicxj8gxybcupZXEFoCicz67SFIc8mibiawaRH4ibiaMLeJXUFW2shu87yqXydpCHOmQUA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D17)

![复杂表格示例 4](https://wechat2rss.bestblogs.dev/img-proxy/?k=0d936559&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKfzGYiaW8icazyHQQoDibK0zexhtnR1kFSBt4eucg9utJdmGaeBT5bWPtkTBRbeBu48GRS4TsjFOQXSAh6LJFy3SbJlMwmICMib7k0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D18)

左右滑动查看更多

复杂公式

![复杂公式示例 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e8dd9af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKd7QuibQu9HfwJnNSNEI43FxpoDLBGqAtbYV7dIf366AaXbzN5tAYf4QxUbRq3uLhQGP1mEWZWnTy2h2bSM95dyjcAFhp6crJAE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D19)

![复杂公式示例 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=dc755a78&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKfqM0bpdAUTt03DVRj0NsLWEknaEPVFvVkF1rRNZVAKHEvEHQED6y9IJkA1h3hticRgviaogZQDyZeyiaibPLOPTv5S1xWqh4xtm1g%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D20)

左右滑动查看更多

国内外古籍

![国内外古籍示例 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb28874e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKckw2F1Ex54c58RicoL6OIQ8ERcp64QdzIqsdYSjYm9bsQOzicPf2SzGmCwz6vhpMib0jEjQudFjk7o2ymB9QrhZX9YyrOgUJok30%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D21)

![国内外古籍示例 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf53553d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKfPzgaUiak1VzfTZwQlBdvtDu18szYnqOF0URalmPMUTYicgajLia2qZ6DMxM8NgxLvSITvI4cjUVXkI7cs6F1D9mVoXUMqviau0pE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D22)

![国内外古籍示例 3](https://wechat2rss.bestblogs.dev/img-proxy/?k=01e5ab63&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKcsVr1D1LomUdov9f2xaACbTGxFV1PrIaibfWoyLQM0OjHR2Kfg8hW5MX1RUlNTVg0OHjWV1rjsdYIy2bWk3swLwiaT9xib6czrX4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D23)

左右滑动查看更多

代码块

![代码块示例 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=b11afaff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKdfBtbC5yEhDicBDmqwzZ6XOqho4OPWw4v8hicSUiaauOn9LKnanqYnIMo9sGcnznqUbc37w3nQChdGuvnucj2AwpLapp2w1oThcY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D24)

![代码块示例 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=831e0ac5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKfpVmk7qHaFiaOnQwia5BvjmjLzTUMadp2lRJFrhlRudcjrRMWbUejEBibvYbphc91WML0rsINAgbV74ksOROK8LTYh3wiace8ZBHg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D25)

![代码块示例 3](https://wechat2rss.bestblogs.dev/img-proxy/?k=3f64b789&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKcLOvZgNnE7ibuw9Y2icbiaIwNEBXibXfZia0anBrbtwraqscGKGqJRLzI3KeMwzW2WMeZibGAmvhbibOPVibGA1oMbQQAVlWv9CbSiaqic4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D26)

![代码块示例 4](https://wechat2rss.bestblogs.dev/img-proxy/?k=efb38400&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKdomtDGkLwGbHe7sjGWBrFC2MO5DcGTpXUNxKR4eliaCgURic3TQV2iaNm5DjqRkdJcRAN58jWFtykbEaQgkRXRBLKAU1lofibtTPM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D27)

左右滑动查看更多

全球多语言

![全球多语言示例 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=2b072658&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKfXicW7hOfu60WSJCWxbwPvNGCYEfiasMrSsOQia5zibpCZSNwWsLd6S8DuNSvcOrytibAPwHACsGZ0JRbJ8LUUzzprwRk2Ox87Agibc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D28)

![全球多语言示例 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=5b6f9cff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKc2quaeIoto3bWmZuibYyuog9uWSPBdhohBIr3DjDRgmBcDibRkTdPOicOXbFy71teXnupcTEIe1dOBricOw3l8DjRQnMQotX3yzdA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D29)

![全球多语言示例 3](https://wechat2rss.bestblogs.dev/img-proxy/?k=3a87423d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKcxiac79nrv2En0OSVMiblvvibtZIQM4BTeQ8afstnr91TmaicOjM91g9LiaH8Y5ENMuDfmP9ia9ficlOGg0DxWYV9L3FrMSYUZHOk7iaM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D30)

左右滑动查看更多

中国少数民族语言

![中国少数民族语言示例 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=789d8b1b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKflv99GIkxWkJyAgic3RF0u5IRhicxxdeMc9VlGWYrhCUUu6FbfOzHmLEk87vMJ4hCw9YrFa2KAk2NyQiaMoqYhHdPW2Cv2g51HhY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D31)

![中国少数民族语言示例 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=9352790e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKfSdg7P0Vhc3w29cRVnWAakLIG11ybpnYKqXE5LJtc5NFJMyEgDdsCB1KU4hzf5nVBFJgpRgdVLicBibR7Eq3LNSdX24TIbjiav8U%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D32)

![中国少数民族语言示例 3](https://wechat2rss.bestblogs.dev/img-proxy/?k=2305ed0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKc4U3zwaBRQic06NFxiav6iapmAERr87ON6Z8icJPQGDsjoAsXFTibdavsfd63Etg2JEfVbdHVOBWoXgiaLZKiblibRDS7r5PERnGczMSs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D33)

![中国少数民族语言示例 4](https://wechat2rss.bestblogs.dev/img-proxy/?k=801250fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKfBJWB5tTHokpjSCSuRszkK9Ihyic06OmkCnZG4joYKC0w8yeliayq1yiafRc74HDbTvgbbhfHt9B7EibYWXx56NKtg2mq7LmgIqy8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D34)

![中国少数民族语言示例 5](https://wechat2rss.bestblogs.dev/img-proxy/?k=f98d1c19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKeoQpJZQ6Z2mn3GQkHM8JgnDDkPHLclpPBBszvSqMuuWKMzgHBknqodfbTHX0ovcJHiccbS1YjDqBE4p1KQuMZ9BIVqSrgQCMAI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D35)

左右滑动查看更多

### 多页合并

#### 跨页文字合并

![跨页文字合并示例 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=031bb1e8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKdByPhwl6Ka5poiaiaCAD36cZa3W3WMFbHEJPDntvulecH1SSEzPbhuTP6R0M4olA3hW4Wia1Wz2h6dDPmAZUFnSO72Xbl9TAlQSE%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D36)

![跨页文字合并示例 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=fa8cfb84&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKd23nyNaBschJFSAALq0dvSaHibVUibbcvogGkiaicDibVZ9lLAfg7rBPLicZWcCPXLYPJD245zicesaiajIbGia1qg5VyzicxKcRuwqexSM%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D37)

左右滑动查看更多

跨页表格合并

![跨页表格合并示例 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=79b225fb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKdGnVlib5ljmn2WUTJVB76vyAXlJ7zKDib9S9MibicPlc18CibicewBDavicicvTH2HXsqJib4xkt4FJa6licXs74SY9ia06ibjUSjEcHbPQcg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D38)

![跨页表格合并示例 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=390f435f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKfBAjnj05YibpQS3BfmnTcgB2SgXv3QqNE2EkTNiaONxRDVibzu63WF4NLyVa6dgkaUep2CGfB4Tnq0g5TUDBAmReaIS5L7miauo70%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D39)

![跨页表格合并示例 3](https://wechat2rss.bestblogs.dev/img-proxy/?k=e1dc5823&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKdOW1zCnhVDNiaYhAiaD1faeeOibOnzXotpqf5GEVl8yMab1SicjKJqpic2ZB7z57pohjPjF603EOSQd8b0Cnb1TNyl8he1l8lOuzF0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D40)

![跨页表格合并示例 4](https://wechat2rss.bestblogs.dev/img-proxy/?k=e9ef9ae9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKfYGGjm1xptMR0F9ZrBIU7Ew1f3nMq5mQmZicDZwVibU73lmesKws6t4n1Zic8U1r9CbCUKfzym5FsgZsEBNcibhbkiciaQ2LOaWL1sY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D41)

左右滑动查看更多

标题层级恢复

![标题层级恢复示例 1](https://wechat2rss.bestblogs.dev/img-proxy/?k=73f91bc6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKe47MdX2UhTico9hmOHJx3jkiaicPpibK6aZBGXhVe8CV37YtNe3iaguOVSZwM3FBfmzHPlaWCh9RAOibH7KBMLoahuIW6Lm2EjQOIBU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D42)

![标题层级恢复示例 2](https://wechat2rss.bestblogs.dev/img-proxy/?k=9045cc82&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2Fxg63YSqNBKd26zAzRSnwicc4s0E9syXdtydTTszyw0IyWiaHs7zn3uib0jBxNpRB4wOOyLCm058pGqbX7pXleL8P1hSxUgA7OvzT8zRFBASNEs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D43)

![标题层级恢复示例 3](https://wechat2rss.bestblogs.dev/img-proxy/?k=eb9f33a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fxg63YSqNBKdtP3ROOJAibRQKAsnsFzxnqhTDibsCQJib5pCt0Fqu17vwaWKqpQYxDhRnySr81S7GefJJE9yjOpssic4CviboT3powA5dgyicAiceqs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D44)

左右滑动查看更多

**05**

**本地部署与推理**

PaddleOCR-VL-1.8 可通过 PaddleX 运行完整的文档解析产线，读取本地图片或 PDF，输出 Markdown 和结构化 JSON。

### 从魔搭下载权重

```
pip install -U modelscope  
  
  
export MODEL_DIR="$PWD/PaddlePaddle/PaddleOCR-VL-1.8"  
  
  
modelscope download --model PaddlePaddle/PaddleOCR-VL-1.8 \  
  --local-dir "$MODEL_DIR"
```

### 启动 vLLM 识别服务

宿主机需安装 Docker 和 NVIDIA Container Toolkit。使用 PaddleX 官方镜像，将魔搭下载的权重挂载到容器内。

```
IMAGE=ccr-2vdh3abv-pub.cnc.bj.baidubce.com/paddlepaddle/paddlex-genai-vllm-server:paddlex3.8-vllm0.19.0  
  
  
docker pull "$IMAGE"  
  
  
docker run --rm --gpus all --shm-size 8g \  
  -p 127.0.0.1:8118:8118 \  
  -v "$MODEL_DIR:/models/PaddleOCR-VL-1.8:ro" \  
  "$IMAGE" \  
  paddlex_genai_server \  
  --model_name PaddleOCR-VL-1.8-0.9B \  
  --model_dir /models/PaddleOCR-VL-1.8 \  
  --backend vllm --host 0.0.0.0 --port 8118
```

### 解析本地文档

另开终端安装 PaddleX OCR 依赖，生成 PaddleOCR-VL-1.8 的产线配置。以下 PaddlePaddle 安装命令对应 CUDA 12.6。

```
python -m pip install paddlepaddle-gpu==3.3.0 \  
  -i https://www.paddlepaddle.org.cn/packages/stable/cu126/  
python -m pip install "paddlex[ocr]>=3.8,<3.9"  
  
  
paddlex --install genai-client  
paddlex --get_pipeline_config PaddleOCR-VL-1.8
```

在生成的 `PaddleOCR-VL-1.8.yaml` 中，将 `SubModules.VLRecognition.genai_config` 配置为以下内容，保留其他配置项。

```
genai_config:  
  backend: vllm-server  
  server_url: http://127.0.0.1:8118/v1
```

将待识别图片保存为当前目录下的 `document.png`，执行以下代码。处理 PDF 时，将输入路径换成对应的 `.pdf`文件。

```
from paddlex import create_pipeline  
  
  
pipeline = create_pipeline("PaddleOCR-VL-1.8.yaml")  
  
  
for result in pipeline.predict(input="document.png"):  
    result.save_to_markdown(save_path="output")  
    result.save_to_json(save_path="output")
```

识别结果写入 `output/`。产线首次运行时还会自动下载 PP-DocLayoutV4 等所需组件。

点击阅读原文，即可跳转模型合集~

---

👇 2026魔搭开发者大会

与全球主流开源模型、AI 工具的核心作者面对面

即刻报名

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7846d6f6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZTrq0PLqoibxzCJUCzsLQ6K7TPiaibRpCMraZQ0Tps4kS1BAegxe4ibXxTChp2EqSy0ZTicpibjyODQbfJQnBdibqfNfgfLkB6ITrtsqk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D6)

[阅读原文](http://modelscope.cn/models/PaddlePaddle/PaddleOCR-VL-1.8)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4f063051&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247516370%26idx%3D1%26sn%3D1b694922ce6d63a66e329d3d1935c7da)
