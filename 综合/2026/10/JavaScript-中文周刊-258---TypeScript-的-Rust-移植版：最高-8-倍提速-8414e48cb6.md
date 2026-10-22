---
title: "JavaScript 中文周刊 #258 - TypeScript 的 Rust 移植版：最高 8 倍提速"
source: "印记中文"
category: "综合"
score: 66
published: "2026-10-22T18:43:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550267&idx=1&sn=5331a723f37fd10767bba8ab803f1cb1"
tags: ["tsrs", "TypeScript", "Rust移植"]
---

# JavaScript 中文周刊 #258 - TypeScript 的 Rust 移植版：最高 8 倍提速

JS中文周刊转载Cloudflare与VoidZero推出TypeScript的Rust移植版tsrs，称最高8倍提速。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550267&idx=1&sn=5331a723f37fd10767bba8ab803f1cb1)

## 内容

原创 印记中文团队 2026-10-22 18:43 内蒙古

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5d94df31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfxaU6MfMSuwUAeYMTm7M7WWS7ZvRzcPXXFSzvImS7EWxLn4TN1eoIK3B1C3ZFBqup2meG1makJ1cvFWfib1cOPBrjBCar21ftics%2F0%3Fwx_fmt%3Djpeg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=53f32b75&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfxthoywoYyqQVdMJibZqC7W9bR0iaL7UUht2ibHg7M0ThM5MY7R7kuF0O5VWQuKnIluwnOYCbyj3te8m6jPXekAUbN8dFtSV5iaCLA%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：Cloudflare 与 VoidZero 联手推出 TypeScript v7 的 Rust 移植版 tsrs，基准测试称最高可达 8 倍提速并能在 WebAssembly 中运行；ViteConf 2026 完整回放公布，Vite 团队的 Void 开源；如果没人再写 Web Components，它们的未来何在？

> 编辑：TimLi

🔥 本周热点

**tsrs：Cloudflare 与 VoidZero 的 TypeScript Rust 移植版** — 基于 Rust 打造的 Go 版 TypeScript v7 编译器移植品，在TypeScript 团队的一些参与下完成，并正并入 Oxc。基准测试称其速度最高可达 TypeScript v7.0 的 8 倍，并且能运行在 WebAssembly 中。虽属实验性项目，但 `npx tsrs` 已经可用。Chen, Mitropoulos and Nakazawa (Cloudflare / VoidZero)

**长按识别二维码查看原文**

<https://blog.cloudflare.com/typescript-rust-port/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e8b88b46&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyqNTCY5Kqf6ibNaZfgDyBusWYmDBoLicMDpDuN2Km5cvG2z07qkD1ibZOg6nv6yRtBCDNtdd35sabJs6sVfAHuf3J8ph9BTloiagw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 这个移植项目由 Max Schwenk 发起，代码由智能体（agents）代写，他在这里讲述了完整的故事，包括他是如何把公司的类型检查从 80 秒缩短到 7 秒的。

**长按识别二维码查看原文**

<https://building.owner.com/tsrs>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6c4be8e8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwOr4ggEYEibg30ic2SweJlCHhiaOVGOSGgCGttKVrDlnxticGsiaJ3SX4nd9xOQNsYcssHlbskuIodEsjobJJvT46KPAOJEkLicXVHw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**感谢 Deno：竞争让 JavaScript 持续前进** — 上期我们报道了 Deno 加入 Cloudflare 以及 Deno 运行时的未来。Darcy 认为 Deno 极具价值，因为它（以及 Bun）让整个生态变得更好，推动 Node 和 npm 主动吸收了它们最好的想法。Darcy Clarke (vlt)

**长按识别二维码查看原文**

<https://www.vlt.io/blog/competition-keeps-javascript-moving>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2e01f2f1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyuPCwPyDxwX6MxeaLNMMGIIP3EYcibqXvccahA1cH1vdams2MwyGcrxceCJS8E6ZfReEQS2Z1S5Cx2ibeIs5uvjZn9nsfZicmFs0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* 🔒 Next.js 已修复两个严重 RCE 漏洞：一个在 `use cache` 函数中，源于上游 React Server Components 的缺陷；另一个在图片优化器的 SVG 处理上。请升级到 v16.4.1 或 v15.5.28；公开的 PoC 已经流出。

  **长按识别二维码查看原文**

  <https://nextjs.org/blog/nextjs-security-update-october-14-2026>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c9bc5a8a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzHAa7z9oFCibeSibbj8nAjKclh5Bd1RZ7GccgArWTibibEFAYN4qbicicBLTVK5LlSDTDobia7Wm78xJkv4HyFAvicfsiajt532ccTJia64%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🔒 Node.js 安全发布将于明天推出，覆盖 26.x、24.x 和 22.x 三条分支，其中最高危的问题被评为 high。

  **长按识别二维码查看原文**

  <https://nodejs.org/en/blog/vulnerability/october-2026-security-releases>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5f2eb98f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzxeUsR1rA85gGRc6hXbyLexyo4S4rpiaSO0sYXeWRuqicfmnVutQQoOvvEBPiazgBicdSw3tjUChZGATzxTpicYndqvyQPFWp7MKa8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Bun 提前编译 JavaScript 的能力几周前做过预览，如今已有一个草稿 PR可以生成不含 JIT 或字节码的二进制文件。

  **长按识别二维码查看原文**

  <https://x.com/jarredsumner/status/2104739495895781679>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=807cebc5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzAERMP1ibrchoANNFrg5RJJ5Gt787iatMZQ2AS8oZ4LGmcGQjbv8HO2Isrvxcn0CFlgzOGUEJKK2Sfibnm5ia2lbRb8O9vE7Jr9VU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

**美化之后变成「贪吃蛇」的俄罗斯方块脚本** — 你可能以为代码美化器和反混淆工具至少会保留脚本的**逻辑**，但并不会。本文展示了这类工具中的语义怪癖如何层层叠加，把「清理」后的输出变成了另一个程序！Robert Vähhi (TrustSig)

**长按识别二维码查看原文**

<https://trustsig.eu/blog/javascript-divergence/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b008651d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyTls63pHCtcU4kNenTUc9GhqR5CFe2Hdb76dkXc7GnYRG1oluPzic0A2VQ6RHjTdd7a1ocU3QPlne8WagVfTcMwNq0wZEIhgMI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**如果没人再写 Web Components，它们的未来何在？** — Nolan 多年来一直在构建并为 Web Components 辩护，因此这篇深思熟虑、又略带感伤的文章颇有分量。Nolan Lawson

**长按识别二维码查看原文**

<https://nolanlawson.com/2026/10/19/do-web-components-have-a-future-if-nobody-is-writing-them/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b14ae675&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwTWL76ztHxn9xxKx4XKbrkmyg0XdGxryPtSDa9AIZsS80Y45P7pjAqiaoUh2vkVdjmVTrrC7VEYdT6ibZXg5IzbJiaErc4lvNNiaM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📺 **ViteConf 2026：完整回放** — 上周的 ViteConf 带来了约 30 场演讲，包括 Evan You 关于智能体时代工具链的主题演讲，以及 Vitest 5、Vite DevTools 和 Oxc 即将推出的更快解析器的进展。整整 10 小时，但评论区里有一份「英雄级」的时间戳清单。ViteConf

**长按识别二维码查看原文**

<https://www.youtube.com/watch?v=PfyIEgLzNYI>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9cd7e86b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxC6cXHLyiaNFW7BqeCRHUgCxwM1aFyvDwRXEdHqWxXwDD7JWS2baib8zASP02X9ATnnZ17iciajdiaymG6MXjic7l5F3H13icMpCt7CI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 其中一项重磅公告是：Void——Vite 团队的全栈 SDK 与部署平台——现已开源。

**长按识别二维码查看原文**

<https://blog.cloudflare.com/deploy-with-void/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d3c9b12e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfy31nghMzVD1uMDQc3GbXJZ7RNEwpMptazLsA6KpK8WDy1HAkia73VukhV4XR1vW6wtCniaNwUHwMicyzSjmAwiatQvicXuKLvMpa6k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**如何用 Proxy「忽悠」JavaScript 程序员** — 作为 ES6 的一部分引入的 `Proxy` 有大量实用场景，但也能让对象表现出奇怪而不可预期的行为。文中附有可实时编辑的示例。Bryan Gillespie

**长按识别二维码查看原文**

<https://www.bryanpg.com/articles/pragma-twice/proxy.html>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b351b431&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwZepjE7dXXRqOmNdQEaL05q869R1BjhdASFSMz5YTchCoibGnOsRibiahA70yMzmTDUzAwLh0uZHuueymdkpbniaibyt4UE1W0A75Y%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Miro 如何把 70,000 个测试从 Jest 迁到 Vitest** — 一个跨越 800 个包的 monorepo 中迁移约 70,000 个测试的故事，其中大部分繁重工作由 AI 智能体完成。Sergey Nikitin

**长按识别二维码查看原文**

<https://nothing-else.blog/blog/we-migrated-70000-tests-from-jest-to-vitest-yes-in-2-months>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1f3a5833&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzZSkxoyibBIMqTSzXNEZBSR9EPo2w3oBuPlzksPMxdHAYGDKHM89ibJ9pia6KDymf4Ek2BXc3VLdnxQas6L9iaE4xoTWTOgWmLFJQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **升级到 Zod v4 让我们的 Worker CPU 减少了三分之一** —— 每天解析 1 亿次场景下的 Zod v3 到 v4.5 迁移记。Chris Arderne

**长按识别二维码查看原文**

<https://trigger.dev/blog/zod-4-got-rid-of-a-bunch-of-cpus-for-us>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=462c6c4b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyS6JZu5LtMmdiaPcy3kNFxE8VJOGAXjfEQW72CYRAlNzcKm8VEkydFvu4A7x9SgbZ058MOg5WfYiaznibu1LzIjwkFeHNPFGeibC8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **把 `replace()` 当作迭代器来用** —— 一种借正则回调做副作用的老写法，并与多种替代方案做了基准对比。Eugene Lazutkin

**长按识别二维码查看原文**

<https://www.lazutkin.com/blog/2026-10-13-replace-as-an-iterator>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=272f3a20&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzQ7huR41SBNS8OEeQRuPLcvoc95xPicy21KKphgIPaOtNvFaUXuRNUeTRpBtojPcaWia69laZNCzBLcKWWd6yWN1ZhmQfgEibaRA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **递归已死，HTML 终结了它** —— 亲手体验 Chromium 实验性的声明式局部更新提案。Dave Rupert

**长按识别二维码查看原文**

<https://daverupert.com/2026/10/html-recursion/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=751f7f4a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyAQrYUPVc3OwVhRDIUwuqwhP2wkGx625iaCQK3QyXaktN2Vib8Aec5JSTjwH4ohzpNEH12lP4e6icVFkyTUp9mKCKD7ojRyt83sQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📺 **NightMonkey：把 JavaScript 提前编译为 WebAssembly** —— 一场来自 Wasmtime 工程师的时长一小时的 VMIL 2026 演讲。Chris Fallin

**长按识别二维码查看原文**

<https://vimeo.com/1234257957>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b9521bc9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyqqtbNHaCseDQdU3zUpF4VWzz3uESBsXIFMrU2G6KcoG1Ba1RCvfM7thodql2GcT8sgebichFOL0YDQSEDqUxPib8MCMAyxUx4w%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4438213d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfydAEGxOpVD88MslsUrort5eW4JC2MxG9xHYPxckT75QflXuTmbH9ia0fAib3ibc1Un17dLd17ha5ksx5Ot2mEZ2D58DuzhmM1Lgo%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Maplair：一个开箱即用、可摇树的 Leaflet 分支** — Leaflet 的一位贡献者将其分叉，自去年以来一直处于 alpha 阶段，如今卷入了 Leaflet v2.0 的工作成果，外加旋转、全屏、搜索、热力图等功能——而且全部支持摇树。Simon Legner

**长按识别二维码查看原文**

<https://maplair.org/2026/10/19/maplair-4.0.0.html>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c43e638d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzaXQMf2aYXIFicZuciarDDWraneWQUXuEIezmibNHvsr8x7Y4iaejzsQA3VWcDSibfovFPGiaOxQKuonibYlDyeCh2bpv8uiaWUAaleLA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 同一天，Leaflet 的作者发布了一份坦率的更新，讲述了他在乌克兰生活的经历，以及推动 Leaflet v2.0 发布的计划。

**长按识别二维码查看原文**

<https://github.com/Leaflet/Leaflet/issues/10435>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=835ee117&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwXnuoHVvdZhM69Hk2Z0KI5LD9KN4b3MzYFdMT6mnNaDm8sicgJPZJsSfXNhtTrdian0UHmCjAd9wg7uPZNMItZQiaKlDicQfYQ764%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Chartist v2.0：轻量级 SVG 图表库回归** — 这个诞生于 2014 年、以 CSS 样式的 SVG 图表库曾「在近几年里日渐式微」，如今带着可组合的 API、服务端渲染到 SVG、终端图表卷土重来，折算后一张折线图仍只有约 12KB。为 1.x 用户准备了迁移指南。Gion Kunz 等

**长按识别二维码查看原文**

<https://chartist.dev/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0dc49fd5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfyia2wbOEic8OJEOXueaeZjCUKIwibOpztmaFdvsXKOvy9rOVxK05a4N33lTjXwibUjacBJKfMZOFhBxibDh5vTbkGibfFBekTpzoktY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Pele：把 Mermaid 图表渲染成轻量、可换肤的 SVG** — 零依赖的 Mermaid 图表语法渲染器，支持响应式布局，输出的 SVG 可用 CSS 变量换肤。体积约为 Mermaid.js 的六分之一。去 playground 试试。Steph Ango (Obsidian)

**长按识别二维码查看原文**

<https://pele.run/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f164b6dd&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfz5T2naAcNZNuZZt1JdCt4jCsWue7StlDPh3vicsdMlndF2922xFDe4YBFMcGZHVqC8B5eXlSdL4RqZDfhpjCiaOo8x1HmKWt7Y4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9f6128a2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfzgHx1RObicT0MbSdlicO3KLIyazzRp0QwszSdVPc63bml5Mydxe4uqyUNcOeDpbKuJEVJWGbaGKdQD3GibDgbLxhoMr48WqJEzIU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**`<rich-input>`：带 GitHub 风格搜索过滤器的富输入框** — 一个 GitHub 风格搜索框的网络组件：自由文本混排着自动补全的 `key:value` 过滤条件，并在原地高亮显示。Bramus Van Damme

**长按识别二维码查看原文**

<https://rich-input.netlify.app/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=34198e17&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyunYUWWjGKiaSzy2LOmvNHiaRy98cnichjgbHXsibD1ZPT3d3r2njNiclQSSw4zVibRGSmbiaXcwLyAPibIwezawnw2uKJxWsBHRcNsLw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5fb1b488&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfwbYczmicnyE9H9FVndibb1AWJCicFeHQdP6mianxIE2UxicMju8Z8YuZh4GhmO0cHicAbTk6FINrHd1UcNQ1ktn9uDj00lQKqbzvbias%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

* 🖼️ **JPEG XL：** 这款现代图像格式现已得到所有主流浏览器的支持，Firefox 158 是最新默认启用它的一个。Jake Archibald 在这篇详尽的评测中将其与 AVIF 做了对比。让我惊叹的是它不到 100 字节就能渲染出的效果。

  **长按识别二维码查看原文**

  <https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/158>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=669cb7c3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwHurRReZ7akicPvMDSMq2UgrRdoWia02ibia6w8TsJousEwSKL0dYB0FJUvY3YHV8dgkAic7AO6vucDwuYEsFDbX4nTC0dQgep6fibU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* **NodeConf EU 2026：**▶️ 最新的 NodeConf EU 演讲已经上线，其中包括 James Snell 关于每个运行时都应支持的通用最小 API的论证，以及关于 V8 堆内存管理和 Emscripten 与 WebAssembly 的分享。

  **长按识别二维码查看原文**

  <https://www.youtube.com/playlist?list=PLHJJhUxJCR0c>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d3bd9580&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxc2GY3oBfHLwe0Nf80RntjVEibAQ4fV29535LoISH1pxMVmv9TYhv3HkW2aPqiaUUwcjM0VC1jpxINIuwbXcWlDvJEDnjBicmD2E%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* **一个新的社交网络：**/dev/null 是一个面向开发者的、类似 GitHub 的社交网络，从零开始只用 48 小时搭建完成。它已经拥有超过 8000 名成员，其中就有我。到目前为止玩得很开心！

  **长按识别二维码查看原文**

  <https://dev-null.sh/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0d4f65e6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzS7wzBGrYyFKeQyTr2C1ibao0HHxGTvgXZ8CrwCYIjGtT2a1YeIAdrN0Bye2jhqxxL9QM7uIcPMfdGV3oU9yjQQanE6iacakOWI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **Node.js v26.12.0 (Current)** —— v26.12 现在可以同步加载大多数 ES 模块，并将配置文件标记为稳定。
* **Node.js v24.22.0 (LTS)** —— 新增 `util.throttle` 与 `util.debounce`。
* **Astro v7.4** —— 为 `astro build` 新增 `--timings` 标志，用来查看构建时间花在了哪里，并支持跨工作线程的实验性并行预渲染。
* **React Router v8.5** —— 弃用自身的视图过渡 API，转而支持 React 的 `<ViewTransition>` 组件，并新增实验性的「纯 API」模式。
* **Pretext v1.0** —— 无需改动 DOM 的多行文本排版。v1.0 移植了浏览器自身的断行算法，让结果更贴近实际渲染效果。
* **React Native v0.88** —— 新版本发布。
* **Elysia v2.0 RC** —— v2.0 候选版已至。
* **ESLint v10.13** —— 常规更新。
* **tsup v9.0** —— 打包工具的大版本更新。
* **Vuetify v4.3** —— Vue 组件库更新。
* **Chokidar v6.0** —— 许多 JS 工具链背后的文件监听器。重写后会先与磁盘核对变更再上报，以避免在一连串编辑之后出现多余的事件。
* **Happy DOM v21.0** —— 纯 JavaScript 实现的无头浏览器环境，颇受测试场景欢迎。默认会阻止样式表与 `iframe` 的加载。
* **p-queue v10.0** —— 带并发控制的 Promise 队列。现在零依赖，并实现了 `EventTarget`。
* **Paper.js v0.13 与 v0.14** —— 基于 canvas 的矢量图形脚本框架，多年来的首批重要发布。官网还附有演示。
* **LittleJS v1.27** —— 零依赖的 HTML5 游戏引擎，如今也能做 3D 了。
* **Skia Canvas v4.0** —— 基于 Skia 构建的 Node 版 Canvas API。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=1ec809a2&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550267%26idx%3D1%26sn%3D5331a723f37fd10767bba8ab803f1cb1)
