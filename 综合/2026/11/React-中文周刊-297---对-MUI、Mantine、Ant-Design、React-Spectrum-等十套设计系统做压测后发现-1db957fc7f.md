---
title: "React 中文周刊 #297 - 对 MUI、Mantine、Ant Design、React Spectrum 等十套设计系统做压测后发现"
source: "印记中文"
category: "综合"
score: 62
published: "2026-11-01T07:20:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550412&idx=1&sn=8981a97bb83e35caa76e86287c54f5c5"
tags: ["React 周刊", "设计系统压测", "React Spectrum"]
---

# React 中文周刊 #297 - 对 MUI、Mantine、Ant Design、React Spectrum 等十套设计系统做压测后发现

React 中文周刊第297期，含十套设计系统性能压测数据与 TanStack Redact 等生态更新。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550412&idx=1&sn=8981a97bb83e35caa76e86287c54f5c5)

## 内容

原创 印记中文团队 2026-11-01 07:20 内蒙古

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35a4780f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfx1AIEVjaXQYXq966jMWHP5FV0zibc7pRvaR0RnJmeSh9a9A5Zjj0guEaTgfOWATeng6S2KkicSno8ibfAyaxtKD5xe2kHh6PyN9I%2F0%3Fwx_fmt%3Djpeg)

本期看点：对 MUI、Mantine、Ant Design、React Spectrum 等十套设计系统做压测，发现 React Spectrum 逐个测量选项的方式会拖垮 UI；TanStack Redact 用更小的实现替换浏览器端的 React 与 React DOM；React.lazy 与 Suspense 背后隐藏的 300ms 启动延迟。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=811b804c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfyWicISmnhGuPKfIKvCIHlKcxR6WSvd7ia8J922c0rPLCm6qoPINdxywXJdtM1BWN8vGyYedG7ricZcqruQ1IWibAEwWfhIWfvEy9k%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：Den Odell 对 MUI、Mantine、Ant Design、React Spectrum 等十套设计系统做压测，发现 React Spectrum 逐个测量选项的方式会拖垮 UI；TanStack Redact 用更小的实现替换浏览器端的 React 与 React DOM；React.lazy 与 Suspense 背后隐藏的 300ms 启动延迟；TanStack DB v1.0 RC1 与「预言机」找 bug 的方法；以及 4 项版本发布与生态速递。

> 编辑：TimLi

🔥 本周热点

**把 MUI、Mantine、Ant Design 和 React Spectrum 压到极限** —— Den Odell 想看看主流设计系统真正干起活来会是什么表现，于是给其中十套做了计时，其中包括 MUI、Mantine、Ant Design 与 React Spectrum，并对最慢的几个场景做了性能剖析。他说：「性能应该和可访问性一样，排在设计系统团队的优先级清单上。」几个要点：

**长按识别二维码查看原文**

<https://denodell.com/blog/design-systems-should-be-fast-by-default>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9d9dfbd3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxqTkJxQzHb5XknhKibH7urQln4yKgAicS5xj8S6EmOYDrdOia4HE1ibLFu89Tz36LL0a9sCjCVoNPLnV5umcdCOrN4Q7mM3y8u4Rk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

* 📊 在 CPU 降速 4 倍的情况下，打开一个包含 249 个国家的下拉框，Mantine 用了 84ms，Ant Design 用了 134ms，而 MUI 与 React Spectrum 都超过了 200ms——两者的 UI 冻结都超出了他 100ms 的预算。
* 🔍 React Spectrum 的问题出在 React Aria 逐个测量选项、并为每次测量强制触发布局。Den 提交了一个 issue，修复方案正在评审中。

  **长按识别二维码查看原文**

  <https://github.com/adobe/react-spectrum/issues/10858>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=20e0dbc5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzJn4l0I9opicbaUkh5Xia2ia4bAE3vop4ic7dYUgSTibMEibJlGC0qkJ9cLXoRkZLxd20rwyhs2hEvnKAgqU8sYYYibNIQ8aljuDQIGE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* ⚖️ 框架本身并不能决定结果：非 React 的 Ionic 打开下拉框慢得多（1,266ms），但勾选 100 个复选框却很快；MUI 用 70ms 完成了这件事，而 Ant Design 花了 421ms。
* 🧪 想在自己的组件上试试？Den 的 Playwright 测试已上传 GitHub。

  **长按识别二维码查看原文**

  <https://github.com/denodell/design-system-performance-tests>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8e3d4ec9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyWSMBwHZ1HnptzhJ2h7TS2OlWe8xMK4ZoO8bnTlwbqSPg66qoEkMhZPWrDqBUiaNDx5Oohib5chCUIX87m5ialwB67icKLfsictbZQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**TanStack Redact：浏览器里更小的 React** —— 浏览器端 React 与 React DOM 的即插即用替代品。把它加进构建配置（支持 Start、Vite、Vinext 与 Next.js），就能少发一些 JavaScript。但它是同步渲染的，没有时间切片，所以兼容性指南值得一读。Tanner Linsley

**长按识别二维码查看原文**

<https://tanstack.com/blog/introducing-tanstack-redact>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b249fac4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxWKuDbXAO15kHqp8MmXJibDroySbeA2uemlpTMzOkmfxDYdohRyfCcZ4gJ9hGSfgtv9ZtuFSoicvwvlcWCdmqn3JVPz6wNbyWuk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💬 Redact 值得吗？在 r/reactjs 上，评论者们讨论了谁需要它、它与 Preact 有何不同；一位测试者则发现，在两个生产站点上重新渲染要多花约两倍 CPU。

**长按识别二维码查看原文**

<https://www.reddit.com/r/reactjs/comments/1xg14zx/introducing_tanstack_redact/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f332ff6d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyDheU3LVIPPkliaDSHxPo3ial9XMzksBCQWiaL2Sg7HwsFzcnoYt91sT80t0mnh4Ttm3ibiceNrpR8lmqfRlnpGDnT5Yiaplnib0QklA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* ⚠️ Next.js 计划在 11 月 3 日发布安全版本，修复七个中危漏洞。安全公告将与补丁一同发布。

  **长按识别二维码查看原文**

  <https://nextjs.org/blog/upcoming-nextjs-security-release-november-2026>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ce211986&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwWoMLd8r56b5sRVkVXqpzXwicqGQ47zkR38HHHcsPMKERGJribWicl8xarh4qekj2Bh0KQehclgNMhlOHgibG3efEibeL2gm748wdY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Dan Abramov 正在对 React 的 Flight 协议做模糊测试——这正是 Server Components 背后的格式——做法是把随机的值图谱通过真实的服务器与客户端推流。目前已经找出六个流相关 bug和三个 writer 相关 bug。

  **长按识别二维码查看原文**

  <https://github.com/react/react/pull/37936>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=235b2ec1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyrUwvHibDlrzics4dptCaHkmBpCUZsAjqPiaicu4yd1qZBekVmCP2r1jwGwVSLt31EQYkup8LFUgq4VCvkqOHJGEEicfySltvVqxu4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* TanStack AI v1.0 已稳定：一套厂商中立的 AI 工具包，提供 `useChat()` 之类的 React Hook、23 个供应商适配器以及 MCP 支持。

  **长按识别二维码查看原文**

  <https://tanstack.com/blog/tanstack-ai-1-0>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e01d8326&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzLzDVicicOSSSls5evwibO2Uib2rrKmwJmVOmFr7a0dB0Su6Fd85Bfj6FnEgmc4LEPslEL37Ix1nft4s5fIkdogHUKuXeXibKfrOvw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 📱 React Native Windows v0.85 完成了向 New Architecture 的迁移；桌面端的 React Native 也越来越多了，比如 Expo Desktop（一个独立项目，并非 Expo 官方出品）与面向 macOS 的 Legend Spark。

  **长按识别二维码查看原文**

  <https://devblogs.microsoft.com/react-native/react-native-windows-v0-85-is-here/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=90de55a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzUpWHpiaWYRGtqomOPEEpkSxaB1CSyhECptXP5IPwIoFu3LAAYFaQdYXz05ghWMnfcmhT7F6SlT2eJ0kmsHcSlkho83RuJTZ2E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**React.lazy、Suspense 与隐藏的 300ms 启动延迟** —— 懒加载组件即使代码已经加载完成，也可能在首次渲染时挂起；而 React 可能把挂起内容的显示节流到每 300ms 一次。本文讲述一个团队如何定位出这段延迟，以及最终如何解决。Matthew Wong (Tab Widgets)

**长按识别二维码查看原文**

<https://tabwidgets.com/blog/react-lazy-suspense-delay>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9f0c6bf1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfw98YJfUbjCSUghfZcAuJGNpBeaMsgT4pKvHKmx2yWHKxf9iaQDtkl72fHkDsrBoqnibbaiaaNTgGu45WTwKbvQMbGspMiaUZXlYP0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**TanStack DB v1.0 RC1，以及「预言机」如何找出它的 bug** —— 这个响应式客户端数据层现已 API 稳定，但请查阅迁移指南，因为 mutation 处理器、Hooks 与错误处理都有变化。Kyle 解释了智能体如何在简单参考模型的对照下，找出了其中许多已被修复的 bug。Kyle Mathews (TanStack)

**长按识别二维码查看原文**

<https://tanstack.com/blog/tanstack-db-1.0-rc1-going-all-in-on-oracles>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=983ab9ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzEXpBQEzwUuLmwdetI1wwnaNKoxmUWVeEsw8iaTILibBzJdMWc36xcjSYz2iaSfLeESS8myZicZWeicEJycQxErIe0YlGQibDicCFGHI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🤖 **借助 AI 代理在 Next.js 里少发 JavaScript** —— 一项新技能借助 Turbopack 的模块图来追查打包体积膨胀。Will Binns-Smith (Vercel)

**长按识别二维码查看原文**

<https://nextjs.org/blog/ship-less-javascript-with-ai>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=043d2867&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyGPMh7HNAw78ibKiaL5WEa5shNibE5ialWkLHxk0bAm4qdmfcichk7J7xM0JickM0anVwydTSicoDmCZmPzhTN5aWuLUt6CwpDGh8hvk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **3 天内把 287,000 行 React 移植到 Foldkit** —— 重点讲了他们如何搭建一套测试工具，来保证视觉与行为上的一致性。David Granzin (Maple)

**长按识别二维码查看原文**

<https://maple.dev/blog/react-to-foldkit/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d9389b05&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzjKHfzq7QX8CEibVuXn64vHyYSByewe7RuMuzj5PnCs2pG3stTxwKKw7kZxxcRlJ4j7laG2FbcsR87lUQ3WOdyKvhpbOgSaaZs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **异步 React 与渐进式 Server Actions** —— 如何让服务端 action 表单在 hydration 之前就能正常工作，即便搭配了乐观 UI。Jacob Ebey

**长按识别二维码查看原文**

<https://ebey.dev/blog/3myyseusgd22h>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=89e59f2b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyguZZiclgM2niaiakdoID7sLuIA4ek7ibNmvbiao9rPiazibz7yg82lDibANs3VK64EOyJ36iagqjTukbPV5bA4tCbAUMVJNtfnwFvibXCU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📊 **React Compiler in Next.js 16.4：Babel vs Rust 基准测试**Waseem Anjum

**长按识别二维码查看原文**

<https://www.fabwaseem.com/blog/react-compiler-nextjs>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=59f0cda5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxGBCjBNlW85j3jMBorvJWg6nurCYAiafC1JrJwgzfqWxA08Z9qJ8fUib9gic3NusUNIGoak8Rv2acXRicAlatC3eWLU1DynQHAXl4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4eda57d4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfxudvfkZlOFS3XibnUOzbbC6xPXsX9B9r0dhSm78XsbwteX7A956clrwia08PY0XON8g4PMaWmPeu72C9ZDyaObkQNBickDvsHrcU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Puck v0.24：面向 React 的可视化页面编辑器** —— 一个可以嵌入你自己应用的拖拽式页面编辑器，使用你自己的组件。v0.24 让你可以随意编排组件的设置面板，改进了拖拽体验，还有更多变化。GitHub 仓库。Fede Bonel Tozzi

**长按识别二维码查看原文**

<https://puckeditor.com/blog/puck-024>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=62f9c3a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxHEMO1SRMKZX6cb2gxSAXkAQIRvItkJj2MDa0IBsBmpLpXfJ0OnpJstfQXhxEQrcxrTVvueFAB9ZvTTqYm94vPz6aI1UYLojs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**react-window v2.5：随页面一起滚动的虚拟化列表** —— Brian 这套久经考验的虚拟化库新增了 `scrollElement` 属性，列表与网格就能跟随页面或某个祖先元素滚动；同时还提供了一个无头（headless）的 `useVirtualizer()`，用来构建你自己的虚拟化布局。文档与示例。Brian Vaughn

**长按识别二维码查看原文**

<https://github.com/bvaughn/react-window/releases/tag/2.5.0>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d613fe1c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfx9L19v1VYGUE466iclsUH0zWsuNFfBrGnjVRHftRENkDUibaPIQykomBxeH8Y2zF3yJ2NXMGE2bTsqHSZP45Qg3LbzYNh9GhNNA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Vinext v1.4：由 Vite 驱动的 Next.js 复刻实现更快了** —— 一个用 Vite 插件重新实现 Next.js API 的方案，让你无处不能部署。v1.4 聚焦性能：Hacker News 克隆示例的每请求服务器 CPU 占用相比 v1.3 减少了 43%，在该测试中略微领先于 Next.js。James Anderson

**长按识别二维码查看原文**

<https://vinext.dev/blog/vinext-1-4>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ebf30656&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzTVdHB7GJHPYe8coCahVgIW4Iia67lm1eAazWyHkDJaGtqu1PiatoyxsdEJNYg9SXInq5zpNq5uPKOIpfnGShUYPiaOtG2Enu4IY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e465d83e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfzFY5Af2iaOibKhITx7teFsazQmo5BE5l9v8n6Mczy6S1cGa2zQcQ4N5VBgLDqtx7wQeiaqVVGGjAtdgR2cTBmbicmCrJnDG5eQKWQ%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

万圣节就快到了，不如来一局 Graveyard Pinball？它用 React Three Fiber 构建，里面有骷髅、坩埚和一位骷髅法师。它的作者在这里讲述了它的原理，包括这个 3D 台面实际上是如何使用 2D 物理的。

**长按识别二维码查看原文**

<https://graveyard-pinball.vercel.app/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2491573e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzrl9UHk75cPic7xtzO5wVWSw0hibqLM0icWgKPK4BdlCvNgxvHnyIb5ibv7VGR6Bpjia9yavgaSG4mibiaP5ICRVvD0vrDACHZbZHTlo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **OpenTUI v0.8** —— 带 React 绑定的终端 UI 库，支撑着 OpenCode。现在每帧只重绘发生变化的部分。
* **React Hook Form v7.91** —— 大量 `useFieldArray` 与异步校验的修复，同时减少了重新渲染。v8 目前也已到 beta 5。
* **React-Toastify v11.2** —— 这个流行的 toast 通知库新增了 `theme="auto"`，可以跟随系统的配色方案。
* **emoji-picker-react v5.1** —— 功能完整、可自定义的 emoji 选择器。在线体验。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=2a413bd6&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550412%26idx%3D1%26sn%3D8981a97bb83e35caa76e86287c54f5c5)
