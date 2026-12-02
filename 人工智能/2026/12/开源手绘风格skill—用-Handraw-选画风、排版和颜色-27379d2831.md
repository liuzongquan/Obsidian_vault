---
title: "开源手绘风格skill—用 Handraw 选画风、排版和颜色"
source: "山行AI"
category: "人工智能"
score: 68
published: "2026-12-02T11:41:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247491344&idx=1&sn=c40563fc6ab44d9bf84029df8c529be5"
tags: ["Handraw", "生图Skill", "提示词库"]
---

# 开源手绘风格skill—用 Handraw 选画风、排版和颜色

开源Handraw提示词库，含372种风格、170种版式与36种主题色，供AI助手生成手绘风配图。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247491344&idx=1&sn=c40563fc6ab44d9bf84029df8c529be5)

## 内容

山行AI 2026-12-02 11:41 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8acd4ec9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FWHl70lu0cr4g6UTsKXALoc0IPmD03QOclwOs7QXYa8WmfvDxXgibnFonPKtZeR5byy6G5M0K7nlb4QNUGFFl9xStfrYf5AvnzndpBe6DaTVs%2F0%3Fwx_fmt%3Djpeg)

一张秋分海报，左上是两枚墨色大字，右上垂着一枝柿子。往下看，穿橙衣的人坐在桌旁，背后是淡墨山水。画面里的橙色很省，几颗果子和一件衣服，就把视线从树梢带到了人物身上。

![秋分节气海报，项目作者 yang0 提供的生成样例。](https://wechat2rss.bestblogs.dev/img-proxy/?k=1a2ac9b4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FWHl70lu0cr6eQvCicHY1ctMBgGvfjCxK4vEHcibjxOupnib0h2qiaaMC1Zm0w3mSH4Z66LcWX6RicG2OVGJTJiaqka06OvauwMdXHOYmbuEEmtOSk%2F640%3Ffrom%3Dappmsg)

秋分节气海报，项目作者 yang0 提供的生成样例。

作者公开了这张图的提示词。里面写着毛笔线条可以断开，人物靠姿态传情，题字放进留白，配色用柿子橙作主色、普鲁士蓝作点缀。这些要求比一句“画得有秋意”更容易复用。yang0 把这类画法整理成 Handraw，一套给 AI 助手用的生图提示词库。想给另一篇文章配图，你可以从图鉴里挑画法，换掉主题，拿到中英文两份提示词。

### 一张图，先定三件事

风格编号管笔触和质感。秋分海报的示例标的是 FE-053。在 1.9.13 版风格表里搜“当代人文水墨漫画”，对应的是 FE-061，条目写到了微暖纸面、大面积留白和时粗时细的墨线。同一版里的 FE-053 对应“广式早茶国潮”。照着样图选画风时，可以带上风格名一起核对。

![风格图鉴中的前 16 张小样。留意同一页里轮廓线的粗细和留白。](https://wechat2rss.bestblogs.dev/img-proxy/?k=551b7e71&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FWHl70lu0cr40DXpiazXxRzbrXzibsNiaqgNk38ibXfDibT4iacI2TibPBmsPZqReZQ5CZlMWKXfIc6yicVxUicjIyCatNjnxUnUDceDwxiarBFSxcxPIU%2F640%3Ffrom%3Dappmsg)

风格图鉴中的前 16 张小样。留意同一页里轮廓线的粗细和留白。

版式编号管文字和主体放在哪儿。比如 SC-001 就是“上文下图社媒卡”，适合上半页放一句话，下半页留给插画。颜色也有单独的编号。上面那张海报用的是 C-26 柿子橙和 C-03 普鲁士蓝。下图是蓝色系的几张色卡，从中挑一张，还能取到它的中英文用色说明。

![单色图鉴中的蓝色系样例。](https://wechat2rss.bestblogs.dev/img-proxy/?k=476286d9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FWHl70lu0cr7O3cIxAiaZXUS7OPSzkInnibABXHeR4H56beb0zPAv0BncSSGkribMXuOOtP3mxHtIdyFYohOLmiadowfic67viaoUAiac618G0BWPBk%2F640%3Ffrom%3Dappmsg)

单色图鉴中的蓝色系样例。

按项目 1.9.13 版的数据文件计，库里有 372 种风格、170 种版式和 36 种主题色。本地画廊可以离线查看。第一次用也可以只给主题，让助手推荐画风和颜色，读完推荐理由再选。

### 怎么把编号用起来

可以把项目链接交给 Codex，请它安装这套 Skill。安装好以后，试试下面这条指令。这里借用秋分海报的画风和配色，另选一张社媒卡的版式，让标题有明确的位置。

给书店做一张秋分活动卡。用图文模式，标题写“秋分读书会”。画风选 FE-061 当代人文水墨漫画，版式选 SC-001 上文下图。主色用 C-26 柿子橙，点缀用 C-03 普鲁士蓝。请给我中英文生图提示词。

默认的纯图模式适合给已有标题的文章配插画。切到图文模式，就可以指定画面上要出现的原话。看下面这张演示图，小鸭低头望着一团乱线，手写字落在脚下。文字和插画共用一张纸，单看其中一半，意思都少了一点。

![项目的图文模式示例，手写字与插画一起构图。](https://wechat2rss.bestblogs.dev/img-proxy/?k=aeb55ca8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FWHl70lu0cr6KFT72aGOg8aqeKPlv1QibJwMQ0zibgM1aWsslX0UazjErTYAF3iauf5fqUdOGXPRHicjI7K8pmL9HPst0mgXIAbiasiamj04QN5mxU%2F640%3Ffrom%3Dappmsg)

项目的图文模式示例，手写字与插画一起构图。

提示词可以复制到你常用的生图工具。要让助手直接出图，客户端得有相应的生成工具和模型权限。项目为 GPT Image 2 配了专门的风格匹配规则，会先尝试风格名称或笔触特征，必要时再用参考图。换用其他模型时，可以带上图鉴中的参考图，观察实际出图效果。

### 一句话、一组数据、一段故事，各用什么版式？

170 种版式分五类。做观点卡或活动预告，可以从 24 种社媒卡里挑。下面这页有的让标题占半张纸，有的把一句话嵌在插画旁边。同一段短文，先决定想让人读字还是先看图，版式就好挑多了。

![社媒卡版式画廊。](https://wechat2rss.bestblogs.dev/img-proxy/?k=e6df00ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FWHl70lu0cr4GpJKb6waXibXHEY5ciaVxFLfZR5Hk17gobevANPXDpS8u4tm0gRABmMQt7ORIQl4fcaa4ia9qONWdBefCF9bPKDuyzDwpQlb850%2F640%3Ffrom%3Dappmsg)

社媒卡版式画廊。

手里有几组数据，或一件事得分步说明，可以看 38 种信息图。介绍一种食材，用中心主图加周围标注，读者可以对着图找部位。讲手冲咖啡的水粉比和注水顺序，则可以按时间往下排。

![信息图版式画廊。](https://wechat2rss.bestblogs.dev/img-proxy/?k=69363111&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FWHl70lu0cr5M6Ar0QAGdoqCys85K4GZgaNpT7jMwqasGDeZ8YicWicFjDmxgXl4YWicAwCVqN2lunFxvD7aicNz6MBlZJ2tBDxKxj0OIw9R5MNg%2F640%3Ffrom%3Dappmsg)

信息图版式画廊。

讲故事有 71 种漫画分镜可选，既有规则四格，也有用一幅大画面突出转折的构图。其余两类用途很具体，13 种 IP 设计版式给角色定形象，24 种电商版式用来展示商品全貌、材质和局部细节。

![漫画分镜画廊，可以比较格子的大小和阅读顺序。](https://wechat2rss.bestblogs.dev/img-proxy/?k=bdcfc636&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FWHl70lu0cr5Idg5vhAibbawbUkibpU5rzaibCfwzfG0mKaibattFTfVgm87e0icibGSpwKyPZEXkSV7WSIbgdKGKlePCJibZibfFPibdiaKYFowoEWr3o%2F640%3Ffrom%3Dappmsg)

漫画分镜画廊，可以比较格子的大小和阅读顺序。

### 一篇长文怎么配图

把 Markdown 稿件交给 Handraw，可以先拿到一份插图计划。它会挑出 2 至 5 个适合放图的位置，给每处写提示词，沿用同一套画风和色调，默认插图比例为 4∶3。自己出图时，把图片插入相应段落就行。客户端支持生图的话，也可以让助手批量生成，再替你把图片插入相应段落。做封面时，输入可以换成文章全文或视频字幕。做摄影企划时，则可以让它先给三套方案，各附一份八宫格样片提示词。

给自家书店做下一场活动，只要沿用同一套墨线和颜色，再换标题、日期和画面主体，就有了第二张卡片的起稿。要复用项目或做二次开发，作者的许可要求保留 yang0 的署名和仓库链接。本文样图均来自该项目。项目与图鉴[1] · 许可原文[2]

### 参考链接

[1] 项目与图鉴　<https://github.com/yang0/handraw-style>

[2] 许可原文　<https://github.com/yang0/handraw-style/blob/12f4e489b4e4d425c62d601921e815b9d0f45b23/LICENSE>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=ceac9065&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2NzkxNDY0Ng%3D%3D%26mid%3D2247491344%26idx%3D1%26sn%3Dc40563fc6ab44d9bf84029df8c529be5)
