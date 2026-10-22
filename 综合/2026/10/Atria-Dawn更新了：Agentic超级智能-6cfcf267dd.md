---
title: "Atria Dawn更新了：Agentic超级智能"
source: "PaperAgent"
category: "综合"
score: 80
published: "2026-10-22T12:02:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512907&idx=2&sn=8137003a367c6aee0def2772fe47d6c2"
tags: ["Atria Dawn", "书生·星河", "PPT动画"]
---

# Atria Dawn更新了：Agentic超级智能

上海AI Lab发布书生·星河Atria Dawn正式版，新增可编辑PPT动画、学术海报与蛋白质结构预测等案例。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk0MTYzMzMxMA==&mid=2247512907&idx=2&sn=8137003a367c6aee0def2772fe47d6c2)

## 内容

PaperAgent 2026-10-22 12:02 湖北

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5d52750a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwC3du9a0ttNv9rYMffB54TVRAWxCGdFj1UQIapTL9omXib43e9BITYXnt4ibDBMWHtmy2jKoUDXKYFjjI5GyKUQnNd2WZB4xNib4c%2F0%3Fwx_fmt%3Djpeg)

上海 AI Lab 发布书生·星河（Atria Dawn）正式版，很能打：天气模型训练、MiniOS，这次又增加了 CAD、PPT、蛋白质结构预测和数据分析等案例。

![https://arxiv.org/pdf/2609.15818](https://wechat2rss.bestblogs.dev/img-proxy/?k=ab744b7c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5gibgibpTuuwCv1mFCoBuCcM931WicAIOFW2dvibuicne0ViclxsM1cpl3wAVSDhP5QxSPOYLjcvzHwTL6mvHbQtIyvYLAb5VNwX12CIibU0kLRI9s%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

<https://arxiv.org/pdf/2609.15818>

先看一个不错的案例：PowerPoint 动画。几百个粒子组成的画面，最后交付的是一份 PPT，里面的形状和字幕都能继续编辑。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=07e821f2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F5gibgibpTuuwDQzZ4xjuRpBYqxULAYUYibpJFuA9xGhBgqHqrdGLnSqxReVjtML0zicCjFBsT6NN9A8aRt88vqAiaribyWdpHpsShicp9z8lM6ic4Zc%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

## PPT 做完之后，还能打开接着改

这次的动画 Demo 从叙事大纲出发，由 Atria Dawn 安排分镜、镜头运动和视觉风格，再用 PowerPoint 原生功能编排。

约 440 个粒子经历信号、波形、频谱、蓝图、打印、崩解与重组，最后组成 Atria 标志。整段动画通过“平滑切换”串起了 29 页画面。

我更在意的是文件里面保留了什么。

按照演示说明，每一个粒子、每一行字幕，都是可以继续编辑的原生形状和文本。拿到 PPT 后，可以改字、调整元素，也可以把其中的页面拿出来重新编排。

这对经常需要交付源文件的人来说，很有吸引力。实际工作里，第一版出来之后，总会遇到修改意见。能够直接在原文件上接着做，后续沟通会方便不少。

另一个 PPT 案例是学术海报。

上传论文，提出“生成一张可编辑的 A1 竖版 ICLR 学术海报”，模型需要提炼内容、组织图表与公式，再安排版面。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=93f7b178&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5gibgibpTuuwAhTOTwrV3EtEETLvWiajsY5FM2DdKVfDTUxT3kcDiaZgiaVER5IZnfL51CSwk0yORe26a1ZCurjUJoBsHWicaiaDk44eJJVKlNibjOo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

对于有论文汇报、学术展示需求的人，这个方向值得试试。尤其是已经有材料、但还需要花时间整理信息层级和排版的时候。

## 科研任务和跑分，也简单说一下

这次还有一个蛋白质结构预测模型优化的 Demo。

在禁用网络搜索的条件下，Atria Dawn 基于 OpenFold 框架做对照实验和迭代优化。OpenFold 采用了 AlphaFold 2 的核心架构。

任务使用约 1.9 万条蛋白质链、两张 GPU，完成 3,000 步主训练，微调参数超过 8,000 万。

团队给出的结果是：在候选阶段的同批开发验证中，优化配置相较基础微调配置，局部结构一致性提升约 2.7%。

这个案例涉及输入特征适配、训练策略和几何约束等环节，可以用来观察它如何组织一轮科学计算实验。

办公方向还有一个多文件分析任务：把五份业务文件放在一起，完成六类电脑数码商品的跨表对账、利润核算和异常识别，再用图表展示经营情况。

至于评测，官方重点展示的 8 项基准相比预览版都有提升。其中，AutomationBench、SkillsBench 和 WideSearch 在这组对比中排名第一，成绩分别为 54.7、67.8 和 84.6。

JobBench 的变化也比较明显，从 50.3 提高到 57.5，排名从第六升到第三。

这些结果提供了一个参考。对具体使用者来说，还是可以从自己熟悉的任务入手，看看它在哪些环节能帮上忙。

我会想先试一份已有内容、但需要重新组织和排版的 PPT：把修改要求一次说清楚，看看第一版交付之后，再提几轮意见，它能不能把文件顺着改下去。

这种任务不算宏大，但很贴近日常。能把它做顺，使用价值就很直接。

感兴趣的朋友可以从下面几个入口看看。社区作品也值得翻一翻，说不定能找到一个自己想做的东西。

## 社区里的几个用法，也挺有意思

除了团队展示的任务，这次网站里还有四个社区作品。

其中，我比较感兴趣的是泡泡做的「地球的四亿年」。

它把全球板块重建数据做成了一张可以操作的时间地图。沿时间轴移动，可以观察距今四亿年至今的陆地变化；点击泛大陆形成、裂解和大洋打开等事件，还能把地图变化与地质故事对应起来。

地球演变的时间尺度很难凭文字想象，放到同一张地图和时间轴上，理解起来就直观多了。

扎西德勒做的「寻迹」则是另一个方向：把通史知识库做成纸墨风格的阅读空间。

可以沿编年长卷浏览历史，在“万卷星图”里看人物与事件的联系，也可以向 AI 史官提问、收藏内容。

这两个作品都从比较具体的兴趣出发：一个想看清大陆怎么变化，一个想换种方式读历史。成品也比较容易让人联想到自己的需求。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=5a3d71f9&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk0MTYzMzMxMA%3D%3D%26mid%3D2247512907%26idx%3D2%26sn%3D8137003a367c6aee0def2772fe47d6c2)
