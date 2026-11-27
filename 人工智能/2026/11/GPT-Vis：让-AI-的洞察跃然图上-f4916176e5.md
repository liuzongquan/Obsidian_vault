---
title: "GPT-Vis：让 AI 的洞察跃然图上"
source: "数据可视化 AntV"
category: "人工智能"
score: 70
published: "2026-11-27T16:39:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3NTU4OTc3OA==&mid=2247501710&idx=1&sn=8f839774233e7e8dd70ee9d173a161cf"
tags: ["GPT-Vis 1.0", "流式渲染", "图表可视化"]
---

# GPT-Vis：让 AI 的洞察跃然图上

AntV发布GPT-Vis 1.0，接口与前端框架解耦，支持流式Syntax渲染、主题定制与Agent Skill。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3NTU4OTc3OA==&mid=2247501710&idx=1&sn=8f839774233e7e8dd70ee9d173a161cf)

## 内容

原创 孟宸 2026-11-27 16:39 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3f944325&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlbtM8g9o1t6ttvk4zLhRbHIrKDiasicFhT9lUBq8HqgaUklyZSUPuZBtWP4iajzMd5M1Clo6VlbEP2szk2jbd4IibVm6RZQ8avqkXHXePBwyicdA%2F0%3Fwx_fmt%3Djpeg)

GPT-Vis，把大模型输出的一行行数据，变成可以直观看懂的图表。

GPT-Vis 刚推出时，我们希望“让模型栩栩如生”：把大模型输出的一行行数据，变成可以直观看懂的图表。到了 1.0，我们希望图表还能帮助 AI 把分析讲清楚。为此，我们重新设计了接口与语法，调整默认样式和交互，新增主题定制、Agent Skill 与分析标注。报告里提到的增长、回落和异常，都可以在图中标出对应的数据。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=91d95dad&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t6eHCNDCkscsHYxT1mrFuQrZg92paOAzvic8MXKEeuSNrJMjFHFNDvoMRL6MsWIwptMYQTxyjsWq75490aB0tKjhTJzynWt7Z4k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 01全新技术设计，面向 AI

1.0 版本将渲染接口与前端框架解耦。开发者通过统一的创建、渲染和销毁接口，即可在原生 JavaScript、React、Vue 等环境中使用。模型输出图表类型和业务数据，GPT-Vis 负责具体绘制。

应用在容器中创建图表实例，数据变化时调用 `render`，移除内容时销毁实例。接入不同前端框架，主要需要处理容器与生命周期，图表配置可以复用。对话中的可视化回答和报告中的图表，也都按这套方式管理。

输入支持 JSON 和类 Markdown 的 Syntax。JSON 用字段描述图表类型、数据和配置，适合程序调用。Syntax 用缩进组织内容，一张折线图可以这样描述：

```
vis line  
data  
  - time 1月  
    value 84  
  - time 2月  
    value 96
```

流式场景中，应用持续把已收到的 Syntax 传给 GPT-Vis。收到前两个月的数据，就先画出两个点，后续月份的数据传入后再补全趋势。更新时复用已有图表实例，保留前后两次结果之间的过渡。模型还在输出，用户已经可以开始看图，大大减少了白屏时间。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ba61f96&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FlbtM8g9o1t62fu4onIveicRQQFUAfKAQOaiaE5rKbxn39YNu8uMSRWkdz8cLjrQyvmTAjGEKapicKW6Ftibp1jzgpElK9PPicyERgiafEQzLjwTQo%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

## 02视觉与交互升级，定制随心

这次升级，统一调整了图表的配色、字体、坐标轴、留白和标签样式，也逐个检查了默认交互和入场动画。保证 AI 生成的图表不用过多配置，就能好用，数值、系列和坐标标签都看得清楚。

折线图使用共享 Tooltip，同时显示多条曲线在相同 x 轴位置的数值，并用十字辅助线对齐坐标。

面积图采用渐变填色，保留边界曲线，悬停时处理方法和折线图一致。柱形图与条形图调整了柱条宽度、圆角和标签，鼠标移入时用背景高亮提示当前位置；横轴标签密集时，会自动倾斜排列。

环图增加了扇区分隔线，标签显示类别与占比，悬停时放大当前扇区、淡化其他部分。散点图用描边强调鼠标指向的点，其他点保留原来的颜色。漏斗图列出各阶段数值、相邻阶段转化率和整体转化率，悬停后还能查看当前阶段比上一步流失了多少。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=60c689a9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FlbtM8g9o1t5Fgm3ANG7t1ibjY1QHg3NVozomG12KHvCLDHtlDyUwWe46TfqPic7lho7pHHwsBwezGGbhopTHaA9avicuoo2T7hO8vLSR0K6M1U%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

同一份报告里的统计图、关系图、明细表和摘要，可以共用一份主题配置。品牌色、字体、背景和语义色集中设置，坐标轴、表格与摘要有各自的样式配置，也支持单独覆盖某张图。

例如，收入曲线和表头使用品牌蓝，增长指标使用统一的正向语义色；关系图的节点标签太小时，再单独调大字号。下次生成报告可以继续使用这份配置，不用逐张调整。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8dc5bf19&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t7lVErB9XCzkIic7yZuluMFGk1PtMGmoAgj8AbkNhdhicxvXeDYupZS177iaFIDwcBCvYlLSRyT03mibRwx0nw7FGHofJLBjGphYicM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在原有基础主题之外，GPT-Vis 新增了 10 款内置主题：GPT-Vis、Midnight、Paper、Product、Neon Circuit、Terra Print、Mono Signal、Candy Pop、Pop 和 Bauhaus，可以作为你自定义主题的起点。

官网的 Theme Studio 可以编辑和导出主题，可以直接在右侧预览 26 种图表类型在配置主题下的效果，方便调试。你也可以让 Agent 根据品牌规范或参考图片生成主题，导入工作台微调后，再导出到应用中使用。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aeae04f5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t5Qcefib3Fn4N5SD60m6pY62X5lPZ76zR8ezYyyJpBJ0wQWbU6J1yPHhjUuhaIjYbP9I5YYocIbmN4XvJEoqeksX9XiaZ8oQUpBI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 03丰富表达，让分析重点清晰可见

报告中提到一个拐点，或一次超出控制限的测量，最好能直接指出它在图上的位置。以前，这些解释通常写在图外，需要对着正文再找一遍数据。

这次增加了点、路径、区域、连接和文字等原子标注，可以在同一张图里组合使用。点标注指向观测值，路径画出参考线，区域圈定范围；两个位置之间的差异可以用连接标注表示，再配上计算结果或说明文字。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea090d74&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t6JGNnY9Wo1T8WIliaLdicUO8BxF1icIN4oxUWibZeKaLJ3t4oAff6cUggsbhdAOrh5RJhBygCY4lU6FzHDia9tGoeLgHS7b8SS90iaw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这些例子中的概率、模型参数、拟合结果，由应用或 Agent 计算或给定，GPT-Vis 负责绘制。用在业务报告里，可以标出收入目标、圈定促销时段，或者连接活动前后的两个观测值，注明差值或增长率。

同时，GPT-Vis 也内置了一些常见的分析语义，异常值、最大值、最小值、首尾数据点、峰谷、TopN 和阈值强调，有直接可用的配置，不需要指定具体的点，由原始数据计算得到。

标注的颜色与样式也由主题控制。切换主题时，参考线、区间填色、强调点和文字会一起变化。警戒线或业务阈值需要固定颜色时，可以单独指定样式。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6f6993c3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t6yFZctHNRVeVrE7HeiaeEnSRJFk4ZQSjG0fMAcnKCt2ODiabpDZFaukwRibRqGgJwMveufHziaHZJIKD4kDFMNPSjvYhgXxUh0yl8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 04开放接入，融入 Agent 工作流

chart-visualization Skill 包含图表适用场景、数据结构和配置方法。安装后，支持 Skill 的 Agent 可以据此选择图表、生成配置或集成代码，也可以按品牌规范创建主题。

比如，把半年收入数据交给 Agent，要求它“用给定的配色，生成收入趋势图、明细表和分析摘要，标出月度目标与 6 月收入”。它可以选择折线图、Table 和 Summary，生成配置，加入主题与标注。需要嵌入自己的项目时，再让它给出集成代码。

在自己的应用中，可以通过 SDK 管理图表，通过 shadcn/ui 安装组件，或在 Markdown 中嵌入可视化内容。MCP、Dify 等工具也提供调用入口。需要导出图片时，可以使用 SSR 在服务端生成。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5f328ae6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t7nMgVibxiaick8DlqGAhuAuKaYTS2q7z2cOSjpGRL3SDlZJxSSu5ASa0D8vHAlJpvKxb5CvOUDSIPs8ATM9CwNexZBCA7MrsvXBk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

如果任务还需要查询和计算数据，可以将 GPT-Vis 与 AVA 配合使用。AVA 负责查询数据、计算指标，并根据数据特征和分析目标推荐图表；GPT-Vis 接收这些结果，绘制图表、明细表和分析摘要。

例如，用户问“上半年收入发生了什么变化，6 月是否达到目标”，AVA 可以查询各月收入，计算累计值、环比和目标差值，再推荐用趋势图查看月度变化、用明细表保留精确数值。GPT-Vis 根据数据与配置画出收入曲线和表格，在 6 月的位置标出“148 万元”，加上目标线，并在摘要中写明“环比增长 17.5%、超过目标 8 万元”。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bf4d5778&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t79h2nKREZv3f2icfdLichxM0HsVHsecGDKmCcyXwn6iazpozia8Opgs6vytL8fyAMQxpwGgkNgmQic564RyMkrJIqR8FZmwxtrhzaA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

最后，欢迎前往官网亲自体验。如果在实际使用中遇到问题，直接提 Issue 反馈。我们珍视每一个真实场景的痛点，也期待你的参与：提交反馈、贡献想法或者代码，一起把这个项目打磨得更好。

1. <https://gpt-vis.antv.vision/>

2. <https://github.com/antvis/GPT-Vis>

[阅读原文](https://github.com/antvis/GPT-Vis)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=186252cf&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3NTU4OTc3OA%3D%3D%26mid%3D2247501710%26idx%3D1%26sn%3D8f839774233e7e8dd70ee9d173a161cf)
