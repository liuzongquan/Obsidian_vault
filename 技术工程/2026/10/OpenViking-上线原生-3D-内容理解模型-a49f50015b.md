---
title: "OpenViking 上线原生 3D 内容理解模型"
source: "字节跳动技术团队"
category: "技术工程"
score: 76
published: "2026-10-28T18:34:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&mid=2247523852&idx=1&sn=f753b63616a0f85bc2a12fab780e7d5d"
tags: ["OpenViking", "3D内容理解", "STEP解析"]
---

# OpenViking 上线原生 3D 内容理解模型

火山引擎 OpenViking Agent 上下文数据库上线原生 3D 内容理解模型，支持 STEP 文件导入解析与信息还原。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI1MzYzMjE0MQ==&mid=2247523852&idx=1&sn=f753b63616a0f85bc2a12fab780e7d5d)

## 内容

Viking 2026-10-28 18:34 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0937d668&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FFGB4hYw9FeeyvEyZECR6SBiaQZUXX5gPyJ2ETBAsZAbbmmopLm8I1MPCeadKCckqK8tg3oEeHLDHmtiaX755ObuXNu8d6z1IJTq8KicAj4tzIU%2F0%3Fwx_fmt%3Djpeg)

🔥**10 月 20 日，OpenViking 发布原生支持 3D 数据导入与解析的内容理解模型。**

现在你可以把零件模型、工程图纸和项目资料都交给 OpenViking，在豆包工作/Workbuddy/Codex/Claude 等 Agent 中描述你要找的结构，让 AI 帮你找候选零件、整理 BOM，核对供应变更带来的影响。

**OpenViking ✖️ 3D 内容理解模型**

OpenVIking 是火山引擎推出的 Agent 上下文数据库，支持文档、图片、音视频等多模态数据理解。

今天迎来重磅升级，上线首个 3D 内容理解模型，支持三维STEP 文件的导入与解析，信息还原率做到 100%。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a33dd239&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9Fec5JhXYBN2zsV8UKFxC0s2VKK6mIicv5m49sticwYQZX832BoDET0UFUFMvotMAUGArE1ZkPhb5ybmejqeTgUQD9s5aebY5cmYpQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

导入一个三维 STEP 文件，解析产物会包含其正交六视图、八轴侧视图、信息摘要及模型明细，涵盖几何、PMI、装配、工艺等全部原始信息。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=27039027&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FedxB3f9NgvgQB8L9bbTGafkFKZDQU4PTC2w3OOGjZGUWAsraL3oScXwgvefiaSwHBKEPqDyePnsnvSJGJxJw3zPSFl3bzeuYj2c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

解析目录

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b77e08f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FedFKIQiaCP4YnDfpZUnaYp6GMGV3ibibqr9LcAT0qbhfCiau6b0x02ztsWbgsv61O5e9A1MlStkyuC2L6qFVuBURNPSyamia3qWqP6w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

正交六视图

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b0b5c10f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FecsGkZ83SuN0PmTHG3kCvIozRfVgRhUUjvGHjzT1IR4mibk7rIkDI5iczNpsZduzs7oRicV4Mxc3XIcVDsPPSKiaGibs8zGGhsMFyA4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

轴侧八视图

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7880d9c9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FefokJhwsczWUPGFL2JSgzjtib7KicesTe9IRhFpK2BWfvTwzIrSwCXMMe1Tdjxl2iboF4ow1xVQKN2tGKAx2tZodv888dWdxtBVmw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

信息摘要

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea03fe1d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FeelHLyyuYfnwxKA2U3ub4uQnodyP6wuJnLeL19ic3y8CJvNDT7nDYxgSZPdLpAdUljtXAcXCth13Au36iaRicjN0ib00TZJMS71hKg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

模型明细

左右滑动查看更多精彩内容

以上内容，OpenViking 均会建立索引，并用于下游模型推理。接入 Agent 后，可以在以下场景感受到价值。

**场景一｜让 Agent 理解三维结构，找到那个零件**

一个做机器人零部件设计的结构工程师，电脑里已经积累了大量的模型和工程图纸。

当需要为新机器人设计一个安装支架。你需要翻历史项目、查零件库，挨个确认有没有可复用的设计。

而现在，你只需要将机器人零件库，图纸，项目资料全部上传到 OpenVIking，连接到你使用的 Agent。

对它说：“我要把这台机械臂固定到设备的竖直安装面上。帮我找一个 L 形安装座，水平面承接机器人底部，竖直面连接设备，并避开侧后方线缆。帮我找下有没有合适的零件”，再附上一张新机器人连接位置的截图。

Agent 就会自动推断：水平面有 4 个 Φ11 孔，孔距为 160×160 mm，竖直面另有 4 个连接孔。线缆侧可以朝开放方向布置···，并在 OV 库里找到符合该特征的零件。

以后，再也不用担心重复设计，任何你想找的结构，Agent 都可以帮你完成。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=50a51451&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FefdEb9SUUctruvsVLwEic74ibmicYia4LS8FaGuZ2Jt8KvUKgf0heNlfETiaia3OVCwQvw67RIHLVS1Zp23xD14S20ibn4gicmicNXC4XKk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

原始机械臂模型

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1bde46f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FecjOFBg5OEIIvtr2mMaEibn9tSLGEWcKZT6poDnEzaYhkZDCJkuoEibKlFx6vDIa4iclvianuj7DzRY7znLov6O0OSzZOibmGBfHDlE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OpenViking + Codex检索

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d0da0a47&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FecGZEKhekibWt1I2ohZKgCIiczibltqYLDIuicibbRmAMBPxJD1Obpu1yk6Jd201Zd4JGFZWt1LQAaU5ZIM23E099439JmOxrO2MDqY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

检索到的零件 (D063)

左右滑动查看更多精彩内容

**场景二｜BOM 清单与成本，一句话搞定**

你完成了新零件的设计。但在发给采购前，还需要整理出 BOM 清单，并完成成本估算。

这一步非常简单，你只需要让 Agent 根据 ov 库里已有的历史采购报价、公司的 BOM 要求。

把 CAD 软件的导入明细给到 Agent，并说：“帮我整理出 xx 零件的 BOM 清单，基于历史报价完成成本估算”。

Agent 就能帮你一键完成，直接发给采购，工作效率大大提升。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b372773&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FefAfKWiaUvRGDVsANPW4OrTUFwsibDSpXYrOMqPichVD8iaLFG1Or348bsB8ibKnictICImotzFiaib5kTJW47XoY5hMyicfJHvcVYod7ics%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

原始机械臂模型

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=79ed83d2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FedggXwXftzeMGaFlrOkCZ5SQgqcWz5ecuMRgfJ5f8ENJmoKROmVJP2AafSuic6zvG8qz89FURJhy3icx69sJSFZITg9kzCBwNJxg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

FreeCAD导出的BOM明细

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b515ab65&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FecggjpQ3AoEsrTFCsicibZC5fdibCHPiayWq6KBeRYUa6PFvTsvt1uYNGdRjsGaCKQKMfEZCGWWeU7roDXkB2fg2KG7kq9W2icvsMRY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OpenViking + Codex处理

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e74a8c11&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FedSdFXuWnWnl5p0m8gNIFL28zRgVwBSicdvjYTYlTgFr8vZoXDl5Zll3XLkuuBsXTRAOZsGnoib6FOicAtRKfUY6qqpGPvBxjRkww%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

BOM清单及成本估算

左右滑动查看更多精彩内容

**场景三｜零件断供不用担心，影响范围立刻确定**

当一家螺丝供应商突然断供，相应下单、产线上的生产，售后的保证都会受到影响。

作为负责人的你需要第一时间查清范围，应对风险。

但是 M3×8 内六角圆柱头螺钉已经用了十年，相关联的产品很难穷尽，盘清影响更是难上加难。

不过，你不用担心。只要零件库、BOM 清单、采购记录存在 OpenViking，那你只需要把零件的信息，又或模型文件，甚至一张截图给 Agent，对它说：“帮我找到这个 M3×8 内六角圆柱头螺钉都在哪些产品中有使用，用量多少”。

Agent 将理解这根螺丝的所有特征，并跟库里的零件做比对，沿着 BOM 和采购清单就能找到所有相关联的产品。

有了 OpenViking，风险应对也有了保障。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ae1741ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9Fefjq1EI41W9PXMONrKl4gcDlsWcTUuzicTxxKOe1QEjmTVSF1icLX6icX2ia8XmwRibQIjR0tuiawOjUCmtOCnDNIq8uepwNZPE6uuibM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

断供的M3×8 内六角圆柱头螺钉

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2875e8da&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9Fec1hEdytmnCH2TSlibs8WmxTlG6waCHnJBw0BfMHp9iaYgbAL2rhd33mywtjpFNfwc8OvfzLCxuOktiaqoNrkibCUU9ibBxl4IxWSDU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

OpenViking + Codex处理过程

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=04bb91e1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FFGB4hYw9FefqObYxsLm43Wm5zoQMjoibNwkTcbUiaArKqkAtvCpmfOU8rsgXy2qubIfFfsSP4YXrkRQ7cBAmEqxjRetVmB6icvjcD7jE1wppOs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

螺钉具体位置及用量

左右滑动查看更多精彩内容

**最后**

OpenViking 作为业内首个理解三维世界的 Agent 上下文数据库产品，后续将陆续支持dxf、iges、sldprt、sldasm 等更多格式的导入与理解。现在接入，后续上线无需额外操作，即刻使用。

🚀 **上手试用，前 50 文档免费****：**

<https://s.c1ns.cn/UfurW>

🌟 **开源 OpenViking****：**访问 GitHub 仓库（<https://github.com/volcengine/OpenViking），为我们点亮一颗> Star！

❓**三分钟测出你是哪种 Agent 饲养员选择属于你的 OpenViking：**

<https://blog.openviking.ai/post/should-you-use-openviking/>

💬 加入飞书交流群&微信群！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5a6be467&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FFGB4hYw9FefxZuUHCIZNcNpuLqvrC5dS0hlWMVhJJPTAib3NH10RejhukcUlw8aO7sVBN62oxHb6XklKyfm1hB0tXgjmWvkAR1OWdmtsS9nE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

点击**阅读原文**立即体验👇

[阅读原文](https://www.volcengine.com/product/openviking-service?utm_medium=social%5cx26amp;utm_source=wechat_bytetech%5cx26amp;utm_campaign=enterprise_knowledge_system_ai_20261028%5cx26amp;ov_target=landing)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b3ae36b3&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI1MzYzMjE0MQ%3D%3D%26mid%3D2247523852%26idx%3D1%26sn%3Df753b63616a0f85bc2a12fab780e7d5d)
