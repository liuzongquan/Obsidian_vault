---
title: "Node 中文周刊 #247 - Node.js 26 正式进入 LTS，Node2Shell 漏洞修复"
source: "印记中文"
category: "综合"
score: 63
published: "2026-10-31T07:20:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550384&idx=1&sn=69df0ebb28e50395847ed3b762458e8d"
tags: ["Node.js 26", "LTS", "Node2Shell"]
---

# Node 中文周刊 #247 - Node.js 26 正式进入 LTS，Node2Shell 漏洞修复

Node中文周刊#247：Node 26成为Active LTS分支，十月安全版修复10个CVE含Brotli远程代码执行漏洞。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzIzOTkwMjM0OQ==&mid=2247550384&idx=1&sn=69df0ebb28e50395847ed3b762458e8d)

## 内容

原创 印记中文团队 2026-10-31 07:20 内蒙古

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c5c4fd3d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfx6tGuSu7dKGsepsemEhNPdgKk1wibeguS6edGBoy22emoVnWTSradLicBfbHEyv4kxFMtgLekuhvNxGqibDlY4L83vbe8tn3PuhQ%2F0%3Fwx_fmt%3Djpeg)

本期看点： Node 26「Lithium」成为 Active LTS 分支，支持到 2029 年 4 月；十月安全发布修复 10 个 CVE，其中内置 Brotli 解码器的「Node2Shell」可导致远程代码执行；RedMonk 分析师讨论 JavaScript 运行时单一化的风险。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f045f782&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfykhbBkJD1yWjaPWI7T5M16xn1GP9bXeAmFMCiatD81squJzlhwmWWNWE7pngxodz9WVZiaKavibw1r8sIfibJ6icgOKheMUlTpPiaIg%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

> 本期看点： Node 26「Lithium」成为 Active LTS 分支，支持到 2029 年 4 月；十月安全发布修复 10 个 CVE，其中内置 Brotli 解码器的「Node2Shell」可导致远程代码执行；RedMonk 分析师讨论 JavaScript 运行时单一化的风险；Reylo 借 TypeScript 7.1 内容映射器实现 .sql 文件的类型化导入；OpenTelemetry JS 3.0 与 Dependency Cruiser 18.7 发布。

> 编辑：TimLi

🔥 本周热点

**Node.js 26「Lithium」正式成为 Active LTS 分支** — Node.js 26.13.0 把 Node 26 提升为长期支持版本，更新将持续到 2029 年 4 月，成为生产环境应当瞄准的新分支。Node 24 已转入维护期，Node 22 则会一直维护到 2027 年 4 月——Node 发布页上有一张不错的图表可以直观呈现。Node.js Release Team

**长按识别二维码查看原文**

<https://nodejs.org/en/blog/release/v26.13.0>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ac7ee81a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfz4PWEvUZyI0VAbdnhuBcrDVhkKJbgemy6BUStKRS48u14chOKeKuQdtde5CCia6mibSqFZSYqtGBNzyNOV6H6GqVKOX5TmFk2Js%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 与此同时，Node 27 的首个 alpha——也是 Node 转向新的年度发布周期后的第一个版本——正在准备中，预计今天晚些时候发布。

**长按识别二维码查看原文**

<https://github.com/nodejs/node/pull/67062>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=abdbb6a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwaEIcBTKYXBgtswChpjJCM7zfwjAAqIVqwXvCXicicuTuHpNwZOCkQS3QzwnPL0IjeFmtK70FGMocQF1Gbjnx3HaqhOVeqxBdkA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**立即升级：Node 十月安全发布修复了 Brotli 漏洞** — 上周的三个版本（26.12.1、24.22.1 与 22.23.4）修复了 10 个 CVE，其中包括内置 Brotli 解码器中的缺陷——它被称作 Node2Shell——如果应用解压恶意的 Brotli 数据（例如通过 `node:zlib`），就可能导致远程代码执行。Node.js Project

**长按识别二维码查看原文**

<https://nodejs.org/en/blog/vulnerability/october-2026-security-releases>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b4fedc1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfza3toPS1oLKZibCKLbGsRtarOOn0JQl7cyvYWdYEZhn4yjEqQicqTM3MsOkO1HtVrm73dMuIoicDgphV1Bzqb1NDzV19TqJ7pqWk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Web 承受不起 JavaScript 运行时的单一化** — 随着 Deno 团队加入 Cloudflare、Deno 运行时逐步退出，服务端运行时格局可能收窄为 Node、Bun 与 workerd 三家。这位分析师借助 IE6、Chromium 的主导地位与 io.js 分叉的旧事，论证了为什么这样的局面值得担忧。Kate Holterhoff (RedMonk)

**长按识别二维码查看原文**

<https://redmonk.com/kholterhoff/2026/10/27/js-runtime-monoculture/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=172f3270&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzXt6CSaFvCn8VYP6QSibVumcw7UCsPSSMLnLTzo5KIibDYwzgUmDAzGrW8shafDsiabHybgXojyn5zrTWKQcGoqXFZbWudgT13IU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 与此同时，Deno 团队表示正在推动 Deno 成立基金会，而一个初始分支 Ende 也已出现。

**长按识别二维码查看原文**

<https://github.com/denoland/deno/issues/37030>#issuecomment-6310897867

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=001a2324&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfwuxUkHxBgOvnJ5fGSmsGHTMoLvVcnkkkSMGO2FlC5r9WHOS2OrwDIYdQGTKcLaCc9gAwibvCic975zXiaTNaIjNhBUfDNuXhSGhI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**Reylo：把 .sql 文件导入 TypeScript，并获得完整的类型推导** — 出自 Zod 作者之手：直接用纯 .sql 文件编写查询并导入 TypeScript，行与参数的类型都能从 SQL 中推导出来。它不需要代码生成步骤，但依赖 TypeScript 7.1 的新内容映射器（目前已进入 beta）。Colin McDonnel

**长按识别二维码查看原文**

<https://reylo.dev/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=362df128&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfzoiaCGywQ0g3bnVR9YlYNBdwAaichGleXNNfGc1rTZKic3d9iaiafQvcRkwyDbm9Bq6a16KnTV1qZZvfFplWnuTEnlmAHCtFQjRKB4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**快讯：**

* 🔒 Express 解释了一个 body-parser 缺陷：gzip 请求体之后的尾随字节可能让一个请求搞崩整个进程。该问题已在 2.4.0 与 1.20.9 中修复。详情见此。

  **长按识别二维码查看原文**

  <https://expressjs.com/en/blog/2026-10-28-cve-2026-111181/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6615e573&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfz6Gmviczl5zuwgOZAhiaCFKEkjhPgOhF7gH5M3nEY7MXmlsoKiaXb87Y50SNawKKVYR6yuB5wYlz04tCCxI30ROejL6F032BMxtQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* 在一次 TSC 投票之后，Node 合并了一个新的实验性开关，可以剥离 node\_modules 中 TypeScript 的类型，但仅限于被标记为 private 的包（例如 monorepo 的 workspaces）。

  **长按识别二维码查看原文**

  <https://github.com/nodejs/TSC/pull/1900>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9036302c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyZEkcUauWUtqSfbaCJvMLqXgQ685293TNYWvgibxUhXhS7v64I853UqSQFtT9PsQHENyLjNooiaicdrWUibGq9e5Z0D4YeEhqibROY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* Electron 45 已发布，升级到 Chromium 156、V8 15.6 与 Node 24.22。沙箱化的 preload 脚本将失去 `Buffer` 与 `setImmediate` 全局变量，Electron 42 也已进入生命末期。详情见此。

  **长按识别二维码查看原文**

  <https://www.electronjs.org/blog/electron-45-0>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c9954e94&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxRbpeibvZPAulSMaeBCR49Ik4um7DXYhwUlsdvIx0TZsapicCLwm8ib9mhLDRgPLeptSBpDzOC1dM8bnKtwTz0lB5icpBbwAcOWHY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)
* GitHub Actions 的工作流锁文件现已正式可用，你可以在参与的工作流中锁定 actions 及其依赖的版本。

  **长按识别二维码查看原文**

  <https://github.blog/changelog/2026-10-28-github-actions-workflow-lockfiles-are-generally-available/>

  ![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0961ccaa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzX0l5QmytFD58BCg3jhMrEKTwIBJpkZP5b7XEVJKOlBQRCU0HwhEsRhg9sTJPCIMYbJkRRIBe0jshbWO2fD2xMZ5JeJEdHmgk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📖 文章与视频

📄 **并行发布会如何短暂搞坏 npm 安装** —— monorepo 的发布可能先于它自己的依赖到位。Evert Pot (vlt)

**长按识别二维码查看原文**

<https://www.vlt.io/blog/consistent-ish-graph>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0bdd5cf4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxiaUP3zQZPJlhNYfRQJf3rq5ib3gEib7QbqvnNrOmYBicOUFoiaEUKBvAfJWoiamib4FUiaaric0AicjCiaKYC8SbkO69k446DOhoDWiaDqIY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📄 **node:vfs：发布了什么、如何工作，以及它的局限**Matteo Collina (Platformatic)

**长按识别二维码查看原文**

<https://blog.platformatic.dev/article-slug-node-vfs-nodejs-virtual-filesystem>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5333a163&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfz0OgMDUh91Lic9hmtCeFxksXdiaG0wc12TQKzXgFmQro4aJUfvtJuVxxcLpvmmynYLMfF20n74sIbT9Qhf3XgGWaaWOso34b2KE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

🛠 代码与工具

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b79d1623&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FfL7ssJVuDfxxicTIHzIK2v0L11OgD2s1iaiacy8fd88iaE8A2UKouyoY6XtUUicTEQ4PCR9xDqndxRuT5tfUvTvtwkKGPFAyAxkgrGaSzNEZHBPU%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**Dependency Cruiser 18.7：校验并可视化你的依赖关系** — 为「谁可以依赖谁」设定规则（比如不允许循环导入，或不允许伸手去碰另一个包的内部实现），在 CI 中检查它们，并把结果渲染成图表。有一整页图表展示了 Yarn、React 等真实项目的样貌。Sander Verweij

**长按识别二维码查看原文**

<https://github.com/sverweij/dependency-cruiser>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=49503749&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyVbb9AE2oIZ3pRVYDfribGLumIbwcEDbmZwicQd10ZpzCcviaFEUicUV5B5kTiaaFtLIxtj1O1zniccLHp6BUA1aqUx2Tib4aia9Vu6k8%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**OpenTelemetry JS 3.0 发布** — OpenTelemetry 的 JavaScript SDK 现在同时提供 ESM 与 CommonJS 构建，并采用严格的 exports map（因此深层导入会失效），同时把 Node、web 与 base 三套 trace SDK 合并成了一个包。OpenTelemetry

**长按识别二维码查看原文**

<https://github.com/open-telemetry/opentelemetry-js/blob/main/doc/3.x/migration-guide.md>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c8dafd4f&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfyNamJ5kSoASCTyoJ2rkfiaKGLaU4YnkRcoKCwmTM4PFElCMu8zu2lJcklALlXnqia8DicUJEsIMoZAOGDxp6B5DvLEPmFQYvXiboQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

💡 与此同时，Node.js 组织下的一个新仓库 microtel 正在原型一个最小化的 OpenTelemetry 实现，目标是最终进入 Node 本身。

**长按识别二维码查看原文**

<https://github.com/nodejs/microtel>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=919729da&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzDT50mX8Br0qRNLRicAyicC8z8ay3B6micKEcU26FNhMHsO7McPsglHGrtGicEo2WQQbKUuv3yyvTMgkARnWGtGkJOs8RGv0TnOaY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**bundle：把 Node 应用打包成一个已签名的单文件** — 把 Node 应用及其依赖树冻结成一个已签名的 ZIP，Node 26 的实验性虚拟文件系统可以直接运行它，无需 `npm install`。它的作者正是 Node 虚拟文件系统若干核心组件的编写者。Philipp Dunkel

**长按识别二维码查看原文**

<https://bundle.pipobscure.com/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=0e9139be&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfwicVicLl8zX2icuVhaqlQwBvCjR5gH2OiaMiaCHsjaF7RSp7M8YicgzyMyuPSeibzagmIKKZ4oyIGzPF4Pu1qibQlJLjPBwOFfXyoMx8o%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**gpuix-svelte：不用 Webview，用 Svelte 做原生桌面应用** — 使用 GPUI（Zed 背后的 GPU 加速 UI 框架）原生绘制 Svelte 组件，而你的代码运行在 Node 或 Bun 上。目前仍是实验性的，因为它依赖 Svelte 尚未发布的自定义渲染器特性。GitHub 仓库。Stanislav Khromov

**长按识别二维码查看原文**

<https://gpuix-svelte.stanislav.garden/>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a3d1cd98&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FfL7ssJVuDfxibAaoib3kb3m1y56GVaCZePPypftXOI50kQKDM7zmP8s9ricrJRn3KJglGYv3wiaCPuwiaF7ibbBVbXhUEQPlAZgTLKFZBssiaWP7NQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**sqlite-js-stream：由 AI 智能体重写的 Litestream Node 版** — Litestream 会持续把 SQLite 的预写日志流式上传到 S3，从而可以恢复单文件数据库。Platformatic 把这个 Go 工具移植成了 TypeScript，直接运行在 `node:sqlite` 之上。Matteo Collina (Platformatic)

**长按识别二维码查看原文**

<https://blog.platformatic.dev/sqlite-js-stream-litestream-nodejs>

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e14b1dff&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FfL7ssJVuDfzS1NoRaxuzUJQP7GWuh2nM79fScg53Jic0aY3aCjCIvKOQeW3vLpbbRLz2Gsu7x19Qgckb5BTEyafSVaEDqRnzTeRiansCDE1fU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

📢 其他生态

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3c94bbe3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FfL7ssJVuDfwIANRFmlOia1zIqCLxXQIpaFINt6tY8uE1ntoan33rf0aVsib8bA8LuCIW62QOicF6FGmhV5O6yss7u1sn4tyicErXe7S61Eia2Z2I%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg)

**版本发布：**

* **Chokidar v6.0** —— 这个热门文件监听库（上方配图）的重写版本。v6 会先与文件系统核对变更，再发出事件。
* **Verdaccio v7.0** —— 轻量级、可自托管的私有 npm 仓库与代理。v7 新增分阶段发布与 2FA，并要求 Node 24+。
* **AVA v8.2** —— 长期活跃的 Node 测试运行器。v8.1 在许多常见工作负载上最多快 50%，而 8.2 则带来了一些修复。
* **path-to-regexp v9.0** —— 把 `/user/:name` 这样的路径转换为正则表达式的库，Express 正是用它做路由。现在仅支持 ESM，并且对歧义片段的匹配方式有细微改变。
* **Directus v12.6** —— 连接任意 SQL 数据库，即可获得即时的 REST 与 GraphQL API、可视化管理 Studio，以及面向 AI 智能体的原生 MCP 服务器。
* **Croner v11.0** —— 用于触发函数或求值 cron 表达式的库。

🙋‍♀️ 关注我们

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51519044&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FINNfEriciaG5fkFtYT6Vj5FicQKu49mRHXDUMUYITOhlZ3ufQ0mez8MenpWd4dtrATsThrTMSjaCHmMuc4a6ic3VSA%2F640%3Fwx_fmt%3Dpng)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=cd7d09f7&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzIzOTkwMjM0OQ%3D%3D%26mid%3D2247550384%26idx%3D1%26sn%3D69df0ebb28e50395847ed3b762458e8d)
