---
title: "OpenViking 3D 理解模型 X 汽车行业 Benchmark 数据库"
source: "字节跳动技术团队"
category: "技术工程"
score: 83
published: "2026-11-19T18:00:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&mid=2247524531&idx=1&sn=389bd912508d0b689da757928f16a91e"
tags: ["OpenViking", "3D理解", "汽车Benchmark"]
---

# OpenViking 3D 理解模型 X 汽车行业 Benchmark 数据库

字节OpenViking以整车模型为例展示3D内容理解能力，可解析174个零件的几何、公差与装配关系。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&mid=2247524531&idx=1&sn=389bd912508d0b689da757928f16a91e)

## 内容

原创 OpenViking 2026-11-19 18:00 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e0a6b5d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FFGB4hYw9Feev1JSmAb8AZcxjTibdR4ICPl2iaSYRKfjdoYKSQ3l3gGgeGKuae9otOk1Fvb8GGMzjKldvJKRMy4zMjq5icRsMPLe54LdI9kRhiac%2F0%3Fwx_fmt%3Djpeg)

**OpenViking如何理解整车数据**

OpenViking 10月20日发布原生3D内容理解模型，支持三维.STEP, .DWG文件的导入与解析，信息还原率做到 100%。**以如下整车模型为例，包含174个零件定义，445个安装实例。**

导入整车模型，OpenViking首先会围绕零部件、装配关系进行拆解，**形成【整车概览-车身-底盘-动力总成-内饰-仪表盘与中控-外饰-座椅-电子电器-空调-流体】的结构目录。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b6b55915&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FefmUYShFZRlSkveDqC7AoekWrlHcYfozrhC6Tw8KeQgN0uffLgrFwBIozE8JEfPMQXTl8DqXaCK7DsknSgnxRSvpZT1jW8O9UM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=52de6ab1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FecOqqQKEGSkzA4tdDMHTW5J7YfqGCPI9eTpfAkQ6SbPzPhebELSa6EvGwzKqibaGymT86ib7YRicrXPw9aJyklcU6DZXn6bVAHIlw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

原始模型

整车模型结构目录

再基于3D理解模型，将零件拆分归类，分别**解析出其中的几何、尺寸、公差、工艺数据，并保留完整的装配关系。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d7c7939&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9Fedt9zlCt90J8Z872G1CGiaGMmF2VKlwgWWY7JChIG9VbCJQr64YKOpY8up8U20rmJsfibPpenicZEtialVyvYVEoVgdnUEI0Z0pnW8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

解析目录

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2e943c51&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9Feeiat0YqMAYBZ0fbuiaTk2glOZObwKS6HNV3TDtkRibP6u2IytiaPjBQBzPukkYVPEQ590NAc4yaFAqPOa28RxRFcNxYwIIwYrOsxU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

正交六视图

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35af1044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9Feda46JnhUPCSTBrIibnesiaWYTNNGJbRTt0ONA94IgIosBwaKQE5ibzp5VRZ3uDKUnJBvp46roeibenLtk2UFOBu1eA3f2n9OnUMQk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

轴侧八视图

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d97f4d42&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FeeL8BAnhbWn4FIlfB7cawBjv85yDJ1JVp4QMJibA4dqTm18n9nicHqgngOkCr3GrSr4hs8pEhKfuD6GeAwVFpoPLNy9XcHpdPdjc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

信息摘要（含PMI）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8f4f07ac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FefUwHpHEIUvf7Uicib9bQKVyvduNiaEsljGd3CLAnqT9BQOyABEAeYv15EuicStkxJvqL2mXrbyHXyG6sz4fLEZnYsDVooFOARUqIo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

模型明细

左右滑动查看更多精彩内容

以上内容，OpenViking 均会建立索引，并用于下游模型推理。接入 Agent 后，可以在以下场景感受到价值。

**场景一｜一句话找到设计参考**

一位底盘工程师要做前置后驱跑车的后悬架，想参考捷豹 E-Type。

以前，你要在库里逐层翻目录，从底盘一路找到动力总成，再打开 3D 模型区分前后零件，半天才能整理出一张表。

现在，只需要将模型库、项目资料、采购清单上传到OpenViking，连接到你使用的 Agent。

对它说：“参考捷豹 E-Type 的后悬架，列出零件、材料和重量，说说布置特点，再估一下总重和成本”。

Agent 会跨目录找齐零件，按装配位置排除前悬架，还能看出每侧两套弹簧减振器的经典设计，最后给出清单：后悬架约 73 kg，加入差速器和半轴后为95.71kg，共29个零件和49个安装实例。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7ed57a19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FecSq7oD2pPXdF5dsAJPicqE65zkqjBkapPtM8qiaSBHoaKdvLymPv1vzdW8BwHmJW7CvicJzYmBvXsOgvv8dXjdxVJHSBFU9BhfHE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OpenViking + Codex检索

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=96a7530e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FefPEOSSQAEbUTYI2ibg0YHePLSbEpkuQ5O0NDMQtCq5kV2icxRHMbX6QpTW3XMzHKH10PkXWibkATKhWhptQBiaSaxV9eLwdetjIIQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

检索到的库内模型

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9279dd5b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FedeJ5JIWlhMIW5v5P2ab6oLPcJIL4TYrOcrR7IjeE2VWrw6Y8K0mkgxMYUuCvqvcxGGtmMu28QZpjdLNIZic3goQTWwaEEU03Tw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

模型信息摘要（含PMI）

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f08628a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9Fec4KGUF6zSbjuFHglwYum98Py4HOHjiakadIjFG4QLOscsN5CIdAD5IBg4icC1VRK35moLfdv9m2dAI4eLNicuicJTUia2S9yW3vzZI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

生成的BOM清单及成本估算

左右滑动查看更多精彩内容

甚至，当你说不出名字，Agent也能通过特征，帮你找到那个零件。例如：“发动机舱里那个装液体的塑料罐子是什么材料”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c91422f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FeeuD0Fmq3oHdHcIfKq5s2F8RFT6jBUqrgALgUbd54BB3TecMEBWeDtFWrGMSrsV7xiat2FE3g3syCYcVADnGSGGUUEJouXPdzrc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OpenViking + Codex检索

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=732ecce0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FecppXgCCHglGPJxmRIc3TYZNicCrsgwgwPklLqa6b9FqaeFic7icBgwLw2TtsLFn5P2qvLPdr4gFkTcU0dvMvqFFkyoMaibfGPIxI8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

检索到的库内模型

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4167eb4f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FecQyZicSJ3X9dqETVsdFPkLyroRic6foJffBUQpkw3N7fQ6Zkib9mH8RyPVicOt6LZmNUpFd43LVTMFblU53ibxMeYxuQZJ7QTPK7Gs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

模型信息摘要中的关键信息

左右滑动查看更多精彩内容

以后，产品怎么设计、用什么材料、有多重，一句话就能拿到参考。

**场景二｜设计完快速估算成本**

一位动力总成工程师刚完成变速箱方案，但他并不知道设计的零件、系统，成本是多少。汽车行业卷成本，但最懂设计的人却无法进行成本估算。

现在，只需要将历史的BOM清单、采购记录上传到OpenViking，连接到你使用的Agent。

对它说：“统计这台车变速箱的零件，按材料汇总重量，结合库里的单价和费率估一下成本，列出最贵的 5 个零件”。

Agent 会自动按公司的计价口径逐件核算，并给到结论：共统计出 42 种零件、99 件，净重合计 48kg。总成本为 2,348.61 元/套，含 12% 管理及利润。零件已按单价直接成本排序。

以后，工程师不仅专注设计，也能兼顾成本，甚至做到初步的采购，交付速度更快、采购成本更低。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c8548fc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FefDGPaUF0GliaFAbw4epWvNIy986sEFKJHBWnrgQp8kARs7NBzOp1GibOeHHNRek8P895z9NPpmhb64VNjMRZTI9ibJUWqAdAICB4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OpenViking + Codex检索

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2ab19c12&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FedMwUnfTQNZLUbzrx2HCickLXB6NoNWVl0vxz3cw7dX0RQHwnLTu5EVva1weZZDT2RRLokpto1OVxVQEIhx8JEFlyVRVvSnqib1o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

定位到的目录

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cd360074&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FeeGUiaCsOS6Dq1aybhEicVgjOn7vxY9Quib4AYKgevB6O9NePia0YGd00Kib6eo1GtkibuMVDRkmRtjcfUUsQkpYibTsOyxsX8Qm6INho%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

所有相关零件

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=690aade5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FefJHLcazS3LheCXiaDEeLJM2OoMYzXuPFaH7QJwjHBzjiaEekvjy9fQb326UlpN1Jzlz3K1lMAX0BoiaXNAiasZjlicAtEGUEqBTF2k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

生成的BOM清单及成本估算

左右滑动查看更多精彩内容

**场景三｜标准件归并，降低成本**

一位成本工程师在为新车型找降本空间。整车有几十种紧固件，同一个规格混用了好几套标准，零件号越积越多，采购和库存成本也跟着上涨。但要逐个比对规格、标准和使用位置，人工几乎做不完。

现在，只需要将公司的紧固件目录、归并原则、采购单价上传到 OpenViking，连接到你使用的 Agent。

对它说：“整车的标准紧固件用了多少种规格？找出规格相同、标准不同的螺栓，给出可以合并的建议”。

Agent 会读取每个紧固件的名称和 3D 几何，名称里没写规格的，也能从直径、六角对边和长度推断出来。再按公司规则逐条判断：同为 M8×40 的六角螺栓，澳标件可以直接改成 ISO 标准；细牙件要先确认使用位置；英制螺母需要连同配合件一起替换。最后给出结果：参与分析的 47 种紧固件，直接归并后剩 43 种，待确认项全部通过后可降到 38 种。

以后，标准件归并不用再靠人工逐项比对，一句话就能找到降本空间。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5b894bf5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FecLpNUcZzGk9FjYDu82VTOUHK7pCcXMMvnJww2O4uI04Xh3kcjPQG1ho9icCRAg2koTXrnh31dfic05xm0BmliacRlCVzqUGXShzI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b079709&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9Fedkg9Yvcp4Yia2WvibHzXfu58DB6Yib2WO7uPHIbvlqVTenibgr4OPnQ5tqDkibWpnMInXkt9khCeW9JQ3vmMuNJvBwHiaRJSzA0iaEPM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

整车解析目录

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c316724f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9Fed0bibvT65zwXPQ8Y4DtLw2XoC5EDV434JJ15lr4HcpjDvEpU28u6y5z2SicCCJFC3Puh4Qu2jf6S84RYIrDfJoRwaVgicJaGia3DQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

定位到的零件之一

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca03b301&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FefnhBicawecv85VpODtpptQ9Hx2U8rhDDwy8TOk3HtWUibXEQg0qGBoGmic1MX5ThiaZxQAmIJxr2ibZUqMQpSzouicdbSXePVDvb6oo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

生成的归并示意图

左右滑动查看更多精彩内容

**最后**

OpenViking 作为首个原生支持 3D 理解的 Agent 上下文数据库产品，能够帮忙汽车行业快速构建Benchmark数据库，连接 Agent，快速找到设计参考 -> 估算成本 -> 归并降本，大幅缩短交付周期，降本增效。现在接入，点击**「****阅读原文」**，即刻使用。

🚀 **上手试用，前 50 文档免费：**

volcengine.com/product/openviking-service

🌟**开****源 OpenViking：**

访问 GitHub 仓库（<https://github.com/volcengine/OpenViking），为我们点亮一颗> Star！

❓三分钟测出你是哪种 Agent 饲养员选择属于你的 OpenViking

<https://blog.openviking.ai/post/should-you-use-openviking/>

💬 加入飞书交流群&微信群！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c373725&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFGB4hYw9FefFJ4gRnOiaxPoRsO0MccaAicibV2iaTXHRQJzibVJuBPXZ9Et5SCnMZZAdu9fIoW4Z9QKWgvUq1tx0a5pdnzqcP2RFJtMCnNV7Khhk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ee414b14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FFGB4hYw9FecAJshU8VXZ1gicGvKgV71O9bywtOxFwYHbnpx00V0YSVTkI3oqxEjLibc9UBJ1zBDdMxdlOgITpz7HgENeC3UYvm5Igibia99gfRA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

[阅读原文](https://www.volcengine.com/product/openviking-service?utm_medium=social%5cx26amp;utm_source=wechat_bytetech%5cx26amp;utm_campaign=enterprise_knowledge_system_ai_20261119%5cx26amp;ov_target=landing)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=f5628018&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI1MzYzMjE0MQ%3D%3D%26mid%3D2247524531%26idx%3D1%26sn%3D389bd912508d0b689da757928f16a91e)
