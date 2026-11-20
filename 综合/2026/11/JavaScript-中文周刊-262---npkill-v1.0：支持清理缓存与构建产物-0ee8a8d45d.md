---
title: "JavaScript 中文周刊 #262 - npkill v1.0：支持清理缓存与构建产物"
source: "印记中文"
category: "综合"
score: 64
published: "2026-11-20T12:50:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550612&idx=1&sn=1b3b74f31d907f14b6da809244109332"
tags: ["npkill v1.0", "UI SDK", "Solid v2.0"]
---

# JavaScript 中文周刊 #262 - npkill v1.0：支持清理缓存与构建产物

JavaScript中文周刊第262期汇总npkill v1.0、shadcn与Vercel的UI SDK、Solid v2.0等前端更新。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550612&idx=1&sn=1b3b74f31d907f14b6da809244109332)

## 内容

原创 印记中文团队 2026-11-20 12:50 内蒙古

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=04b28939&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfye4HQ5sa4z5IuK5mL4MzEuRnLByclickUfibwKdgvYBY3diaODc84wNJdaFdFGAb28yiczRmu4ZvOPThlFbyLJvKFQaPjAtar75n4%2F0%3Fwx_fmt%3Djpeg)

本期看点：npkill v1.0 开始清理缓存与构建产物；shadcn 与 Vercel 联手推出 UI SDK；Solid v2.0 正式稳定；Chrome团队提议跨源存储 API 以共享 AI 模型与 WASM 模块；e18e 框架基准、跑在浏览器里的 Linux 微虚拟机，以及AI 在 Web 开发中常犯的 10 个错误。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=74d96487&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfxOjIWGURJ8Us8rd5RGoWPLNjIIXIySI0PxPFoXlV20Kv7SXvfianlnQm3cFLHgW37LicpKL1dVYY7prAXs2XZJiaqic88xkicJGIk4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点：npkill v1.0 开始清理缓存与构建产物；shadcn 与 Vercel 联手推出 UI SDK；Solid v2.0 正式稳定；Chrome 团队提议跨源存储 API 以共享 AI 模型与 WASM 模块； e18e 框架基准、跑在浏览器里的 Linux 微虚拟机，以及AI 在 Web 开发中常犯的 10 个错误。

> 编辑：TimLi

🔥 本周热点

**npkill v1.0：不再局限于 node\_modules** — `npx npkill` 一直是清理 `node_modules` 目录中无用文件的利器。两年来的首个版本把清理范围扩展到了缓存与构建产物（比如 `.next` 与 `.turbo`），并为 20 种生态提供了「配置文件」。如果你是初次接触这个工具，它的首页是一个不错的入门介绍。Juan Torres

**长按识别二维码查看原文**

<https://zaldih.com/en/post/npkill-1-0-0/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=33d84cbf&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfz1KRN5dHWfyLsGKAwCZXBfqH7q5GFHqJ2fl8Rl3A7GFTSd12944TOBnqYVR9FX34JRokEwrDyVm1Xia6yghYicGW2bhZtKdZgGk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**UI SDK：面向 React、Vue、Svelte 与 Solid 的无头交互行为库** — shadcn 与 Vercel 带来的新库，提供了 50 多种开箱即用、无障碍友好的底层交互行为，比如焦点漫游（roving focus）、输入联想（typeahead）、弹层与拖拽，你可以以此为基础自由组合出组件（支持多个框架，也支持 Web Components）。Vercel

**长按识别二维码查看原文**

<https://ui-sdk.dev/docs/core/changelog/introducing-ui-sdk>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=2611034d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzVtqyfkpOKy5V4wuU61yAMN0bOSpB83fWA8YgwOSmGza3UicmaKF6aSq9vyTWnRkMk0kiavBx9SqhxBnoYRMicyDnXYU1zr6kHV0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 用 shadcn 的话说：「你我需要的不是相同的界面，而是相同的界面行为。」这个思路意味着，比如让一个智能体按任务需求生成任意界面，同时内置可复用的焦点、键盘与无障碍行为。原话见此。

**长按识别二维码查看原文**

<https://x.com/shadcn/status/2121778646956343344>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9e114af5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfz2ZoibyMHlrtqBNy2Rib9revPiaVPkicG6RN6mibSyJMc692N289cWFr3HQhibVWt1PFiaMupjevwtTFbwqx9icSibE9uMWHPYr6M3ZicAs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* Solid v2.0 正式稳定，v2.0.0 已上架 npm，文档也同步更新。官方尚未发布正式的公告文章（除了此前的 Solid v2.0 RC 博文），预计后续还会有更多消息。

  **长按识别二维码查看原文**

  <https://github.com/solidjs/solid>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0d8cb309&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwTddpqA6dsJpqE2zf8ImrCPmqQVP7MzxmtTcYzkusFP247qa8ONGoTxpicRx4IKABsCTVusv3COvCe4lM4Ghgp5ndM2uXUhF8c%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Chrome 团队提议了跨源存储 API（Cross-Origin Storage API），让站点之间共享 AI 模型、WASM 模块等大型资源，用户只需下载一次。

  **长按识别二维码查看原文**

  <https://developer.chrome.com/blog/introducing-cross-origin-storage>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=edd4f936&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzryfeMKibeTXLuQVOZlhqJBTyt5wiaNItk87uElW4dJoxufQNIxIpfkMA0rcMYA7CaTjn2ib66zDNz2GfXppPqkNpMwJWnsg8WIA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 云端 JavaScript 托管服务 Val Town 即将关停，服务将于 1 月 10 日结束，代码则会在 2 月开源。

  **长按识别二维码查看原文**

  <https://blog.val.town/winding-down>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cab33f50&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzsRFMrVKQmtcKSDXWOyliavlIXialQvsbtaLxHHPfrb5r0ON0j1OibNCwpibcdPValrdPKs6mfSvcKAvSmiaK3ib78YItSqSYqAQRfs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Bun 团队发布了一篇干货满满的技术长文，介绍其开发中的提前编译（AOT）编译器究竟是如何工作的。

  **长按识别二维码查看原文**

  <https://bun.com/bun-aot-how>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=300f8248&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzKO9ZHRfcvcpF0FeCyfTmP7KIozDVBb3TRUAic0DqOxJV8ZJibRYamKq6OK9oiaCyKLn85LWAnoiaaic6kCB9bYIp2hpJeUTVEppVY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9aba4a4a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfweVIic8cRYgiaRIONLjTnBcsRBwJrFkoPe1A2dxeDVnVTL5hqbicNm5libXu7ib1cdiayb8A07NQ5PFGvicmIT0ye3xGgK37SuBvwaL8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**e18e 对 JavaScript 元框架的持续基准测试** — e18e 性能计划持续跟踪着生态中各框架的版本发布（比如 Nuxt、Astro、SvelteKit、SolidStart 等），衡量安装体积、构建时间到渲染速度的方方面面。这块看板是深入了解的好地方。e18e

**长按识别二维码查看原文**

<https://e18e.dev/blog/launching-the-framework-performance-project>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4ee1ed7c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfy6RpIPz33WZr7lZnx7ic81EHHXntrv5VmedfPLmrWXmCF1kW5lfgHsnhrJ0rw4zRdWiax0FTHR4cICTK0GXV7J65Z8oaNUvrCg4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**AI 在 Web 开发中常犯的 10 个错误** — Chrome 团队梳理了编码智能体在哪些地方仍在沿用过时的做法，比如手写焦点陷阱而不是用 `inert`、用 JS 弹层而不是 `popover`，此外还涉及 passkey 实现与 XSS 防御上的空白。对人类开发者来说，这同样是一份实用的检查清单。Philip Walton (Google)

**长按识别二维码查看原文**

<https://developer.chrome.com/blog/top-10-things-ai-gets-wrong-in-web-dev>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e6cb9a6e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzHDFRUBCyQxVKAY1LFiboibq3LNsAk4yIY1okG56kRbYuNXL8Fh6cQjoibay0I12wDzHbC0NibOd9Bv4NGXicHdz0hlIx0iaoVOh244%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**第三方脚本如何在各大网站上变成恶意代码** — 攻击者利用了 Optimizely A/B 测试平台上的一个漏洞，向终端用户所看到的页面注入了（现已移除）恶意脚本。Scott 的分析在 Zoom、BBC 与 GitLab 等网站上都找到了它，并说明了 CSP 是如何——也确实——帮上忙的。Scott Helme (Report URI)

**长按识别二维码查看原文**

<https://blog.report-uri.com/worlds-largest-brands-infected-with-malware-via-optimizely/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=61e23cfa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyVvdiaRXsl1wp9EhAmupAtWzhicxwj24Sn6LRh91ib3uZbxkOUvtxty2M4lI5FyibMoUuAjNsxib0Lpc4j5FxqTicX6w5iabajSV0JJg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 第三方脚本正成为愈发常见的攻击途径，Polymarket 的用户最近就吃了亏。如果你加载了第三方脚本，不妨复习一下 CSP 与子资源完整性；如果你提供第三方脚本，可以看看 Fathom 是如何保护自己的。

**长按识别二维码查看原文**

<https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e5a6dd08&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfywYIutMuDGwUmxr44VUWb8weetloAfFob6hW0vqQ0EUg07CTpeGTSzJY7iaPKT2kDqhiahMdIyoIeHic0gpBOkXtxrhNUEof4bWg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**借助一个 WebKit 缺陷，讲清 Promise 究竟如何被兑现** — 一个本该抛出异常的 promise，却让 Bun 与 Safari（两者都使用 JavaScriptCore）陷入了卡死。Alistair 修复了这个缺陷，并顺势解释了 `resolve()` 究竟做了什么，以及为什么 `resolved` 并不算「promise 的一种真实状态」。Alistair Smith

**长按识别二维码查看原文**

<https://alistair.sh/thenables>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=92f00a35&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwOSJ0wpOwEc3OqOwYYpzqgJNdOfalYCfvmTRt3KiamicIJc3kbUQM1tUUctDoniazwH8Tmtgc0V4KiakiaKuFWicPgsDoETAZCpibPug%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Web 已经足够用了** — 提醒我们：正是那海量的强大 Web 平台 API，让在浏览器里开发复杂应用成为可能——尤其是在 AI 减轻了把它们拼装起来的头疼事之后。Paul Ford

**长按识别二维码查看原文**

<https://ftrain.com/aboard-the-web-is-more-than-enough>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=19378ce2&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzY1o8dprica1pibDHlHUpaAEBjl724xMLpSt3KCCr9XG7pzwFStuDuIXp9vnmroVaw0H9sHDK2mHyNBibkXbkR4x85BSE6HbwxWQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**你的 JS 错误对象在骗你** — 为什么 `JSON.stringify(err)` 有时会莫名其妙地得到 `{}`？Gabor 带我们逐一走查了 Error 对象里到底装了什么，以及其中有多少能在堆栈、`cause` 链、worker 边界以及 Pino、Winston 这类日志库中保留下来。Gabor Koos

**长按识别二维码查看原文**

<https://blog.gaborkoos.com/posts/2026-11-12-Your-JS-Error-Is-Lying-to-You/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=49645371&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzribyFILgYN4y9RAXCMSl05yqVBjN7m5UO3npYBGicWfjZu7OtOWjEG7ic9uZzQXlykdVD61MNXZcZqicoibqHhokPhp6DeCUhVrLw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **一个函数里的 13000 个局部变量如何撑爆了 V8 的调用栈** —— 等等，这为什么会发生？原来它出自某个 OCaml 转 JavaScript 转译器…… :-)Jérôme Vouillon

**长按识别二维码查看原文**

<https://tarides.com/blog/2026-11-12-fixing-a-stack-overflow-shrank-js-of-ocaml-output-by-16/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e741bceb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxtRgGK58NG5WgtGZ5XdlRiaRmibyUjqsQAQLYvZr163QmLHsNnsmbvAn3UbrHw3YMzdFunrHmmVtw8icO7URoZsxAKfP4ib2O64sM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **借助元素选择器对 uBlock Origin 实施的通用 XSS** —— 利用了一条相当有意思的（且已修复的）`postMessage` 与 iframe 漏洞利用链。Smitty van Bodegom

**长按识别二维码查看原文**

<https://iter.ca/post/ubo-uxss/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5e5cd7e4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfy1lNZbd3H3YKlG8IicjcaeF5ZzrXPssYyyVVDicBVThMHREECCxFVcQf03BfGssicj5ANcre5KDT9k2cjbK80rM8duonfxQdYe1k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **三周内把 10144 个测试从 Jest 迁移到 Vitest**Daniele Rossino

**长按识别二维码查看原文**

<https://dev.to/subito/we-migrated-10144-tests-from-jest-to-vitest-in-3-weeks-the-honest-ai-assisted-truth-527>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=921dbdda&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxXaAia5PEQvjzlMsibxVibNs2BkJOKa6ZH4EXUnByLKro9rIfo28HLGdadJJnibXFP8H4M8n26voy2FoardnQEjicLWgCav6qLVulk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=08bf3057&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfzWdFicmY0LLuWAYnK3qVIa8luSJjo2KNFrR1iaY5OgBOYq2yTPWA5siaUicuMdpRZeezsyYfdc0pmEH3IDTVLsa0RZLuiaVXu214z8%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**BrowserPod v4.0：跑在浏览器里的类 Linux 微虚拟机** — 一个由 WASM 驱动的沙箱，让 Node、npm、git 与 bash 直接跑在浏览器里。此前它是一项按量计费的服务，v4.0 起对任何用途都免费——当然它并非开源，且需要通过他们的 CDN 加载（不过无需账号与 API key）。Leaning Technologies

**长按识别二维码查看原文**

<https://browserpod.io/blog/browserpod-40/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4eb0e3e0&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfy0v1OvYew6JCAkk50qJbpUKU1iaxbw1X6xtlciceKz1CXVUiaAM9g5ZTZFgn0x2XiaPatricpoqzl8wbrNMkxRkOuo1zjV4fwOvQW8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 再往深挖一层：Nitro 作者 Pooya Parsa 把真正的 Linux 内核编译到了 WebAssembly（仓库）。在现代浏览器中不到一秒就能启动到 shell，也可以通过 `npx unkernel` 启动（小提示：用 `halt` 退出！）。

**长按识别二维码查看原文**

<https://unkernel.dev/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=584ff5e8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzOaJaYHcoCWN6ENyuicHC7y4buAXxL0Xro9fcue92KCia5NKUFBbjvG1ib6512VzpvWibOQqMgatzKnkdndiazaaC2AVS8mwUZTv5o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Kitesurf：Cloudflare 的浏览器引擎现已开源** — 这是一款我们在八月介绍过的、面向智能体的实验性浏览器。它大部分由 TypeScript 编写，在 Workers 的 V8 isolate 中运行 JavaScript，并把 Rust 编译成 WASM 负责布局与绘制。它没有 Chromium，而且可以用 Puppeteer 驱动。Cloudflare

**长按识别二维码查看原文**

<https://blog.cloudflare.com/kitesurf-open-source/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=84f92894&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxYSlyoRzjOvFbU3YxLCFXt202alA3vurxuNZmlib5rqicyDh12mzuXGzOjmluKFlpibkvrGIA7aklacKSWYc4jHVVBnR0Ug9PvFQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**File Viewer：面向内部应用的多格式文件查看器** — 为 Office、PDF/OFD、CAD、压缩包、邮件等复杂格式提供只读视图，并提供 React、Vue 与 Svelte 的集成。文档站里有演示，展示了它所覆盖的各类格式。Flyfish Dev

**长按识别二维码查看原文**

<https://github.com/flyfish-dev/file-viewer>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bee17a8a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzPVhht6qfcIL8A1wCeVJWtvtbtpA3XIRicps7VeUOb2O5uqbUHJItmoabiaK7xn5Hfb8822qpdhp4Mr8Iq0vIUPVA46H9CwfT68%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Flashwright：一款更快且 API 兼容的 Playwright 分支** — 它保留了 Playwright 的 API 与测试运行器，但会为每个 worker 复用浏览器上下文，也不会等待动画静止，还做了其他类似优化。基准测试显示速度提升约 2–4 倍，这篇博文解释了它的实现原理。Codebeast

**长按识别二维码查看原文**

<https://flashwright.dev/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4d9c4e31&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzm7ELRnuL2tot16tDVZvMsfl026AiasicdGv1nwT7JHU1icktfibCzv1ywo7BUlyibvROicXf2RMCggDqafvs7dYHBSZ9PiaqBtCzdvM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**React Flow v13：节点式 UI 库更快了** — 两年来首个大版本，大幅减少了大型流程图中的重渲染，并带来了新的 `useNode` 与 `useEdge` 钩子。Vue Flow 也已加入 xyflow 家族。xyflow

**长按识别二维码查看原文**

<https://xyflow.com/blog/react-flow-13-major-release>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=719f3de4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwumoIftKickjKzRHxKdvcHoznC11YfclxO2n8CeKrhibvsrlA9Ric0pyiaMycAZF8z9worjVorlaHD0aFFkyGXksbNhNicdVaQeG9k%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4b808035&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfzPOYQLib63icWhGx3sB2FScMFLoXVREb5ib8TibSH3XX3J2APDcxSf7VYmibYJF1a9ribtg4RYZxBD1iaJVIMicrYedaM1FXSQ0Q4NuPk%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

📢 其他生态

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a6d2cf6b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfyGHllGHNehnZHOF39yjIHYW2kQawbepgz7z8Rxn6cTuJfegFIja65qngnhLticU3JFlwzza4pRIG33fttwk4AcYuu9hLufMrM4%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

* You Don't Need jQuery 迎来 v3.0 大更新 —— 这份用纯 JavaScript 替换 jQuery 方法的经典指南发布了大版本更新：Internet Explorer 兼容写法已经出局，转而使用 `el.replaceChildren()`、`structuredClone()` 与 `Promise.withResolvers()` 等现代写法。更新日志。

  **长按识别二维码查看原文**

  <https://github.com/camsong/You-Dont-Need-jQuery>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1371e280&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyDwh2fJRj1L3ic0OwQEXW1yoNyicQPGjWicUicQIEiaXoy3cpl1CmZvTUeBOnmavXR8vQ2SAkle3icXar0ib8y5ZqDQSsxVpgf9SduLA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* PropFLIP：FLIP 动画的新解法 —— Adam Argyle 分享了它对 FLIP（First、Last、Invert、Play）动画的改造：用四个 `@property` 自定义属性完成「反转」，再由一条 CSS 过渡负责「播放」。

  **长按识别二维码查看原文**

  <https://nerdy.dev/prop-flip>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=203ce701&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxMtibXGDAIERboYStwf5xrQsOQxkdywuTaHUU2KNU964DsiaktqkNE52jqIH4uHnS3EicLILgb09CLKpAiaQbvic2QHOypPhjibiatQw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* AWS Emulator：AWS 官方的本地模拟器 —— 你可以把 AWS SDK 或 CLI 直接指向它，它覆盖了数百个服务接口。它主要面向智能体打造，而且就是与智能体一起开发出来的。

  **长按识别二维码查看原文**

  <https://github.com/aws/aws-emulator>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0f82b7f5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfxAOky4Dbu371RpfztkfFVRC69t6p4d7WpRH2t2Doiae2ian127Pmib4DF2vqe6RQBe292ibbibMcbWS7GYKJmj3DFz15TjHLGiar2Lw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 🎂 Svelte 十岁生日快乐！Svelte 在周一迎来了十岁生日（Rich Harris 在 2016 年 11 月 16 日完成了它的第一次提交）。

  **长按识别二维码查看原文**

  <https://github.com/sveltejs/svelte/commit/fc7e6e6827c3e9f2a29ec1c6ec957bab9f195841>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=12b6412a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwcibOfV5yYRk1aibYuIaP9jvf5cCyJAA3dNBqTHYSc9PJC8smmAwbBn1R9TQfA2oUicMUteMoRYKicxicjfWyWKlp26MEpFiaKl6J9I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**版本发布：**

* **Prettier v3.10** —— 这款代码格式化工具现已支持最新的 JavaScript 提案与新的 Flow 语法，并新增了一个可选插件，用基于 Zig 的 Yuku JS/TS 解析器来提速。
* **p5.js v2.4** —— 这款创意编程库扩展了对 SVG 与 3D 模型的支持。想快速上手的话，可以试试这个入门草图。
* **Node.js v26.13.1 (LTS)**、**v24.22.3** 与 **v22.23.5** —— 上周提到的安全版本修复了一个可让客户端搞崩服务器的 HTTP/2 缺陷，以及一个可能泄露其他连接内存的 HTTPS 缺陷。
* **PixiJS 3D** —— 这款广受欢迎的 2D 渲染库自带的官方 3D 引擎现已开放公测。它以 WebGPU 优先，同时提供 WebGL 2 作为回退方案。
* **SlickGrid v6.0** —— 这款历史悠久的数据表格组件如今零依赖，还支持四边固定与行列吸顶。示例与介绍都在项目首页。
* **XState v6 Beta** —— 这款状态机 / actor 库下个大版本的第一个 beta，核心 API 已视为稳定，可以通过 `xstate@beta` 试用。
* **Excalibur v1.0** —— 经过 13 年开发，这款 2D TypeScript 游戏引擎终于迎来 v1，带来了 2D 光照、插件 API 以及重写的 Web Audio 混音器。示例游戏在这里。
* **JSNES v3.0** —— 这款 JavaScript NES 模拟器如今有了周期精确（cycle-accurate）的内核，并通过全部 134 项「AccuracyCoin」测试。这里有可玩的 demo。
* **type-fest v6.0** —— 这套备受欢迎的实用 TypeScript 类型合集（类型一览）新增了 120 个类型，并要求 TypeScript v6。
* **Fontkit v3.0** —— 这款面向 Node 与浏览器的高级字体引擎如今仅支持 ESM，并提供新的核心导出，让你可以只打包所需的格式。
* **dts-bundle-generator v10.0** —— 一款可将项目中的 TypeScript 声明摇树并打包成单个文件的工具。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=eb556c7b&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550612%26idx%3D1%26sn%3D1b3b74f31d907f14b6da809244109332)
