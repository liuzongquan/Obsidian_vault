---
title: "uni-app 官宣：即将停止 App 端维护！"
source: "前端充电宝"
category: "综合"
score: 66
published: "2026-11-26T15:45:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2MTIyNDUwMA==&mid=2247537213&idx=1&sn=ea14648d893e015186255bef5ea503fb"
tags: ["uni-app", "停止维护", "Vapor模式"]
---

# uni-app 官宣：即将停止 App 端维护！

DCloud宣布传统uni-app App端与uni-app x VDOM模式将于2027年初停止维护，转向蒸汽模式。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2MTIyNDUwMA==&mid=2247537213&idx=1&sn=ea14648d893e015186255bef5ea503fb)

## 内容

原创 CUGGZ 2026-11-26 15:45 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0782239d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2F4mibiaYcMd6pf2I0DRyhFqGh5yQSSbk1jIAzkw7EzjVOSuU076ZsKcH91wLeZmxSqd7fEFdzyUicSeBDKCYIDFxhmDOtLOtQP1ibJpbxLJ9otok%2F0%3Fwx_fmt%3Djpeg)

这几天，网上有很多 uni-app 即将停止维护的消息。

作为国内使用比较广泛的跨端开发框架，uni-app 陪伴了不少前端开发者，也承载了大量企业的业务项目。这次调整，确实值得关注。

不过，事情并不是网上传的那样，uni-app 并没有全面停止维护。

## 官方到底说了什么？

DCloud 在官方文档中明确表示：

• HTML5+ 和 nvue 已于 2024 年停止维护；

• 传统 uni-app 的 App 平台将于 2027 年初停止维护；

• uni-app x 的 VDOM 模式也将于 2027 年初停止维护。

未来，DCloud 将重点发展 uni-app x 的蒸汽模式（Vapor Mode）。

具体范围如下：

| 产品 | 平台或技术架构 | 维护状态 |
| --- | --- | --- |
| 传统 uni-app | App 端（Vue 2 / Vue 3） | 2027 年初停止维护 |
| 传统 uni-app | 小程序端 | 未宣布停止维护 |
| 传统 uni-app | Web 端 | 未宣布停止维护 |
| uni-app x | App 端 VDOM 模式 | 2027 年初停止维护 |
| uni-app x | App 端 Vapor 蒸汽模式 | 继续发展 |
| uni-app x | 小程序端、Web 端 | 继续发展 |

所以，不仅仅是老 uni-app 的 App 端停止维护，连 2023 年推出的 uni-app x 的旧渲染架构也将停止维护。

需要注意的是，此次调整并不涉及传统 uni-app 的小程序平台。另外，停止维护也不意味着产品下线，已经上线的 App 仍然可以继续运行。如果没有重大兼容性问题，官方原则上将不再提供更新。

## 为什么要停止维护？

从 2018 年推出 uni-app，到 2023 年推出 uni-app x，再到如今的蒸汽模式，DCloud 一直在尝试解决跨端开发的性能问题。

传统 uni-app 在 App 端主要采用 WebView 等渲染方案，在复杂交互和高性能场景下存在一定的局限性。

而 uni-app x 虽然引入了 UTS 和原生渲染能力，但也增加了开发者的学习成本，对 JavaScript 生态的兼容也存在一定限制。

如今的蒸汽模式，不仅采用了新一代渲染引擎，还重新拥抱了 JavaScript 和 TypeScript，UTS 则更多地用于原生插件开发。

有意思的是，官方还提到了 AI 编程。相比自主设计的语言，AI 对 JavaScript、TypeScript 更加熟悉，这也是此次技术路线调整的考虑因素之一。

## 老项目怎么办？

对于开发者来说，新框架的性能有多强，可能并不是最关心的问题。大家更关心的是，手里的老项目还能维护多久？

虽然蒸汽模式重新支持了 JS 和 TS，但它并不完全兼容传统 uni-app。

Options API、Mixin 不再支持，部分 CSS 写法受到限制，原有的组件库和原生插件也可能面临兼容性问题。

对于一个已经运行多年的商业项目来说，迁移绝不是改改语法那么简单。

更何况，Android、iOS 的系统版本和应用市场审核规则都在不断变化。未来的安全漏洞修复、云端打包、离线打包 SDK 更新等问题，也需要官方给出更明确的交代。

## 写在最后

对于只使用 uni-app 开发小程序的开发者来说，目前没有必要过度焦虑。

但对于正在维护传统 uni-app App 项目的团队来说，确实应该提前考虑后续的技术路线了。

当年选择 uni-app，很大程度上是为了降低跨端开发和维护成本。而如今，框架自身的架构迭代，也可能给这些项目带来一笔不小的迁移成本。

技术总要向前发展，但如何让已经选择这套技术的开发者平稳过渡，同样是框架厂商需要考虑的问题。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=13ff6d35&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2MTIyNDUwMA%3D%3D%26mid%3D2247537213%26idx%3D1%26sn%3Dea14648d893e015186255bef5ea503fb)
