---
title: "7招让Vibe Coding摆脱AI味！海外1.3万人收藏的UI避坑清单"
source: "Clip设计夹"
category: "人工智能"
score: 71
published: "2026-11-02T09:03:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI5Nzc3MzkyNw==&mid=2247497486&idx=1&sn=9d436eb9e552c68b22fb80f6eefcf085"
tags: ["Vibe Coding", "UI设计", "线框图"]
---

# 7招让Vibe Coding摆脱AI味！海外1.3万人收藏的UI避坑清单

整理7条Vibe Coding生成UI的实用技巧，包括先用线框图、按组件喂设计截图等。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI5Nzc3MzkyNw==&mid=2247497486&idx=1&sn=9d436eb9e552c68b22fb80f6eefcf085)

## 内容

原创 赵壹 2026-11-02 09:03 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aefe0387&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F5NBvdAibibnFSBUSxiaDXNwQZcTQoAvnyFqZ8gaSQGAbBWXR7fJK7ekDWDD2v2ibQ7ILWlKdyCM4BhkRxClFVTzP9tMTkD2wVGef1ohuBQlW8CU%2F0%3Fwx_fmt%3Djpeg)

✅ AI擅长临摹，但不擅长想象

👋Hello，这里是Clip设计夹，今天分享的是「Vibe Coding设计技巧」。

如果你做过Vibe Coding，应该都有过这样的经历——AI制作UI界面，生成出来的效果图大概率一眼就能被认出来"这是AI做的"。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=541edf0a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2F5NBvdAibibnFQJsVeN4qOEPuROfhn0H6z03OEyYK1T891KxsJbok1aVTQECvboyxxbTUC4V4fwCwom9p7DEkvBkDL6sZV0SLydhsejuultaicQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

这些效果图自带蓝色渐变、Inter字体、线性图标、清一色的圆角卡片，怎么看都觉得千篇一律，毫无个性。

下面结合原帖的要点以及我自己使用AI的一些实操经验，讲讲如何Vibe Coding出具有设计感的UI界面～

### **01在下指令之前，先画一张线框图**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=03f73119&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5NBvdAibibnFQJW7mcDcSFwruLojeocVlHckYia8Dg7dSecoZU23ScgKibAzZYx3DYX2dQGAOiaHuwgiaeCaNIwMsghia0QmAtWhmvMjggBF9784oI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

先用白板工具Excalidraw大致摆几个方块和按钮，截个图丢给AI，附一句"按这个结构来"。

光是这一步，输出的准确度就会天差地别。

如果你只用文字说"帮我做个登录表单"，AI会自己凭空想象布局，每次出来的排布都不太一样：

```
Logo放左边还是右边？第三方登录按钮是在表单上方还是下方？
```

使用纯文字提示，AI只能靠"想象"去填满所有空缺，于是交出来的东西就会跟你的想法对不上。但只要给AI一张图，它就能从"想象"切换到"临摹"模式，准确度高出一个量级。

具体怎么做：

* 打开Excalidraw，只用方块和线条把页面结构画出来

* 截图，丢给AI

* 补一句指令："按这张线框图实现UI组件"

02 把喜欢的设计截图喂给AI

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e765d861&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5NBvdAibibnFSPrsmAFFQSIVDBPKrJQkAB3CguicUKOvzA88Tcx6gADnDkxaCInlaqSM3VDR7fzvdmc5CtcXIvYMv5L7TYpia5TDo5qqwzGSOkU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在Dribbble或Pin上看到"就是这个感觉"的UI，截下来跟一句"照这个风格做"一起丢过去。

这里的关键点是：**按组件给，不要整页给。**

导航栏、价格卡片、首屏轮播区、页脚——各自单独截一张图。整页一股脑丢过去，信息量太大，AI 会混乱。用"导航栏照这个风格""价格卡片照这个布局"这样分部件指定，精度才出得来。

我用Claude Code写前端时也是这么干的：直接把Figma的设计稿或截图丢过去。只给文字提示的话，例如"做得好看点"这句话每次的解读都会飘；而一张截图就能一次把意图说清楚。

03 用情绪板指定颜色

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=28ca0830&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5NBvdAibibnFSUZJDjTBPvT1W6GFXricabsjmWPq1siabKZcPyW1G00lbtdhNdWJ1giakOu3SR8iaicVFl9AWALDrzy5lyPyh45B4EubnQtkhzDH9M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

你就算在提示词中写明了要"现代一点、温暖一点"，AI每次还是会生成同一个蓝色系。

这不是AI的错，问题出在"温暖"这个词的定义太模糊。是偏橘的暖？偏米色的暖？还是陶土色系的暖？人与人之间的理解都会跑偏，更何况指望AI准确接呢。

咱们可以换个做法：做一张情绪板图片，跟一句"参考这套配色"一起发给AI。

做法很简单：

1. 收集3〜5个你喜欢的配色网站或设计
2. 做一张图，把色板(带上HEX色值)集中排在一起
3. 一句提示词"按这套配色做UI"

## 04 写代码前先定义好设计系统

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b78fbf24&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5NBvdAibibnFTDPUHZibXR5cO0B45oxzAaEBGc8HoicgP2zboKesM4NGVTpIowv5v2PxYmZGAo4kgv7jO5iaMIwdpg3YyrpWzA1pWvavW9Q75XdY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

先把品牌色、字体、间距规则定下来发给AI，然后再开始写代码。

Vibe Coding做出来的应用看着东拼西凑，大半原因就在这。A页面和B页面的颜色、字体会有些微妙的差异，例如每个页面的按钮间距各不相同；卡片的圆角一会8px一会12px。

这是因为每做一个页面，AI都会重新解构一遍"好看"，整体感就这么散掉了。

我的做法是把Design Tokens写进CLAUDE.md：

只要定义一次，AI就会在所有页面上套用一致的视觉样式。反过来，如果不做这一步，无论你把单个页面做得多漂亮，整体看还是分散的。

## 05 使用设计Skill

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=16cec34f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5NBvdAibibnFQPFhelVdZtfNUo3MsxTJebIRoQZSzjaE2Lxich1Kl3tbMjDnJTDl26ibRAicoAqwvibtqKHTboHDTH937eDCZM359YsnlnrXHibEyE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

现在有很多供AI使用的设计Skill，这些Skill包括了完整的风格、配色、字体等设计规范，可以很大程度避免生成"AI味"的设计效果。

我自己也在做类似的事——在DESIGN.md里明明白白写一份"禁止清单"：

* 禁止AI渐变（就是蓝→紫那种）

* 禁止Inter字体

* 禁止只用Lucide图标

* 禁止直接沿用默认样式

提示“禁止做什么"，和提示"需要做什么"同样重要。AI在没有指令的时候就会退回到默认值。只有把默认值明确禁掉，它才会开始给你"非默认"的东西。

## 06 截图作为主要沟通方式

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=61e73f61&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F5NBvdAibibnFRhuZ51b0YVm2V8gBPWyR9LNibpqiaBiaHiaTAiaibCp4BKTtMchbFzQWubicEDoLJU9XxxlibRKZLXNJuARKicd7Wm9gple8h12rwmqQO4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

别用文字写"做得好看点"。我们可以把截图发给AI，让它知道好看具体代表什么意思。

**AI擅长临摹，但不擅长想象。**例如，不要说"这里的留白再多一点"，而是在截图上画个红圈，写"这里改成 24px"；不要说"按钮再圆一点"，而是写"圆角改成 4px"。

**具体数值+可视化的指示。这**个组合最能拉高AI的输出精度。

我自己用AI开发时，会直接截浏览器窗口的图贴过去，一句"把红圈这部分改掉"就能表明修改要求，比用文字描述修改要求要快得多。

07 替换字体和图标

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=be327fd5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F5NBvdAibibnFTB8gSicv4RCrtuXIr0ECo5nTcrk6HF2PyyrXKYibWkibmMv8jBZqpSR1MgojE4HmJJyULh9QSEeOKJ8ibt4f0X28TfpBicyoKlGfDI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

AI生成的界面默认使用的是Inter字体+Lucide图标，每个项目都是同一套组合。凭这一点，AI做的图就很容易被识别出来。

这大概也是常使用AI的朋友最能共鸣的一个问题，把10个Vibe Coding项目摆在一起，8个都是Inter字体+Lucide图标。

解决办法也很简单：

**字体**：去Google Fonts另选一套，或者用思源字体、或者自己熟悉的字体。

**图标：**换成Lucide以外的图标库👇

* **Phosphor—6种图标粗细（Thin〜Duotone），表现力强**
* **Tabler—6000多个免费开源SVG图标，形状简洁很清爽**
* **Heroicons—Tailwind官方图标，简洁好用**

### 最后

*这*7条技巧的共同点，可以汇成一句话：**别让AI想象，让它临摹。**

* 线框图、截图、情绪板 → 用视觉传递意图

* 设计Skill、禁止提示词 → 用规则把AI框住

* 改字体、改图标 → 让AI从默认值里跳出来

你投喂给AI的内容质量提上去了，输出的效果图质量自然也会跟着上去。

慢慢来比较快，如觉得有帮助，

请点个赞&推荐，分享给更多的朋友，谢谢！

---

📚我的设计书《**AIGC互联网产品设计实践》限时折扣，对AIGC设计感兴趣的小伙伴可多多留意**

由于微信系统改版，关注后请点击右上角，选择“设为星标”，以获得最及时的文章更新。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=73ad1745&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI5Nzc3MzkyNw%3D%3D%26mid%3D2247497486%26idx%3D1%26sn%3D9d436eb9e552c68b22fb80f6eefcf085)
