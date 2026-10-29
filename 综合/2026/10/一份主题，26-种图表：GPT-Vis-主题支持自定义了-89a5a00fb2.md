---
title: "一份主题，26 种图表：GPT-Vis 主题支持自定义了"
source: "数据可视化 AntV"
category: "综合"
score: 70
published: "2026-10-29T18:02:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzg3NTU4OTc3OA==&mid=2247501312&idx=1&sn=2c87093c3435b8e148c3334d74e5fce1"
tags: ["GPT-Vis", "ThemeSpec", "图表主题"]
---

# 一份主题，26 种图表：GPT-Vis 主题支持自定义了

AntV GPT-Vis支持用一份ThemeSpec统一26种可视化图表风格，并提供10套预设主题与AI生成主题。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzg3NTU4OTc3OA==&mid=2247501312&idx=1&sn=2c87093c3435b8e148c3334d74e5fce1)

## 内容

孟宸 2026-10-29 18:02 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aac2ec7b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlbtM8g9o1t7qjsoZ44FgwjGicWMSHVFlSJ450qNRexAqfbgxWGlAy2icST9hTClfpNZjGTgmHavnDTKVlmOoruTCYCkK5PrTersGLarBfebxc%2F0%3Fwx_fmt%3Djpeg)

做可视化报告时，麻烦的往往是图表画好之后的调整：页面换了风格，或者 PPT 换了模板，原来的字体、配色都要跟着改，一张张重新调。

另一种情况也很常见：统计图的样式已经统一，报告里又要补几张关系图和表格。节点、连线、表头和边框怎么搭配，还得单独处理。

这次，**GPT-Vis 支持用一份主题配置 ThemeSpec，统一全部 26 种可视化的风格**，统计图、关系图、表格和文字摘要都能使用。换模板或调整品牌色，可以集中修改这份配置；以后新增图表，继续沿用同一份主题，不必从头调样式。

## 01先从 10 套预设里挑一套

打开官网的 Theme Studio，可以先从官方推荐的主题里挑一套。比如，Neon Circuit 用深色背景、等宽字体和明亮线条，适合想突出科技感的页面；Terra Print 则是暖纸色、衬线字体和砖红配色，更接近印刷报告。同一组数据换上不同主题，连标题、坐标轴和表格边框也会一起调整。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=69833197&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t61AHIKP2Qdu2XEmWTq4kyO9uNcxicTzHshpaoMIfCI2ib4YmhGxA3t1bibmhwDLMkrmWNwTD531zytK5fQHfuicbF2KCEiciaOVtNLw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

如果想让图表轻松一点，可以看看糖果色的 Candy Pop；偏好简洁排版，可以选黑白灰的 Mono Signal。Pop 则保留了波普风格的鲜艳撞色和黑色粗描边，用暖白底色衬托数据。先用同一组示例比较，选定方向后再改成自己的配色，比从空白配置开始更容易。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=682d7d2c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t6riaFqKrVYqURcNZA6dCJzeJfZQohQ6Nib0ic6UL10z438St2ZzW5YXnvA2oGDpnicOjxSwnX8JcHD3swosBbnuDwduNWl66IU5EE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这些主题是官网提供的 ThemeSpec 预设。每套主题都对应一份可以查看、修改和下载的 JSON，选中后也能在编辑器里继续调整。它们不是 GPT-Vis 库内置的字符串主题：接入项目需要复制或者下载 JSON，将完整对象传给 `theme`，不能写成 `theme: 'neon-circuit'`。

## 02一份 ThemeSpec，统一 26 种可视化

一份配置能供不同类型共用，是因为 ThemeSpec 把字体、文字色、背景、色板等公共样式定义成了 token。统计图的坐标轴、关系图的节点文字、表格正文可以共用这些设置，不必分别维护几份相似的配置。同时，各类型图表也保留了自己的样式字段：统计图可以调线条和数据点，关系图可以调节点和连线，表格可以调表头与单元格。需要单独处理某种图表时，可以在同一份 ThemeSpec 里补充覆盖项。共用一套风格，也能保留不同图表需要的细节。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=90f19729&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t62E8ibIY9HgmduKGrkF7lg3K3qkXlXQMnsMm9ESIia3oO37S30Ntkpqiba4OFFvAugPEO1Rp6hjckp5Z0Xpjh0DlRz5dOmW7nFow%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 03参考品牌风格，用 AI 创建主题

预设的主题适合没有思路的时候尝试各种风格，如果已经有自己的品牌色，或者 PPT 模板，可以快捷地自定义一套独属于你的风格。点击 `Create with AI` 可以复制一段包含 ThemeSpec 结构说明的提示词，把它和参考网页、PPT 截图等资料一起发给 AI 助手，就能让 AI 按标准格式生成主题。例如：

> 参考麦肯锡式咨询汇报，生成一份 GPT-Vis ThemeSpec。采用深蓝、白底和衬线标题，同时适配统计图、关系图、表格和摘要。返回完整 JSON。

将生成的 JSON 粘贴回来，右侧图表就会按你的自定义主题刷新预览。可以先看字体和配色是否接近参考，再检查关系图文字、表格表头等细节；不合适的地方，直接修改 JSON，或者让 AI 继续调整。下面这套示例参考了麦肯锡式咨询汇报的深蓝、留白和衬线标题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7da53553&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlbtM8g9o1t4jmSBhJlvab2PcqTZpnia7VZ5pjXToS9Kz8uvoT7tlmSWsyfzzZ5jGYH0tqic6SRGyu8o5NlR7LiaZ4PSF6DsYVb6XjCWyaJyorc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 04保存 JSON，在项目里复用

主题调好后，可以通过 `Share preview` 把预览链接发给其他人，一起确认效果。确定使用后，下载或复制 JSON ，就可以直接开始使用。无论从官网预设开始修改，还是让 AI 生成自定义主题，接入方式都相同：把完整的 ThemeSpec 对象传给图表实例的 `theme`。ThemeSpec 从 `GPT-Vis 1.3.0` 开始支持，接入示例如下

```
import { GPTVis, type ThemeSpec } from '@antv/gpt-vis';  
import theme from './my-theme.json';  
const vis = new GPTVis({ container: '#chart', theme: theme as ThemeSpec });  
vis.render({  
type: 'line',  
data: [  
    { time: '1 月', value: 120 },  
    { time: '2 月', value: 148 },  
  ],  
});
```

主题在创建实例时传入一次即可，之后调用 `vis.render(...)` 更新数据或切换图表类型，都会沿用这份配置。连续调用会更新同一容器里的图表；如果页面需要同时显示多张图，则分别创建实例，共用同一个主题对象。

下面这套主题参考了 Mailchimp 的品牌配色，以黄色搭配暖纸底色和黑色描边。季度收入报告和用户反馈报告复用同一份主题 JSON，内容和数据各不相同，配色、字体和描边仍保持一致。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb1679c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FlbtM8g9o1t5Rrf97geART8fYkCqXcBeribtT5RHB0JyncngnYdBrPv1CpWD378pgZ8Xrq6aTRmlhh1L6V7oxe7IMBaoF3k2B3puf194ibKicicA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

## 05接下来做什么

GPT-Vis 是给 AI 使用的图表库，未来将持续在AI 友好，默认美观，对于分析友好的方向上迭代。GPT-Vis 不是把 G2、G6 等底层库再套个壳子，而是**面向大模型生成场景，重新组织可视化的输入方式、表达能力和默认呈现的图表库**。它让模型通过简洁的数据和配置描述“要展示什么、要强调什么”，由 GPT-Vis 负责将这些描述转化为具体的图形、布局和样式，减少模型对底层渲染 API 的理解和配置负担。

接下来，我们计划：

* 增加数据强调、参考线和区间标注能力，方便在图表中指出重点洞察。
* 逐步支持误差条、分面比较和选择交互。
* 完善配置校验，让 AI 生成的配置出错时更容易定位和修正。

[阅读原文](https://gpt-vis.antv.vision/themes)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4329f523&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzg3NTU4OTc3OA%3D%3D%26mid%3D2247501312%26idx%3D1%26sn%3D2c87093c3435b8e148c3334d74e5fce1)
