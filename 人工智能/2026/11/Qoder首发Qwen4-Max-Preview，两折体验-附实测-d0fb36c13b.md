---
title: "Qoder首发Qwen4-Max-Preview，两折体验 | 附实测"
source: "沃垠AI"
category: "人工智能"
score: 75
published: "2026-11-12T20:07:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIwMTU5OTQ1Nw==&mid=2653730588&idx=1&sn=8e4551443d25d27a72e4b608008c5cfe"
tags: ["Qwen4-Max-Preview", "Qoder", "实测"]
---

# Qoder首发Qwen4-Max-Preview，两折体验 | 附实测

作者在Qoder上以二折价格实测Qwen4-Max-Preview，测试其流体重力与代码生成能力。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIwMTU5OTQ1Nw==&mid=2653730588&idx=1&sn=8e4551443d25d27a72e4b608008c5cfe)

## 内容

原创 冷逸 2026-11-12 20:07 四川

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=73c20ce6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FH9yPeQXaIQiaoiaVKTJL5RXHVyLKZ6bicLWmY03xMiaS2eW6wzK1pkhE7N7wEd6leL6XEcibPfdXuq3VHjj8gSr8wGziavwT5dC3GwMr1iaPMLBxgk%2F0%3Fwx_fmt%3Djpeg)

跑了4个顶级Case

大家好，我是冷逸。

这周，真是爆炸性的一周。双十一各家Token打骨折价，新模型也接踵而至。Fable 5.2、Qwen4-Max-Preview来了，GPT-6.2 Astra/Sol、Gemini Kryptom也正在来的路上。

刚刚我在Qoder里，看到Qwen4-Max-Preview已经上线了，而且还打二折。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bbd0a8b3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQia5pQupAF47SOvMoEl4mDSfWkjcBn36vIVhtxvttTNpSxMLYKWFar7nW8fjYMO5ancUYZSLbvAgreNoxicdZKT9jM83wkwLiaBJU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

测起来，这就测起来。

根据公开整理的信息，这个模型的能力有：1M上下文，原生多模态，内置web\_search、web\_extractor和code\_interpreter，思考深度可调节。知识理解更深，世界感知更立体，Coding和Agentic能力都有进化。

前几天，Qoder上有只鸭子（Qoduck）爆火，原来真身正是Qwen4-Max-Preview。哈哈，国产模型都太好玩了，MiniMax放了只兔子，阿里养了只鸭子。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cef2ebf5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FH9yPeQXaIQia5lOHMVRlABvtflkXZn0TGlxf9Gz7OwnrGIK2EaVc90C5bibAjFd7c8y0gicYw2CAxOYO3e5qD4gGia5zrT7nfS2BNQQibMLBm6DM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我也第一时间在Qoder里进行了实测，第一眼看到这个流体效果，真被惊到了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6f135ec6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FH9yPeQXaIQiafhQ4eHlAU4casULwy0Q1S3YMwV3BETHvMeBqMubQSJdZ70t2QsuAx8K4icsJqImWn2vlQduZ74kiaW9HlkHPF1QS0hXAHGibo5k%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

做过游戏的朋友都知道，水体是最难做的，因为它很不线性。要模拟出逼真的波浪、飞溅和水花，需要计算大量的粒子或网格的相互作用。

一般是将水拆成无数个粒子，每个粒子只和附近邻居相互作用，通过维持密度恒定来模拟流体的运动轨迹。除了基本的反射、折射、菲涅尔效应这些，还要有泡沫、浪花、焦散等附加效果，这里面的计算量实在太大了。

所以，游戏里一般都是用“动画水”，预先设计好贴图和特效，玩家一交互就触发动画，很少用“物理水”，用成千上万的粒子或网格来计算水的运动。

给大家看个演示图，你就明白了。

水面的反射、折射、散射与焦散四项光学成本，六档性能开销对比，以及 1993 年至今的水体渲染演进史。实时渲染 · 图形学科普难度 ★★★★☆游戏里的水为什么这么难做？它得同时假装是镜子、是玻璃、是果冻，还要被你踩出涟漪。01一束光，四份账单光线打到水面，引擎要分别处理这四件事法线摄像机1234空气水1反射 · 菲涅尔视角越平，越像镜子2折射 · 斯涅尔水下画面要重算一遍3散射 · 次表面深水吃掉红光只剩蓝绿4焦散 · Caustics水底晃动的光斑，最贵02谁在偷走你的帧数同一帧里，各项水体效果的相对开销（越长越贵）实时光追反射 / 折射95每像素多条光线交互流体 FLIP / SPH82每帧解算速度场平面反射摄像机58场景多渲染一遍屏幕空间反射 SSR34屏幕外的信息缺失焦散投影 Caustics26预烘焙可大幅降本法线贴图 + UV 滚动8最便宜的假水0255075100\* 量级示意，随场景与实现浮动03三十年，水面进化史从两张来回平移的贴图，到能被船搅动的流体1993贴图滚动两张纹理来回挪2004法线 + 菲涅尔像素着色器时代2007Gerstner 波孤岛危机的海面2013FFT 频谱海真实感分水岭2018实时光线追踪反射终于对了2020s流体耦合船和角色搅动水一句话总结水不是一种材质，而是光学、流体与交互的联合演出。所以它常常是画面里最后一个被优化、第一个被砍掉的效果。沃垠AI · 冷逸by Qwen-4-preview

而这个任务，Qwen4-Max-Preview仅通过Three.js+着色器就完成了整个开发。最终出来的效果，光影变化和物理交互非常逼真，看起来就像真的一样。

完整的提示词我放在这里了，欢迎大家复现。

```
创建一个雨后深夜街头的水洼，从略微倾斜的俯视角观看，水面可以踩。  
  
  
【必须有】  
- 沥青颗粒质感、不规则的水洼边缘、几片落叶和一颗露出水面的小石子。  
- 水面倒映街边霓虹（粉、青、橙）、红绿灯和楼宇灯窗；倒影随微波轻晃，比实物略暗略糊。  
- 点击或划过水面激起涟漪：扩散、在洼边反射叠加，把霓虹倒影撕碎又慢慢复原；落叶被推开、打转。  
- 雨还在零星下：随机雨点各自激起小涟漪和一圈可见的水花冠。  
- 偶尔一辆车从画面外驶过，车灯的光带扫过水面，倒影里滑过两道亮光；红绿灯变色时整个水洼的色调跟着变。  
【氛围建议】  
 蓝紫色的雨夜，暖黄路灯与少量红色霓虹倒影。  
  
  
 【规则】  
- 在普通电脑上以 60 fps 为性能目标，并在 390 px 宽的手机屏幕上保持流畅。根据设备性能调整渲染分辨率、几何细节和粒子数量。  
- 不出现任何UI：不要标题、按钮、菜单、说明文字、计分、控制面板或调试信息。整个画面就是场景本身。  
- 同时支持鼠标和触摸。点击、轻触、按住和拖动应直接作用于场景中的对应位置，而不是触发与位置无关的全屏动画。避免触摸操作引起页面滚动。  
- 优先做好核心材质、运动与交互反馈，再添加装饰细节。物体对扰动的反应必须有连续过程，不能只是瞬间位移或播放固定动画。  
- 场景在无人操作时也要自然地缓慢变化。用户造成的扰动应逐步衰减，避免无限积累粒子、波纹或其他对象。  
- 光照、时间、视觉风格和实现技术可以自行决定，但必须保持统一。需要表现反射、折射、阴影或局部发光时，让它们与场景运动保持一致。  
  
  
【交付】  
将结果写入当前工作目录的 index.html，交付一个可以直接运行的 HTML 文件。  
如果使用任何库，必须通过 import map 加载来自 CDN 的版本固定模块，例如：https://unpkg.com/three@0.169.0/build/three.module.js  
所有自定义 CSS 和 JavaScript 都保留在 HTML 内部。无需构建步骤，不使用本地资源文件，不使用外部模型或纹理；所有几何、材质、纹理和效果都通过代码生成。  
  
  
【分步骤构建文件】  
先创建 HTML 骨架和样式，再通过多次独立工具调用，逐步追加 JavaScript、场景初始化、材质或着色器，以及交互逻辑。不要在单次工具调用中输出整个文件。
```

也给大家录了个视频，可以看下完整的效果。

从开发到测试，整个项目在Qoder里历经了64轮模型迭代，用时41分钟，这速度不算慢。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=552da99e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQiaFLYbfZSZeHlXo3HniaWbCthIicrbvibOobDt06PkE5S3icgCvr4uxNibIb54R99s1TDkwNPIbX5rJJrE5xZUT6whzqp0OGsjRTsYc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我要求的沥青/油渍路面+散落的树叶和石子，它都设计进来了；零星雨点随机落下，也都会泛起涟漪；粉/青/橙霓虹字、楼宇灯窗全都倒映水中，并且会随着车辆路过而发生变化。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f02974dc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FH9yPeQXaIQg1JeChyuDcID1cKLYstJfkhmJ8cyphMHAEI2ItFDPeKmpV0tG3XM93sc5PedQq5IeiajbeyP5gdmX9JNibur1hOmYibjqhCHIXIQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg)

性能方面，电脑和手机端均远超 60 fps，两分钟长跑无bug，雨点连击20+测试都很稳定。

其实前面“游戏里的水难做”这个演示图，它也是Qwen4-Max-Preview跑的。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf2845ba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQh83dVc4SVrI9Q6r5mKaElxSXVlLY4NeyyiaQQ2ziaS0hfG8xuWwSzwgcMh3WEE8Ke8YPw8ic6YHT25LawzkHmKmLjhHc64vf7c9M%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

本质是模型做了一个SVG，直接复制就能放进公众号里，我给大家演示一下。

它给我做了好几版。Qwen4-Max-Preview这前端能力确实没得说，相比上代模型有大进步。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f85dfd57&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQhC9vmuJdvqzLDYkjSx6CZEgUp9PuianlYAbc4clcT5Qy6EocX2M0xNuCaicHxAFXRMxN69aG9WalV8CEIpAhyyhP7JQzVueiakys%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

完整的提示词模板，我放在下方了，你复制就能用。

```
# 目标  
单 HTML 文件承载一张 2:3 SVG 科普图：{{主题：根据 xx 内容提取}}。页面大幅展示，带实时调节面板、复制、下载；零外链，动画保留；SVG可供用户一键复制、粘贴进公众号，确保复制出去的与屏幕上看到的完全一致。  
  
  
# 公众号验收线  
- 粘进公众号编辑器点保存后效果不掉：成品 id、defs、渐变、filter、clipPath、mask、pattern、url(#…) 计数全为 0，一律展开成纯几何。  
- 观感不降级：渐变、光晕、暗角、噪点、斜纹、渐变标题都在，无色阶台阶、无接缝。  
- 富文本复制走 ClipboardItem（text/html + text/plain）；外层 section 限宽 677px、font-size:0、带底色；SVG 用 width="100%" + viewBox，不写 height。  
- 走公众号的复制永远输出烘焙版，与预览开关无关。
```

然后，我还跑了一个case，也挺有意思的。

它的Prompt如下。

```
制作一个桌面立体模型：荒野公路旁的一座加油站，深夜大雨。  
  
  
【必须具备】  
- 一个方形底座，边缘像博物馆模型那样做剖切处理，在侧面以横截面展示沥青层、路基和埋设的管道。  
- 加油站雨棚及其便利店。雨棚下的灯管闪烁并投下冷白光，照亮湿滑地面上的倒影；便利店窗户透出暖光，里面隐约有人影。室外是漆黑、潮湿、反光的。  
- 暴雨、地面积水与水花、雨棚边缘形成的雨帘、远处公路上的车灯光晕，以及偶尔的闪电短暂照亮整个场景。  
- 一辆小轿车停在油泵旁，雨刷在动，车灯亮着。  
- 拖动以旋转，滚动或双指捏合以缩放；立体模型始终不会离开画面。没有其他 UI。  
  
  
【规则】  
- 在笔记本电脑上达到 60 fps，并且在手机 390 px 宽度下仍然流畅。保持低 draw call（实例化、合并几何体），并限制像素比。  
- 不要用绘制的背景来伪造 3D。  
- 艺术风格（写实、低多边形、风格化）和配色由你决定。它应该看起来像一件你会想摆在架子上的东西。  
- 将结果写入当前工作目录下的 index.html：一个可直接运行的单 HTML 文件。你使用的任何库都必须是来自 CDN 的版本固定模块（例如 https://unpkg.com/three@0.169.0/build/three.module.js），通过 import map 加载；你自己的所有 CSS 和 JS 都保持内联。没有构建步骤，没有本地资源文件，没有外部模型或纹理：一切都在代码中构建。  
  
  
逐步构建文件：先创建 HTML 骨架和样式，然后在多次单独的工具调用中追加 JavaScript、3D 场景设置、着色器和交互。绝不要试图在单次工具调用中输出整个文件。
```

完整效果。

这个微缩版加油站的难度要比上面两个都大，它是一个视觉创作 × 图形编程 × 工程交付的综合测试，考验模型能不能同时做到“好看、正确、流畅”。

它不是单纯的测Coding，也不是单纯测审美，而是同时考验模型在复杂约束下的三维场景设计与工程交付能力。

最终，在一个HTML内设计完成了一座能旋转、能缩放、有连续天气效果的3D微缩加油站。性能方面，基本都在160 fps左右，页面渲染负载很轻。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8f1b219&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQgj8RTMzESWPmQ6BRZrIdalqibPAtKC6nEq5fWa56Joiaia2g4qljTvqjicDX9msibib8g17MvTUnuInKXND4YPhRbjOCibIDIv3zzDQU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

同样的提示词结构，我也跑了一个微缩版的火山观测站。

其实一开始它不长这样，初版的岩浆画面占满了屏幕，一点都不美观。在Qoder里，Qwen4-Max-Preview自己进行了多轮测试，成功修复了这个问题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cf3b7820&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FH9yPeQXaIQg8yLV7GdbcGsdqicibQA25O1ItSy5VocJmgOSlhE7icXvZnkAic25JiaK4wSKtQIN3VLKiaMqxS4DohqRbufC5CAnUXAuuEBO4ibibZFo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

回头看，提示词其实只给了目标和验收标准：底座上必须有什么、什么灯要亮、模型不能离开画面、帧率要达标。至于怎么查、怎么改、怎么验证，全是它自己安排的。

写在最后

在Qoder里测下来，Qwen4-Max-Preview在代码质量、前端审美、3D能力和Tool Use方面都挺强的，加上Qoder自身在Coding领域的Harness积累，非常适合Vibe Coding。

而且，速度还挺快的。

像前面的SVG开发，经历了86轮模型迭代，耗时31分钟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9cfa0ac0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQiapUialxSE3Fup04JQtiag6ZKqHxkKx5LM1FOneBwlzVsy9BsJBYeWYl8cxicYibMtfLQib6Ppgz4KXyWKwQStV7sg9t7Jkdh946a5c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

火山观测站内联Three.js无任何外部模型，包含38个draw call、约2.3万三角面，经历了55轮模型迭代，耗时28分钟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e3c0cea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FH9yPeQXaIQiaMzVgeux64JNibdcLXicMboE9SmGx3cdNya9XwdGPfVXw0mMVtB48LF3bsLI2Tic4rsiaa5xvL0SCQdicHJYdJ2yEOUDSlEa8n6hM8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

从测的这几个Case来看，Qwen4-Max-Preview绝对是目前第一梯队的水准。

最关键是，它价格便宜啊。在Qoder上，现在是二折体验，这还要什么🚲。

快蹬起来~

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=e53660cf&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIwMTU5OTQ1Nw%3D%3D%26mid%3D2653730588%26idx%3D1%26sn%3D8e4551443d25d27a72e4b608008c5cfe)
