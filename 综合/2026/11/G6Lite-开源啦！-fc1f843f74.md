---
title: "G6Lite 开源啦！"
source: "数据可视化 AntV"
category: "综合"
score: 70
published: "2026-11-24T18:31:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3NTU4OTc3OA==&mid=2247501667&idx=1&sn=486a1d129332bd887f05f9b1eaf59c3a"
tags: ["G6Lite", "WebGL渲染", "图可视化"]
---

# G6Lite 开源啦！

AntV开源大规模关系数据图可视化引擎G6Lite，采用WebGL批量绘制与布局按需加载，首绘中位耗时34.85ms。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3NTU4OTc3OA==&mid=2247501667&idx=1&sn=486a1d129332bd887f05f9b1eaf59c3a)

## 内容

原创 更笙 2026-11-24 18:31 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=920973c3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlbtM8g9o1t4EqicWPictmHU3nx1nffcWtql20x1trvCaSaEvaibmeicrghd0nRbqmhU9bGicKlHX5AzFSAXKsAIzroria6AVR5HuGSVxebTxFI95E%2F0%3Fwx_fmt%3Djpeg)

轻量图可视化，为大规模关系数据而生，丰富的布局与交互，配合轻量高效的 WebGL 渲染，让大规模关系清晰呈现，让数据探索流畅自如。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=29b423e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t5pcicmnpVyox7SLnCYcTllByHVgYvANO0tJ5aL64W7G7KybuEu2wwcaYRGRqfmjlLPa7fLicgMr7euBhPYmdCI9bT8kWRNZ52XI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在一张包含 **8,798 个节点、71,077 条边**的论文关系网络中，怎样才能找到真正关心的线索？从看清全貌，到聚焦一篇论文、追踪相关联系，每一步探索都离不开流畅的缩放、平移与高亮。这需要图引擎在呈现大规模关系的同时，又能及时响应用户操作。

从论文网络到服务与设备拓扑、知识图谱、人物关系网络，这些场景都有着共同的需求：**既能看见全貌，也能深入细节。** 为此，AntV 开源了 G6Lite，**G6Lite 是一个面向大规模关系数据的浏览器图可视化引擎**，帮助用户在浏览器里探索复杂关系。其核心能力是：

* **轻量加载** — 核心与布局分离，算法按需加载，降低初始加载开销。
* **高效渲染** — WebGL 批量绘制与增量更新，支撑大规模关系图的展示与探索。
* **丰富布局与交互** — 提供多种图布局，支持缩放、平移、拖拽、选择与高亮。
* **灵活定制与扩展** — 按业务数据配置样式，按需扩展图形、布局与交互能力。
* **AI 协作开发** — 通过 G6Lite Skill，让 Agent 协助创建关系图、调整样式和配置交互。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=98502df8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FlbtM8g9o1t4Ibc7ulCWZthWltQpEP6haqJTaM7PHca2mg6icZJPow5RKOlPLPTQgAORibhqoiaIt50uleJgKkqPC5rmwFpNicwYOIP3XFonpOHI%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

## **性能跃升：大图首绘与高亮实测**

大图探索包含两个不同的等待：第一次打开时，等待关系图呈现；选中目标时，等待相关关系高亮。我们分别测试这两个环节，观察 G6Lite 与 G6 5.1.1 在相同测试条件下的表现。

### **首绘：更快呈现整张图**

使用同一份图数据（相同 5,000 节点、15,000 条边及自然布局下）与预计算坐标，关闭标签和动画，各预热 3 次后测量 20 次。G6Lite 的首绘中位耗时为 **34.85 ms**，G6 为 **1,476.55 ms**。计时从创建图实例开始，至渲染 API 完成后再等待两帧，不包含库加载和布局计算。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=10f6c4ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FlbtM8g9o1t7b4gYWRicAVicfkyiazG9icoc4iaicfz2XkKjP53WIUKOqIkfsIrLASUJt61hdGyzmXbM1pHjiadibQWv2XicxZ7RQmhianQsQ1cXgKuibO4%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

### **悬停高亮：更快聚焦关联关系**

聚焦同一节点，突出其直接关联的 6 个邻居节点和 6 条边，同时淡化其余元素。各预热 3 次后测量 20 次，G6Lite 的中位耗时为 **61.45 ms**，G6 为 **1,009.05 ms**。计时从高亮事件处理开始，包含绘制后的两帧等待，不包含鼠标命中检测。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=420cb55c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FlbtM8g9o1t4SHFrH8fdzYnlVmpXByAv7o1wrvtibDzoanIauhEbYgWp0ZrtP3X25Dh3DVzCaKlrN5FCzYFNluGERQwAKnDrqQYZFjicibT3tRQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

在本次 5,000 个节点、15,000 条边的测试中，G6Lite 的首绘和悬停高亮耗时均低于 G6。更短的首次呈现等待和关联高亮响应，有助于用户更快进入关系探索，并更连贯地查看节点之间的联系。

## 轻量之道：高效渲染背后的设计

大规模关系图的开销贯穿整个使用过程：打开页面时需要加载代码，呈现关系时需要绘制大量节点和连线，持续探索时还要响应平移、拖拽与高亮。G6Lite 从这三个环节入手，减少不必要的加载与重复处理。

### 按需加载：**按页面需要引入布局算法**

如果数据已经包含节点坐标，页面可以直接绘图；需要重新排列关系时，再引入对应的布局算法。

G6Lite 将渲染核心与布局算法分开组织。在 npm / ESM 接入下，数据已有坐标时可以直接绘制；需要重新排列节点时，再按配置加载对应的布局算法，让渲染核心与布局能力按需组合。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=06bdbc31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FlbtM8g9o1t5icZ3svkjTKIDzialbe4coX8tMDUkWFLMPpLVIBwYe9e6pJ7lRGOAah5QrrD1qDJuCSyIKyTCyAlxQFk4PuL2zEkl35nXThbDgo%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

### 分层绘制：**让点边绘制与文字排版各展所长**

关系图中的大量节点和连线适合批量绘制，文字标签与业务标记则需要灵活的测量和排版。G6Lite 使用 WebGL 负责批量绘制节点和连线，Canvas 2D 负责绘制文字标签。两层共享同一套坐标变换，平移或缩放时，标签始终与对应节点保持对齐。各图层共享坐标变换，在平移和缩放时保持对齐。页面既可以展示密集的关系网络，也可以叠加名称、数量和状态标记。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=48862cf5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FlbtM8g9o1t7PK7tLjjia8Iib0gjWAqibtKZ872SNJbZatlDtMNBS933e42aBeJPiajExsMxEaZskwXHsdnhy3ALEmsEVYcoeUiat1zicNZ9px7XO8%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

### **按变化更新：尽量复用已有绘制数据**

一次交互，并不总需要重新构建整张图。G6Lite 根据变化类型选择更新路径：

* 平移或缩放时，通常复用已有图形数据，更新视口参数后重新绘制。
* 拖动节点时，更新节点位置及受影响的连线，在支持的路径上更新相关缓冲数据。
* 切换节点状态时，在支持的路径上更新对应样式；涉及结构或复杂样式变化时，再执行必要的重建。

通过区分视口、位置和样式变化，G6Lite 尽量复用已有结果，减少连续交互中的重复计算与数据构建。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5106024c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FlbtM8g9o1t4ZWkLv0t1aoiaIxEibSia7HGT5u5gHEde38ZwMRgFjNInV2WtLbXKNpPr912gkr1pDYKxyJnHO4fYfrtGMJHDm4GiatuDvIIhRay0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

从按需加载布局算法，到分层绘制点边与文字，再到根据变化复用已有数据，G6Lite 将减少开销贯穿于加载、绘制和交互过程。在此基础上，业务页面可以进一步叠加状态标记、关系展开和自定义表达，让大规模关系图服务于具体的分析任务。

## **业务实践：让真实业务中的关系探索更连贯**

下图是我们真实业务中的某个场景，需要通过关系图查看内容、评论、用户等点类型之间的关系定义，完成草稿模型的关系梳理和点边属性配置。当前草稿包含 1427 个点类型、141 条关系，定位目标点边、点击进入属性配置是这类大模型中的关键操作。

接入后，本机独立画布首次绘制中位数由 **72.5 ms 降至 26.5 ms，耗时减少约 63%**；画布点击响应为 **29.9 ms → 20.8 ms，也有所提升**。用户可以查看内容与评论等类型的连接，定位需要调整的点边，再在原业务属性面板中核对和修改配置。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c4055aae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t6KBTLuZHXErvCGjibMjVEZgnslVjhMBXicIic3ibozyts0duPbVricQNe4PWaKoagpLic8Q8j3ZJiaXXA7xVsIzZBgHbT4UpGEA3YVHg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

除了改善大规模模型的展示与交互，G6Lite 还提供业务标记、数据更新、自定义扩展和多种布局，便于页面根据具体任务组织关系、呈现信息。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=54bfe4ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FlbtM8g9o1t75So4bMEvt9D4Mm3Vxl2IUov9h6cB74Wj3Y4XbuePLpO6da7kic2npnaaNWjhXQ0383HQ8AoYwQic9T6aJcIPNjXiaLiavZkKtGiaI%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

可以怎样用于业务：在节点旁展示状态、数量和图标；标记较多时可收起并悬停展开，控制画面密度。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d4f24a1d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FlbtM8g9o1t4K2PKMjPwJfXJVDerOcfMI0yP24BVxGZIZSJXmiaaSe6F2d6pcPdibda0Fol1A0zwv4bQ9oRRtq4CiapQRaibSJYWDctKCgGAEaNA%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

可以怎样用于业务：将业务查询返回的节点和边加入当前图，或更新已有节点状态，支持沿当前线索继续探索。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8ddf243f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t7Ss2rdnXFS3ZaUes35Gqo74icKYAExc5KBg5Bu6hzQibF8wjTt9yddYCUNZ1g9MKyfbHHBOTu7c3kQTbOiaEpL4prvSpoyWdePyA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

可以怎样用于业务：根据关系结构选择网络、分层、鱼骨或缩进树等布局，适配关联探索、原因分类与层级展示。

## 场景选型：G6Lite 与 G6

**G6Lite：关系图的点边逐渐增多，缩放、平移、高亮等操作又需要保持流畅时，可以优先评估 G6Lite。例如在服务拓扑中追踪调用链路，或在知识图谱中连续展开关联实体。**

**G6：节点数量相对较少，但需要深度定制节点或画布交互时，可以优先考虑 G6。例如把节点做成带状态和操作按钮的 React 卡片，或在流程编辑器中通过拖拽创建连线。**

**总之，大规模关系探索、交互流畅度优先，可以优先评估 G6Lite；需要丰富的样式、复杂的交互与扩展能力优先，可以优先评估 G6**。 节点数量并非唯一依据，实际选型还应结合边与标签的数量，在目标浏览器和设备上验证。

## 使用 AI 快速上手

G6 Lite 提供了专用 AI Skill，可以让编程助手结合项目代码，辅助生成关系图、调整样式和添加交互。你只需要描述数据关系和预期效果，再根据运行结果逐步完善。

安装 Skill

在项目目录执行：

```
npx skills add antvis/G6Lite --skill antv-g6lite-graph
```

随后在支持 Skill 的编程助手中打开项目，即可通过自然语言提出需求。安装与使用说明

描述需求，生成关系图

例如，将下面的提示词交给 AI Agent：

```
请使用 antv-g6lite-graph Skill，在当前项目中创建一个关系图页面：  
- 展示账户 A、账户 B 和设备 X，两个账户都连接设备 X。  
- 不同类型的节点使用不同颜色，并显示名称。  
- 使用环形布局，支持缩放、平移、节点拖拽和关联高亮。  
请直接完成代码，并说明启动方式和页面入口。
```

整个过程可以概括为：描述需求 → AI 生成代码 → 运行查看 → 对话调整。初版完成后，可以继续提出具体要求，例如：请增加“适应画布”按钮，并在点击节点时展示节点详情。通过这样的连续对话，可以逐步完成图的展示与交互。每轮修改后，运行页面检查效果，再决定下一步调整。

如果希望手动接入，也可以参考快速上手文档，安装 `@antv/g6-lite` 并创建第一个关系图。![](https://wechat2rss.bestblogs.dev/img-proxy/?k=49a847a3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FlbtM8g9o1t7YFk4eJI8NtjXBa4IBOmNHrWQ4JpXwhPovwLazV649pzY6rStm6yyad6oGTFwSY7smwplUu92LqqiauLkic5f32BePr6eIbmqL0%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

## 即刻体验：开启你的大规模关系探索

欢迎来体验 G6Lite，开启你的大规模关系探索！从一张真实的论文关系网络出发，缩放、拖拽、聚焦节点，发现关系中的线索；也可以跟随教程接入自己的业务数据，探索你关心的关联。即刻体验：<https://g6lite.antv.vision/docs/examples>

📣 欢迎在 GitHub（<https://github.com/antvis/G6Lite>） Star ⭐️，也欢迎通过 Issues（<https://github.com/antvis/G6Lite/issues>） 分享使用场景、反馈问题或提出建议。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=70a9e275&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3NTU4OTc3OA%3D%3D%26mid%3D2247501667%26idx%3D1%26sn%3D486a1d129332bd887f05f9b1eaf59c3a)
