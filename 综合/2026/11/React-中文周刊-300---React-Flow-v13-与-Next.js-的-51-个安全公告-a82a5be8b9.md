---
title: "React 中文周刊 #300 - React Flow v13 与 Next.js 的 51 个安全公告"
source: "印记中文"
category: "综合"
score: 62
published: "2026-11-22T07:20:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550664&idx=1&sn=9d00f61295d6f3c7b6924eec38d0cd82"
tags: ["React Flow", "Next.js 漏洞", "React 周刊"]
---

# React 中文周刊 #300 - React Flow v13 与 Next.js 的 51 个安全公告

React 中文周刊第 300 期汇总 React Flow v13 重渲染优化、Next.js 今年 51 个安全公告成因等前端动态。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550664&idx=1&sn=9d00f61295d6f3c7b6924eec38d0cd82)

## 内容

原创 印记中文团队 2026-11-22 07:20 内蒙古

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=138b5812&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfxPP0OvrpCXCzKu20EWS1owBHLS3RvWkQQiaQmsibl7ZUBiblotdsaEfhQ0ES9kpeE20O7J0T3uSOCh3SrzbUQFsrjKp4EgK4Sx9s%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=52eddceb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfwGEiapIkucsVAKt6q66T8giczCofehwbY9YvW2l7LJr2H0k3XmOAqcVykMS2oOWanMibibIniag0rY40mxOicVvyvnicWxGAeINibsCq8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：React Flow v13 让大型节点式 UI 的重渲染大幅减少；Next.js 团队解释今年为何爆出 51 个安全公告——AI 让旧有 bug 更容易被挖出；Remotion Studio 变成了能把编辑写回源码的可视化编辑器；React Anatomy 能把运行中的 React 页面炸开成 3D 图层。

> 编辑：TimLi

🔥 本周热点

**React Flow v13：大型节点式 UI 的重渲染更少了** — 这个支撑了无数节点编辑器与工作流 UI 的库，迎来了两年来的首个主版本，带来了 `useNode` 之类的新钩子，可以削减大型流程图中的无谓重渲染。Hayleigh Thompson (xyflow)

**长按识别二维码查看原文**

<https://xyflow.com/blog/react-flow-13-major-release>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=96e2c6fa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxTuXIicENoicGiasuCoorQgfv4BJpzQ8WZxl00zCxPpb4NH1CZZ29y3zeUibFZq4FkeVxeGuQzaH3Ucicq8av4JnoQfP5YsXmBLRtQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 如果你已经是它的用户，可以参考这份迁移指南。另外，Vue Flow 现在也加入了 xyflow 家族，与 Svelte Flow 并肩。

**长按识别二维码查看原文**

<https://reactflow.dev/learn/troubleshooting/migrate-to-v13>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc8c1919&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwkAlSF3PpiahTpNu2FsibXf3ePd0G9wetg6S9gsQjOBw03Kd9CmRFmN9oJXXPFfLtEq7jLt510sHicIe33EO8Nv6A7l50TWnibhJA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**为什么今年 Next.js 已经有了 51 个安全公告** — 你大概已经注意到 Next.js 最近发布了相当多的安全版本，但为什么？不出所料，是 AI——它让旧有的 bug 更容易被发现，今年 70% 的漏洞都出自至少一年以前就已存在的代码。团队在文中讲述了他们的应对方式，以及如何帮助我们跟上版本。The Next.js Team

**长按识别二维码查看原文**

<https://nextjs.org/blog/how-were-using-ai-to-make-nextjs-more-secure>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=764d7a8c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwh3dCwgeKjGVEAWlxLccgTrJicSvLymb4tXc0ggmSrbWCXbCBxoTPSthhLKibXBcI5Zm4po6BCD0r6xGQd0UgQ8N1JCUFB09Who%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

⚠️ 相关新闻：一项名为 React2STEAL 的行动，正利用那些仍未针对 React2Shell 与旧的中间件绕过漏洞打补丁的服务器，来公开它们的密钥。这里是需要在你的应用中检查的清单。

**长按识别二维码查看原文**

<https://opensourcemalware.com/blog/react2steal-github-actions>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac601b10&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfz3Fc0zdhXcplmEOiczFibBic5qY8xpU27NYPSiahX3lXDYgnXbEYUalK6s54WyiaNLTrvlWIXoyBuBiaRvRicBKb4P19WVaTvR9MxSes%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🎬 **Remotion Studio 现在是一个能把编辑写回代码的可视化编辑器** — Remotion 让你用 React 代码以编程方式制作视频，这段短视频展示了它的 Studio 如何像时间线编辑器一样工作：你可以拖动、裁剪、设置关键帧，而编辑结果会写回你的源码。你自己的组件也可以参与进来。Jonny Burger

**长按识别二维码查看原文**

<https://www.remotion.dev/blog/make-videos-programmatically-interactively-and-agentically>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6fc29cac&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfx89QYibJWE5CahxicpUYmgD9JvWt1y2FV0ACzHJpXKjwAXYdlRNkX2wzlru7tyic3bEdVHDzr8ViaPVUj5lzbydJK9rFA6dRlicV2o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

📄 **当一次 import 变成「zip 炸弹」：在 Next.js 中捕获打包体积回归** —— 做法是在 CI 中为每条路由设定 JavaScript 体积预算。Sergey Patrakeev

**长按识别二维码查看原文**

<https://bra31k.dev/en/blog/bundle-size-regressions/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=19490220&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxNYwPxricGCaKiaSVH8ibAzPNDPRVhOowDNWb967WtrXlAmY3zJ8mBicU6PKFPDCP97v5dyYZiaHFN79UWOFS1t8PlCSnoA3waubm0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **实测 React v19.3 的视图过渡：究竟哪些东西会动起来？** —— 提示：不是普通的 `setState`。Esteban Trillo

**长按识别二维码查看原文**

<https://devtrillo.com/writing/react-19-3-view-transitions/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc10d80d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwCqbhKaR0xYibHYJey77rNZdOUbUahdIkxgjjyqnhZABTklhoek1PhrIE5ZH2M6fSsXuKXCkicepqengAiaV0RFE4jue8z2qMUoM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **共享元素过渡在 Reanimated v4.8 中长大成人** —— 现在默认启用，而且移动的是真实的视图。Bartłomiej Błoniarz (Software Mansion)

**长按识别二维码查看原文**

<https://swmansion.com/blog/shared-element-transitions-in-reanimated-4-8-0/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=46306254&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwLMNibztP96cMRhyRBIt5Rld1l5dbW9M5MZwiaZJt0gGahh3laNqibCdrlyQXtzjAnSIYwW9UULjk8gEiaStVfz9SiasGibDwWeKVDc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e4f0afc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfzK3gcacsY2nJFurX2uHTtKbZcRGnJDOQ9lxVutc4Z7HZMnMX0sxNfJdXIsV2SD4GyZxxEeibscvkvDwTocMgiaJL62Dd3ZbhWrs%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**React Anatomy：把 React 页面炸开成 3D 图层** — 一款 DevTools 扩展，能把正在运行的 React 页面拆分成映射到各个组件的 3D 图层，你点开哪个，就能看到它的实时 props。无需安装任何东西就能试 demo。Nicolas Charpentier

**长按识别二维码查看原文**

<https://react-anatomy.com/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c6c6e71&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzVribxD7ULkMbLs3feONQicibzJnNs3XmrSD5R9OKsiaCicyaXtdoznCHKov6iboTwMoVpWib9eP9JJiaiaV0mdVWGnibGZJgdTUKRzJpico%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Stepperize v9.0：面向 React 的类型安全多步骤流程** — 一款用于向导、结账与新手引导的热门库：你只需定义一次步骤，即可获得带类型的导航，还有守卫机制阻止用户在某一步校验通过之前继续。Damian Ricobelli

**长按识别二维码查看原文**

<https://www.stepperize.com/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6aba8035&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfy1D4JuwGSaKBaHTupd6KNKBRTicaX67PkSRicuLZ27RptYKKunsxSnnqRA9LmVqLLkdy38E10vVzccicpOLlIriaZWZibazYicOU5CE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Fate v2.0：这个异步 React 数据客户端如今也能管理客户端状态** — 这个受 Relay 启发的数据客户端，现在通过与服务端数据相同的 views 与 mutations 来管理纯客户端状态与离线状态，同时也能当作 GraphQL 客户端使用。它已经在 Christoph 的游戏 Athena Crisis 中取代了 Relay 与 TinyBase。Christoph Nakazawa

**长按识别二维码查看原文**

<https://fate.technology/posts/whats-new-in-fate-2.0>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3c1b07d5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzPHDrZiamAcj1a0iclNNjVqZmBwPRroasFNUlOjoWRYvajVRX9kb93wmbb46S5LwEewmRpicYUiaOsa9tbAga4Oucfc6wuYYbqgf4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Detent：带有真实惯性的 React 滚轮选择器** — 一个 iOS 风格的滚轮选择器，它使用自己的物理引擎而非 `scroll-snap`，因此「甩」一下是有惯性的，会干净地停在某个选项上。首页上的 demo 非常可爱，值得……转一转。😎Hayder

**长按识别二维码查看原文**

<https://detent.hayder.sh/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=94a603cd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwOTP43AiaYoJrBHGHiaq78A1XNKssKCWwD1tgFpo5cichfOC1v8vzDuRDoWSykURqSfNEPEo9EyoVibGS17eERYz5y1Fs1fICWajE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0396df78&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfyOIrG6S0wxbnS3iceXGGWE7zkJ57Sa8Nbtvdteuejlbibk4PjGRFpM876Z7zibWE7jGu8vvlDRuibmb2C3k4JSxb042W3mRq3gSko%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

📢 其他生态

* Next.js 团队正在试验 Switchyard，一个由 Go 驱动的服务器，位于 `next start` 之前。目前它只是把请求转发给 Node，但计划是把路由工作从 Node 移进 Switchyard。如果你自托管 Next.js，这值得放进长期观察名单。

  **长按识别二维码查看原文**

  <https://github.com/vercel/next.js/pull/101695>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b58b8c91&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyicgiahfMkgZAhFWSIKnXtePhSqJcfYeW5iahP8haBTbd9tT7bRiatlmnfgM5OFOx4o0mC0Wzj9lhQwrrehfhangfgOgicQARabPno%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Solid v2.0 现已稳定。Async 已成为信号图的一部分，服务端函数也移入了 core。此外还新增了面向编码智能体的诊断能力。

  **长按识别二维码查看原文**

  <https://www.solidjs.com/blog/solid-2-0-the-long-hold/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=585815fb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxhfFqlrreiasXnodWUUSQZTDZ7yeNurafooEIzIyFaoxy9vu8k7lz58XNX5E8FFN7bhGujj04efMeOdLnzly0M32Iiawl8qS8d4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 如果你想加快 npm 包的安装速度，vlt 的 registry 镜像提供的元数据少得多，能让干净安装提速 20% 到 70%，而且现在已对所有人开放，无需账号或 token。

  **长按识别二维码查看原文**

  <https://www.vlt.io/blog/registry-metadata-70-percent-smaller>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=13f62a7c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyp2hNibIqmcKA00ldDfmAyOIFnBKwt4mQexdJmxichjKttaeM1GqCoicWJFmbSL5a2aF7wMDwqZhQyCKYVWDMYHO48SyAD1Gkw8Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🐘 PostgreSQL v19 终于来了！ 如果 Postgres 是你技术栈的一部分，我们的姊妹周刊 Postgres Weekly 本周对它做了深入报道（欢迎订阅！😅）

  **长按识别二维码查看原文**

  <https://www.postgresql.org/about/news/postgresql-19-released-3449/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f8578fcf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwjqbxcHeXicbjgfN3iconzaLaTl3kc6dugty2NuAHGKGq7tWEgoNPyfT1tiaAbdlfRWxhRuV40EFR3IU5RHO8UsSkAcmaibrymVfE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* npkill v1.0 不再只清理 node\_modules（`npx npkill`）—— 现在它还能清理 `.next` 与 `.turbo` 之类的构建产物与缓存。

  **长按识别二维码查看原文**

  <https://zaldih.com/en/post/npkill-1-0-0/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a10fc52a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwGTTbYvibCYoiauU4gYZ9HyPxEMxPcjXUAV5OxprgfqATGM02zKMrUHqlicKoicYlvS3W0P9rkibdwXmXZAH66L2ELTp6bQqycIAt0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **Recharts v3.11** —— 这款备受欢迎的图表库如今带来了基于 context 的主题与无障碍的填充图案。（上方配图）
* ⚠️ **React Router v8.5.2** 与 **v7.18.6** —— 升级到其中任一版本，即可获得覆盖七项安全公告的修复，其中四项被评为高危。
* **You Might Not Need an Effect v1.2** —— 一款用于标记不必要 `useEffect` 调用的 ESLint 插件，如今能「看穿」常见的第三方 effect 包装器。
* **ka-table v13.0** —— 这款轻量的 React 表格组件如今是一个可用键盘访问的 ARIA 网格，并新增了固定列与列的虚拟滚动。
* **Redux Toolkit v2.15** —— 现在每个 store 都会拥有自己的 RTK Query 运行时，修复了长期存在的 SSR 与测试隔离问题。
* 📱 **React Native Bottom Sheet v1.0** —— Software Mansion 的底部抽屉组件正式稳定。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=4a64cf80&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550664%26idx%3D1%26sn%3D9d00f61295d6f3c7b6924eec38d0cd82)
