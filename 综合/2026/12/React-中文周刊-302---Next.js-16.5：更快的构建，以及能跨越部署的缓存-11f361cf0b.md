---
title: "React 中文周刊 #302 - Next.js 16.5：更快的构建，以及能跨越部署的缓存"
source: "印记中文"
category: "综合"
score: 66
published: "2026-12-06T07:57:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550796&idx=1&sn=9686620ebaefafb12c1f8043cc749fe2"
tags: ["Next.js 16.5", "Turbopack", "React周刊"]
---

# React 中文周刊 #302 - Next.js 16.5：更快的构建，以及能跨越部署的缓存

React中文周刊汇总Next.js 16.5冷编译提速最多4倍、缓存可跨部署保留，以及NitroUI等前端动态。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550796&idx=1&sn=9686620ebaefafb12c1f8043cc749fe2)

## 内容

原创 印记中文团队 2026-12-06 07:57 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b8ab6315&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfwnSsia3vUeKEyVfgvIc8ZNM9DlMXsGrjxzUufYe65f989ypOTlI4sSxPUBw3utjMEibREDzvVibfBS594gicV6zN1fzZ0dG1HFBPI%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3bcb1e9f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfxJorUliaj6u9O7Zia6BIZ8SPyfE8jNuh9oNlH9S1jlNZx6mKgSZnmPpxwSd1U7qCJvHRfXj8cx5kZ0S58jiaDFpqcuuAicwZiaMFSI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：Next.js 16.5 让 Turbopack 的冷编译快了最多 4 倍，缓存可跨部署保留，并实验性地支持用 Go 编写路由处理器；Storybook 11 为编码智能体带来了官方 skills；Callstack 与 Margelo 推出 NitroUI，让 React 直接跑在原生 UI 线程上；Zalando 解释为何在智能体时代仍要加倍押注 React Native。

> 编辑：TimLi

🔥 本周热点

**Next.js 16.5：更快的构建，以及能跨越部署的缓存** — Turbopack 的冷编译快了最多 4 倍，内存占用也更少；符合条件的 `'use cache: remote'` 缓存条目可以跨部署保留。此外还新增了一个（需手动开启的）DevTools 时间线，方便在开发时调试慢请求，并且实验性地支持用 Go 编写的路由处理器（未来还会支持更多语言）。Next.js Team

**长按识别二维码查看原文**

<https://nextjs.org/blog/next-16-5>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e15d2f0c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwUGK0wOiclHjNIqry7iaEyYsu48NpuX62XHYt9EZwNpnibiarQrBVX91IAREdriaGo9jTkwzzTcejDKUHXTQcEMGbrqfr89WjzltMg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 升级还有一个额外理由：16.5 分支上将在 12 月 15 日发布一个修复八个高危问题的补丁。

**长按识别二维码查看原文**

<https://nextjs.org/blog/upcoming-nextjs-security-release-december-2026>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9be230dc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfy8fgVTrnphXReNpJhia2RiaciaagiaFNicsd8GicdnicUjQkdD5kBpoxcVYibIQ8fCiaKOvxlic9zx80vOuhOOK36uMNgIqTNvKU2h07ykI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📱 **NitroUI：是运行在原生平台上的 React，却不是 React Native** — VisionCamera 与 Nitro Modules 背后的团队打造了一个框架，让 React 运行在移动应用的 UI 线程上，并同步更新 iOS 与 Android 的原生视图。他们的说法是：「这是 React Native 吗？不是。它是拥有自己渲染器、运行时与原生层的 React。」Margelo and Callstack

**长按识别二维码查看原文**

<https://www.callstack.com/blog/nitroui-puts-react-on-the-ui-thread>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ab10e0b8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyyoMj5dqWjFjKriaVicLXUfrKhRAn7B06bqiaUnLELR5aKsm07oliblXlMyhrtyVZHL5WOzUg6oaQN4CpmVmu7q8lSc2TT8YDUxbw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* 看到 Dan Abramov 再次以很高的频率为 React 贡献代码还是很有意思的——仅本周他就提交了一批 PR，修复 Suspense 与 `<Activity>` 的边界情况。

  **长按识别二维码查看原文**

  <https://github.com/react/react/pulls?q=is%3Apr+author%3Agaearon+created%3A%3E%3D2026-12-01>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ec50f5e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfy99oI1RqkYKWjlbH26vxibon09Jpo1C042dpCctEhkicjUxXOd3hkib18kQqoQX1Qo9M6hkJSJhHfKwEOc6OsoEuAtvJ3icC1KgqA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* shadcn/ui 的 CLI 现在可以以 UI SDK 为基础，也可以继续使用 Base UI、Radix 与 React Aria。（UI SDK 是 Vercel 与 shadcn 联手推出的、用于无头 UI 行为的全新底层库。）

  **长按识别二维码查看原文**

  <https://github.com/shadcn-ui/ui/releases/tag/shadcn%404.24.0>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ba59593d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfypNqclZzhadOpyNJxA27c32mX2Z3jO0a4FvpQ7A7eDVlGIFRKBuACcMWOazVbIjtg4bsnXYib4qyxdSS65wpBwMwgoGrqvCz7E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🇺🇸 React Miami 将于明年 4 月 29 至 30 日回归，其 CFP 开放至 12 月 22 日。

  **长按识别二维码查看原文**

  <https://www.reactmiami.com/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a500fd4a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwlEYp2ntY5pcJf5zgVZ5sVhfvYAFrPDEtu88DnKGicF8yxnq0Nwer5THicToNxUXicayWnbm5Y8NeLH6TLm91xcVgtEnU6RWgk0Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Storybook 11：现已为编码智能体提供官方 Skills** — 这个备受欢迎的组件工作台这一次更加聚焦于智能体：借助 skills，智能体可以查阅你的组件、编写并测试 stories，还能把 UI 改动的页面呈现给你审阅。类型安全的 stories 现在是推荐做法，10.x 用户则可参考迁移指南。Michael Shilman

**长按识别二维码查看原文**

<https://storybook.js.org/blog/storybook-11/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b6d10ed&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzdLRy79Yy9HC1NBr3AqlKyC1pwcw3WgdiadhPOU7lt9a0bFaG91umrwApoEiaFtmf0AhhWULyXbKH0SeS16CkOOv1aH2m0Q2RB8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Zalando 为何加倍押注 React Native** — 与那些放弃 React Native、转而拥抱多种原生方案的人（例如 Shopify 或 Discord）相反，Zalando 表示智能体让写代码变得廉价，这并没有改变他们的计划——一套代码同时支撑 iOS 与 Android，才是他们前进的方向。Simon Percic (Zalando)

**长按识别二维码查看原文**

<https://engineering.zalando.com/posts/2026/11/doubling-down-on-one-codebase.html>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5c6b53ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzgto4b95D5J98IAZPGd8Rr9hK0ib2juQMumF5ZarBKxFqme6iahLqwiaA3hDvmKib6IGd9mdGfF7z3XPJbLc5rxoVibv1frzB0njjA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

📄 **安全区域的问题** —— 关于改进 React Navigation 在不同平台上处理「安全区域」的工作进展。Satyajit Sahoo (React Navigation)

**长按识别二维码查看原文**

<https://reactnavigation.org/blog/2026/11/28/problem-of-safe-areas/>

📄 **React 爱上了 Web Components（大体上）** —— 在 React 19 中把设计系统作为自定义元素交付的实验。Guillaume Pierson (Marmelab)

**长按识别二维码查看原文**

<https://marmelab.com/blog/2026/12/03/react-loves-web-components-mostly.html>

🛠 代码与工具

**React Chaos 2.0：面向组件的混沌工程** — 这是 2019 年一个实验的现代化重写：被选中的组件会在渲染时按给定概率抛出错误，好让你「在用户之前就看到你的错误边界究竟做了什么」。J.C. Hiatt

**长按识别二维码查看原文**

<https://github.com/jchiatt/react-chaos>

**GTKX 2.0：面向原生 Linux 桌面应用的 React** — 一种只在 Linux 上可行的做法：编写渲染为原生 GTK 与 Adwaita 控件的 React 组件，无需 webview。v2.0 加入了原生的 Storybook 浏览器，并大幅精简了生产构建的体积。Eugenio Depalo

**长按识别二维码查看原文**

<https://gtkx.dev/blog/gtkx-2-0>

**Hyper Elements：把组件渲染为邮件、PDF 与图片** — 面向智能体，把组件树渲染为邮件安全的 HTML、PDF 或图片，全程无需无头浏览器。另有一个模拟器，可以像 Outlook 或 Gmail 那样真实预览它生成的 HTML 邮件。Unlayer

**长按识别二维码查看原文**

<https://www.hyperelements.dev/>

**React Blender Panels：Blender 风格的面板布局** — 拖动边缘即可调整大小，或从角落拖出，把一个面板一分为二、又或与相邻的它合并，效果类似 Blender 的界面。GitHub 仓库。Aidan Newsome

**长按识别二维码查看原文**

<https://reactblenderpanels.com/>

📢 其他生态

* 🤖 TanStack 团队揭晓了 TanStack Oracles，这是一项早期预览：用来定义代码「应该如何表现」，好让编码智能体去揪出那些破坏它的东西。它源于 TanStack DB 迈向 1.0 的努力。

  **长按识别二维码查看原文**

  <https://tanstack.com/blog/introducing-tanstack-oracles>
* Rufus Pollock 用九种不同方案搭了一张数据表格（一个原生 `<table>` 加上八种基于库的方案），并在最多 50 万行数据上做了测试。他为 React 应用选中的方案是 TanStack Table 再加一个虚拟列表。

  **长按识别二维码查看原文**

  <https://tables.datahub.io/>
* 📈 npm registry 在 9 月份单月下载量首次突破一万亿！相比 2025 年 9 月的 3840 亿涨了不少，其中仅 `react` 这一个包就占了 8.53 亿次。

  **长按识别二维码查看原文**

  <https://jonchurch.com/npm-global-trend/>
* ArkType v3.0 发布了，直接面向 Zod 用户（附有切换说明）。它的类型可以直接接入 TanStack Form 与 React Hook Form，校验器现在还能在构建时预编译。

  **长按识别二维码查看原文**

  <https://arktype.io/docs/blog/3.0>

**版本发布：**

* **React Aria v1.23** —— 新增了用于多步流程的 `ProgressList` 与 `Wizard` 组件（上方配图）。
* **Mantine v9.9** —— 这套备受欢迎的组件套件新增了多个组件，都有演示，包括色轮、用于前后对比的 `CompareSlider` 以及二维码。
* **Expo Router v58** —— 面向 React Native 与 Web 的文件式路由。导航核心已经重建，支持 React Transitions 与 `<Activity>`。
* **Redux Toolkit v2.16** —— 升级了 Immer，让 reducer 与 RTK Query 的缓存更新在无需改动代码的前提下更快。
* 📊 **react-chartjs-2 v6.0** —— Chart.js 的 React 组件现已仅支持 ESM。
* 🎨 **React Colorful v5.9** —— 这款小巧的颜色选择器新增了 OKLCH 与 OKLab 取色器。
* **Jotai v3.1** —— 轻量而灵活的状态管理方案。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=7dabfac3&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550796%26idx%3D1%26sn%3D9686620ebaefafb12c1f8043cc749fe2)
