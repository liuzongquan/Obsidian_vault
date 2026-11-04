---
title: "JavaScript 中文周刊 #260 - 12 种 JavaScript 技术栈构建同一个应用消耗的 Token 比较"
source: "印记中文"
category: "技术工程"
score: 62
published: "2026-11-04T18:21:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550447&idx=1&sn=5d25695488f6bad3325a582aace09865"
tags: ["Claude", "JavaScript技术栈", "Token成本"]
---

# JavaScript 中文周刊 #260 - 12 种 JavaScript 技术栈构建同一个应用消耗的 Token 比较

JS周刊第260期，含Claude在12种技术栈构建同一应用的Token成本实测。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550447&idx=1&sn=5d25695488f6bad3325a582aace09865)

## 内容

原创 印记中文团队 2026-11-04 18:21 内蒙古

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b979dca5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfxCTVjfRPCNGas4SNLTppWJOhlUFhESBKuUdFH6mBibtz8tWcwydyicsYZU9FLW0xxpKq8pRuQydDzGL6AHXLnBO3MYMAWic5qt4k%2F0%3Fwx_fmt%3Djpeg)

本期看点：实测 Claude 在十二种 JavaScript 技术栈上分别构建同一个应用消耗的 Token 对比；npm 的抢注域名过滤器误伤了 `estee`；可以「随处挂起」的 JavaScript 引擎 djs；Handwired 把 JavaScript 编译成神经网络；AI 时代该如何招聘初级工程师。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ca97f046&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfzcobNR6zfgLE73Z9Us7lypVCEEnUIxUOKUZicpkCdu3YWD9ia7dq7Tr6Mh92c0KM2NKiaOcLTicCysiaICA0tEH0BemjzuY7SyPr2A%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：实测 Claude 在十二种 JavaScript 技术栈上分别构建同一个应用消耗的 Token 对比；npm 的抢注域名过滤器误伤了 `estee`；Armin Ronacher 打造出可以「随处挂起」的 JavaScript 引擎 djs；Handwired 把 JavaScript 编译成神经网络；AI 时代该如何招聘初级工程师。

🔥 本周热点

**Claude 在十二种 JavaScript 技术栈上构建应用，究竟花掉了多少成本** — Nolan Lawson 让 Claude 在十二种 JavaScript 技术栈上分别构建同一个应用五次，以此检验「某某框架更适合智能体」这类常见论断。不同运行之间的成本差异相当显著，而 Gautam Parab 发现，绝大多数框架两两之间的成本区间都彼此重叠或刚好相接。

**长按识别二维码查看原文**

<https://nolanlawson.com/2026/10/28/the-ai-cost-of-javascript-frameworks/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=81d35937&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwf5pFxpkS44Uc7qIyYGHWaGtfU6oYMharVzWOddBv4dKka7geYeqyQN3kRX6AKUKkciaeoX5zDsWiaErsQ1meoBj8xialXl7mqTI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

不过，更清晰的分歧出现在「发往浏览器的 JavaScript 体积中位数」上：Astro 为 0KB，Hono + htmx 为 18K，SvelteKit 为 36K，而 React Router、TanStack Start 与 Next.js 则落在 115–142K 之间。既然你已经「彻底放手交给智能体」，Nolan 反问：那何必还守着自己当初写代码时选定的那套技术栈？他的基准测试已放在 GitHub 上，欢迎自行验证。Nolan Lawson

**长按识别二维码查看原文**

<https://github.com/nolanlawson/agent-framework-benchmark>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7d0fbbc8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfy2qKhMbIZuZULEpNNykPeIiaOdFb5bNiaWibVRcYBfvL2HZ41WVHFxib6c2PSJSC3SO4ficM38JzvicCc2gGM1g2iaxQew6WIEpMibnmk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**为什么这个指纹脚本在「制造生物武器」？** — 一次爬取各站点、收集 canvas 指纹示例的抓取行动（可以在 fingerprint.garden 可视化查看）发现了一种反分析手段：把 JavaScript 标识符命名成某些……**禁忌** 话题，再把提示词藏进不可见的 Unicode 字符里，专门让 LLM 拒绝处理这段代码！Veritas

**长按识别二维码查看原文**

<https://nullpt.rs/fingerprinting-bioweapons>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=932d72e5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxFYPD6pFmBzicV0971NWsmY0RNicQ9ZU6HUFTxwABoic3XxYBEDtQvtiaabNoqicNZEI0duDJFeXDG3G5JcRS8770CZBYST2Lg0JgY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 canvas 指纹是一种利用不同客户端渲染 canvas 元素的差异，来区分浏览器环境的技术。

**长按识别二维码查看原文**

<https://browserleaks.com/canvas>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=68bced84&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyzHLOiaxoiaKEYZfBYePPFBH3FM6knH8ZUraNTyBapy21TrIziaEeMKtCkY1T5ZOky1q2kTVLWxsLEbiaFEia5e4JYTguic67emwYg8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* 😄 Bartosz 分享了一种不使用括号和引号、却能生成字符串并执行代码的巧思。经典的 JavaScript 乐趣！

  **长按识别二维码查看原文**

  <https://blog.ikaes.de/generating-strings-without-parentheses-in-javascript/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5ed84c7f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyDKOeticoxSeIicVzyaXeicsj3OvuibSVOYBja6eeYBBTv4dc9gPsYSu2ibAdjqq33zRUlu8v2jbIV9jdJ2F8kmpGpV3nTqCVYLhjk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 📊 GitHub 的 Octoverse 2026 报告显示，TypeScript 已是 GitHub 上贡献者使用最多的语言（JavaScript 排第三），且约 44% 已合并的 TypeScript PR 中有 AI 参与。报告中还有更多内容。

  **长按识别二维码查看原文**

  <https://github.blog/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4f9efa29&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzMrQn5rdoLicnOSn0jsNYjzt5offu3Yu9CnAEaeDibsRMcYoicwDv3hjOoeF3vQyKQgjDsOBNlkicJby79libpM7FwLXsqZzlWcrDI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* GitHub Actions 将从 12 月 2 日起默认在公开仓库中屏蔽 `pull_request_target`，除非事件策略显式允许；11 月 9 日与 16 日会有预演。

  **长按识别二维码查看原文**

  <https://github.blog/changelog/2026-11-02-pull_request_target-blocked-by-default-december-2/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d2ef131c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwxpPOQsSwMszcVGVibRkHiaNQeONaTcOIMrjZpgbBhVKiaROWdMLO0rk5d7JW2XOiappwB66PVR5T5jGZz5opajppUwkqGgj8uCZk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Cloudflare Workers 现在原生支持 Temporal API，需通过 `temporal` 兼容标志开启，将于 12 月 1 日起默认可用。

  **长按识别二维码查看原文**

  <https://developers.cloudflare.com/workers/configuration/compatibility-flags/>#enable-the-temporal-api

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a53f69ce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyV3RyqSgicYckmmXynbsIN3ArBdjICtHGdnmkQpQWjT9hIWNRZoWY4EwrM2k1ftM9MFfb31k71vVzVu7e9Db9RwHoic9a1CiaWfk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=99f671a5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfwic2IEl2xXtrprLJQHBYx7z7J5N02WFRXwZ4JbRcyHbl9VXFFTfLsr1BQEPWKZveQ8sgQ0p8e0geKGa9ToA3qPGJGiaEuWVvUu0%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**「不，npm，这个 estee 不是 testem 的拼写错误」** — Shane 试着发布一个名为 `estee` 的 CLI，却撞上了 npm 的抢注域名过滤器；据推测，该过滤器会拒绝与热门包名编辑距离很近的名称。Shane Friedman

**长按识别二维码查看原文**

<https://smoores.dev/post/no_npm_estee_is_not_a_typo/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=75c3a9f5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxl4Piap1a0xa3azVicTRIiaoBgRkZOpIVj1FEicMCYPNWibAzicUXjA4NIzYiaPnI84CmiavGtQFw2KrvA8NNF9xnoic6HH1KlTw8Rjeos%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**瘦身 clarity.js：更整洁的代码 gzip 后反而更大** — 微软让一个智能体在其分析脚本上跑了 50 多次体积实验。最大的收获来自去掉 `import *` 命名空间对象，而那些「好实践」重构——比如把辅助函数抽出来——反而让 gzip 后的体积**变大**了。Manu Nair (Microsoft)

**长按识别二维码查看原文**

<https://clarity.microsoft.com/blog/how-we-made-clarity-js-smaller/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=de0e5850&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxkD11j4n64nOHVkohUAibfAjBBw6GZhnicFxWWhPd1ZKfjV45IsnEfvks5yJzxc0Spn5vjIVw2WdrfdKGOmpy5ibFyvaMEhTp4EA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**「在我们公司，任何东西都得满一周才能安装」** — 近来的多次包劫持事件都在几小时内被捕获，于是 Bruno 所在的公司规定新版本必须等上一周才能发布。他解释了这种做法带来了哪些问题、冷却期挡不住哪些攻击，以及主流包管理器的相关设置。Bruno Jurković

**长按识别二维码查看原文**

<https://brunoj.com/nothing-installs-at-our-company-until-its-a-week-old/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=387d5996&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwDIrQVoBhbUPQOsQbxVEic44U8L1xlF02CBnF6YNyu7j5A9jOicgvcKHKj02vvelvOboWgia7daKYTnzE0UDeJAhKJwSuyw3IweA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**给十套设计系统做性能体检，再把慢的那些修好** — Den 测量了十套设计系统（MUI、Ant Design、Ionic 等）打开一个 249 项的下拉框、勾选 100 个复选框时的表现，随后对慢的那几套做性能剖析，找出原因。Den Odell

**长按识别二维码查看原文**

<https://denodell.com/blog/design-systems-should-be-fast-by-default>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=307cd631&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwq5NT8jEHR0mEk3JcQoXJibYC7CYjCbz1c5CzMXmuHWOvXI4xEQTB95pOQByIia18hQAJ4ARB238JrShuibFRqCSeibODxibjaBa0o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**在用 Bun？Dependabot 看不到你的大部分依赖** — GitHub 的依赖图并不解析 `bun.lock`，因此 Dependabot 告警只覆盖直接依赖。Nicolas 给出了一些改进建议。Nicolas Charpentier (Shortcut)

**长按识别二维码查看原文**

<https://charpeni.com/blog/the-bun-dependabot-gap-dependabot-alerts-dont-see-bun-lock>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=414e60ab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfw9ZEV3Rb6rU824Eg8gF6ZbICx6gRyTcKkicLZ70zHx0dF9P9CIYiaZu0EiaXkBsByrlSwYQ9vRysEOvAPXQLLqDftLNibbRuwyaKI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **检查空白字符到底有多难？** —— 为什么 Java、Python 和 JavaScript 对「什么算空白字符」各执一词。Sergey Tselovalnikov

**长按识别二维码查看原文**

<https://serce.me/posts/2026-10-30-how-hard-is-it-to-check-for-whitespace>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e0b8609&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyBjz1V3yCELoqX5qZEsK4TERGQy1AGwwic0ZCicsbxf2MpSZ0soLyoO1HMc2lsNrfy0qtOGJ3iaS0vgT86EGLmJ2jn7TYRNZ2Cw4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **一个提案：AI 时代该如何招聘初级工程师** —— 这位 npm 联合创始人认为传统的编程面试已经走到头了。Laurie Voss

**长按识别二维码查看原文**

<https://seldo.com/posts/a-proposal-how-to-hire-junior-engineers-in-the-age-of-ai/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3132e9c8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxoqNS0vOMUbJFrqQlaAFYmNelO7og6VypGpxRr4FJChpwdOnzx21Gj5mMvlFn8IHRPicUU83bWYZ6Kg0P0xAl9icKswJoiaxXiccM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **如何在 350 字节内让 `postMessage` 具备类型安全**Pavel Grinchenko (Evil Martians)

**长按识别二维码查看原文**

<https://evilmartians.com/chronicles/how-to-make-postmessage-type-safe-in-under-350-bytes>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=488cb023&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzkVD079EETlMW5P5lr0eRFQmmYZAN5DatB9aqoD1FdbfKmNsXmDe9nNUsjXSOxYvtYcezsMgumhn2aDx8ib4EHbFDlC2MSXpC8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **Web 承受不起 JavaScript 运行时的单一化**Kate Holterhoff (RedMonk)

**长按识别二维码查看原文**

<https://redmonk.com/kholterhoff/2026/10/27/js-runtime-monoculture/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f9374ba3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfymMhymXXDbgAh5eice8cbyLiaDUCZmxxV78FPb5ibXLeiaCHBjLe5eOP2J5oThz5KOJsCcL2P6c7R9xZOhmJZjHhqfwvDanPaNXWc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ea941654&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfx2XqQYC7mnxp5ACsiahdJoibSI9TlB6wj8pLdlmmha6tibpxPp1OassnmYu7uJlLK8jCbvbtD5yWOTEX5Yq3fyWkQeoq93tn7fAY%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Handwired：把普通 JavaScript 编译成神经网络** — 来自 Pretext 作者的又一款脑洞之作：一个把 JavaScript 编译成由 ReLU 与矩阵乘法构成的精确网络的编译器，可直接在 GPU 上运行。演示包括一个 130 层的「迷你桌面」，以及在 10 万份 JSON 文档上的 WebGPU 搜索。Cheng Lou

**长按识别二维码查看原文**

<https://chenglou.me/handwired/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=576e1b7c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfz7jibLW9Njr8g24wPMTARI0fsEYDb5LB4vpMiaSCYiasBffj4gFzh0qysjCK7WCF9bVBb5VaDKB9TNic68icz20ClmvbAmE0ibqzGco%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🌐 **x18n：为任意框架检查与维护 i18n 文件** — Anthony Fu 继任 i18n-ally 之后的新作：它会扫描语言环境文件与翻译调用，报告缺失、未使用和损坏的键，就像 `tsc --noEmit` 报告类型错误一样。Anthony Fu

**长按识别二维码查看原文**

<https://x18n.dev/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0b41e443&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyEV6g7XKK7qYib17WXFBwRPPBThib6eAwZvticbSj91fNySKxeNic19jNYNfZYQr0xN6KByyY2Z7FghBicLic3g7C774nAfguLQeTl4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**djs：一款「随处挂起」的 JavaScript 引擎** — 以 Flask 闻名的 Armin 打造了一款可在 WebAssembly 中运行脚本的引擎，它能对虚拟机的状态拍下快照，并在别处恢复执行——哪怕是在 `await` 之中。Armin Ronacher

**长按识别二维码查看原文**

<https://github.com/earendil-works/djs>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=59be1843&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxMRV976CT8AFwWMlOMAIVLjlib9xP8qCIKSQflyyE5sC1hQThexWjSpQZufQUDzypwKAtgicntiaI7vEBjtrugs4p3vxEPgqsC90%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**webframe：像运行命令行程序那样运行网页** — 指向一个 URL 或 HTML 文件，它就会在隐藏的系统 WebView 中运行该页面，把 `console.log()` 接到 stdout、把异常接到 stderr。无需捆绑浏览器，也不需要 Playwright。Jeff Lindsay

**长按识别二维码查看原文**

<https://github.com/tractordev/webframe>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d00eb8a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwce7XrqS8QvkGUL7Fs8dwnxW0YagEAwS1ObhZndVa8UicYS4vxuVDr4uRRbIrbQepOQiaYUrm6GAmnqZSwkXcyJJmhFzglBOSCo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9ae9556a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfygNMSyiaHX3VU1Z2puK6xwBzTpXBayfyeLF25MeVWgaa4jbSibv5OxZKGwicxXQIk525EXuc8nfo9CCzBLziao9gFDIqo0MYBbmHI%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**phoria2：一个小巧的 WebGL 2 三维图表库** — 一个零依赖的三维库，面向仪表盘与产品展示场景，API「一个下午就能学会」。页面上还有大量在线演示。Kevin Roast

**长按识别二维码查看原文**

<https://kevs3d.co.uk/phoria2/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7d73e070&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzjrViag28NKDQxBaK9lZKoXpVQlMVAu0ia1aNficwfPdkKBRxUGlFnZ0sN8PVBiawuQvu9zh5P4ACmd4TxHdf7iaPP2N3vE1zMgzHg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cfe35bb7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfwxWRzD7tuMVmEvZlH4pdHO0zOwv4cg0qqguM47IicyiaaPib4ZnHz5GtTpXtuWN3WibYxmryeg1wOW4ppQLWiawWalTk2icHSyiaWrTc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

* Chrome 157 今日发布，主打功能是 HTML-in-Canvas，可以把活的、可交互的 DOM 元素绘制进 2D、WebGL 与 WebGPU 画布。这项特性带来了众多惊艳的应用。

  **长按识别二维码查看原文**

  <https://developer.chrome.com/blog/html-in-canvas>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=62e102fd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwokIj3GXyAiax23sbMKziaTGjPSq1TzA6XdVxU95J6NSiabFgBbNzxhdBFdSiawoZkPGBFicNYL0Q5enGF80PMYmoeHeoxEiaYwMGKY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* ☕ CheerpJ v5.0 通过 WebAssembly 把 Java 21 与 25 带进浏览器，还内置了完整的 JDK，让你可以在一个标签页里编译 Java，并预览了团队希望有朝一日能跑起 Minecraft 与 IntelliJ 的全新 WasmGC 引擎。

  **长按识别二维码查看原文**

  <https://labs.leaningtech.com/blog/cheerpj-5.0>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=29be10ca&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzFKchcRLQRlIt9e1roG6kbNVAuHtDeM01LZVoTdrwgABLSqabHE0bhWickNicoFmUCOP57ibRt7Vd857rWBGHhOicXAibvf6SL3DjA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🤖 大名鼎鼎的「LLM 传声筒」Simon Willison 考察了用编码智能体构建浏览器游戏的世界，并认为 10 月正是智能体强到足以交付可玩游戏的时间点。

  **长按识别二维码查看原文**

  <https://simonwillison.net/2026/Oct/28/vibe-game-development/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=35a2b270&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfye1k9r61a9c7nBayic05WSu2IdQBo6yvgtfVib5b6Xn0aqicCXCHyYUVG8OfEn9gCExNz4OUQsf0YaRofTf8Nya8pHjj6W0Z05Zw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🕹️ 说到游戏……GitHub 的游戏创作大赛 Game Off 迎来了第 14 届，今年的主题是「SHIFT」。参赛作品需在 12 月 1 日前提交至 itch.io。

  **长按识别二维码查看原文**

  <https://github.blog/open-source/gaming/game-off-2026-the-theme-is-shift/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d828d5ae&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzHZgtZnPIEJqZegXgzicTI9PeHewFeu1LCCnOCZLbjyNtPq0xcAuaSEIDp10porm6FzxHHOrPPgpc1nqRO25gKibWrOsb5h7YCI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **Node.js v27.0 (Alpha)**、**v26.13.0 (LTS)** —— Node 26 已成为 'Lithium' LTS 版本线，而 27 是 Node 有史以来第一个 Alpha 版本。按照 Node 新的发布流程，每条版本线都会先经历六个月的 Alpha 阶段，然后才转为 Current。
* **Vitest v5.1** —— 新增 `--since-last-run` 标志，只重跑受你本次编辑影响的测试；另有一项交互式快照审阅功能。
* **Rspack v2.3** —— 这个基于 Rust 的 webpack 替代品采用了 SWC Next 及其重写的解析器。团队称构建速度提升 5–20%，峰值内存占用也更低。
* **Leaflet v2.0 Beta 1** —— 这款地图库十年来首个大版本变得可摇树（tree-shakeable），自带 TypeScript 类型，并移除了默认导出。
* **Effect v4.1**、**pnpm v12.17**、**ESLint v10.14.0**、**Nuxt DevTools v4** —— 四个项目同期发布了新版本。
* **Shiki v4.6** —— 强大的代码语法高亮器，现在装饰处理更快，并使用了压缩后的 Oniguruma WASM 二进制文件。
* **Preact v11.1** —— 新增的 `preact/compat/compiler-runtime` 入口，让由 React Compiler 编译的代码也能在 Preact 上运行。
* **Postgres.js v4.0** —— 这个广受欢迎的 Node、Bun 与 Cloudflare Workers Postgres 客户端迎来重写，并且转为纯 ESM。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=e4e70b20&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550447%26idx%3D1%26sn%3D5d25695488f6bad3325a582aace09865)
