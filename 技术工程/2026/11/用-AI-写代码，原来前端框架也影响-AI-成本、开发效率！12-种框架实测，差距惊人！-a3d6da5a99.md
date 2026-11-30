---
title: "用 AI 写代码，原来前端框架也影响 AI 成本、开发效率！12 种框架实测，差距惊人！"
source: "前端充电宝"
category: "技术工程"
score: 75
published: "2026-11-30T11:32:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2MTIyNDUwMA==&mid=2247537261&idx=1&sn=fd3053550118e540a1a814ea04df10e5"
tags: ["Claude Code", "前端框架", "Token消耗"]
---

# 用 AI 写代码，原来前端框架也影响 AI 成本、开发效率！12 种框架实测，差距惊人！

用Claude Opus 5.5对12种JS技术方案各跑5次：开发费差近一倍，Token消耗差约2.5倍。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2MTIyNDUwMA==&mid=2247537261&idx=1&sn=fd3053550118e540a1a814ea04df10e5)

## 内容

原创 CUGGZ 2026-11-30 11:32 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=406557eb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4mibiaYcMd6pduryKvicom4icEoA0R3QyAtbTTgPt37UZmkkrNy3jRRXnKH7SETiboSgkm8kI5ILvBibFH8bXezJqs9pJCTq9hBRUVZuuENeXON40%2F0%3Fwx_fmt%3Djpeg)

哪个前端框架最省钱？效率最高？

大家有没有发现，自从开始使用 AI 编程之后，很多人似乎已经不太关心前端框架了。

以前选择 React、Vue、Angular，还要考虑学习成本、开发效率、团队熟悉程度等因素。现在直接把需求交给 Claude Code 或 Codex，至于用什么框架，好像也没那么重要了。

但是，大家可能忽略了一个问题：**不同的前端框架，其实也会影响 AI 编程的成本。**

虽然我们不再那么关心框架，但我们还是很关心 Token 消耗和 AI 编程费用的。

最近，国外开发者就做了一项实验，让 AI 使用 12 种不同的 JavaScript 技术方案开发同一个应用。

结果显示，不同技术方案之间的开发费用相差近一倍，Token 消耗更是相差约 2.5 倍。

## **同一个需求，12 种技术方案**

让 Claude Code 开发一个宝可梦信息查询应用，包含列表、搜索、筛选、详情展示等功能。

实验统一使用 Claude Opus 5.5 模型，每种技术方案独立运行 5 次，共进行 60 次实验。

作者还为支持官方 MCP、Skills 的框架安装了对应工具，并通过自动化测试验证功能，通过 Lighthouse 评估页面性能。

## **哪个框架最省钱？**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=82867db3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F4mibiaYcMd6pfrHWm3ylfamNm56C8jJRBsjLO5ELj8icJGo8bUcGYESt03jVX0YLKI6GOC4iciaq7ca6LKMvAIXEXePQeReaX4Nw4Hu9B6jnjumw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Hono + htmx 的开发费用最低，只需要 2.67 美元，Angular 则高达 4.97 美元。

大家比较熟悉的 Nuxt 和 Next.js 分别排名第三和第五，表现都比较不错。

## 哪个框架最省 Token？

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=845f655d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4mibiaYcMd6pdZX22BjiaZgZDeuTPKgBCYp5js4k6loIg22wHxz5FibbMm1t232mpag4KibAgWb3YlLA02qbzzo0zTfzyzhavzLVZsnaGZeVJ6QI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

相比开发费用，Token 消耗的差距更加明显。

Angular 的 Token 消耗约为 Nuxt 的 2.54 倍，Next.js 的表现也比较靠前。

如果只是开发一个小应用，这些差距可能还不算什么。但对于每天都有大量 AI 编程任务的团队来说，长期积累下来的成本就值得关注了。

## **哪个框架开发速度最快？**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=235439a8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4mibiaYcMd6pcicPGUSSFdYiaBr1LAB3OticeOw445sYIHImIribEE34jdrk4FOiakfmOPKcWdfcftxeMxtyu6OVaNmJjiaNl1bUN1wrOlN1QckePXk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

Astro 只用了 8.2 分钟，Angular 则需要 17.2 分钟。

不仅费用不同，AI 完成开发任务所需要的时间也相差两倍以上。

## **生成的代码量和性能怎么样？**

作者还统计了各个方案生成的代码量，以及最终应用的 Lighthouse 性能评分。

| 技术方案 | 代码行数 | 性能评分 |
| --- | --- | --- |
| Hono + htmx | 1,370 | 100 |
| Nuxt | 1,415 | 100 |
| Astro | 1,461 | 100 |
| Vanilla + Vite | 1,492 | 97 |
| Next.js | 1,539 | 99 |
| React Router | 1,564 | 100 |
| SvelteKit | 1,611 | 100 |
| SolidStart | 1,630 | 100 |
| TanStack Start | 1,697 | 99 |
| Gracile + Lit | 1,717 | 100 |
| Qwik | 1,744 | 100 |
| Angular | 2,009 | 98 |

各个方案的页面性能差距并不大，但生成的代码量最多相差约 47%。

在 AI 编程时代，代码量也可能影响后续的维护成本。代码越复杂，AI 理解项目、定位问题和修改功能时，可能需要消耗更多 Token。

不过，代码行数并不能直接代表维护成本，这次实验也没有对长期维护进行测试。

## **为什么不同框架的 AI 成本差距这么大？**

作者在实验中发现了几个有意思的现象。

### AI 对框架的熟悉程度

在使用 SvelteKit 开发时，AI 每次都会主动阅读 SvelteKit 3 的迁移指南。

而在使用相对小众的 Gracile 时，AI 甚至会克隆框架的源码仓库，或者直接阅读 node\_modules 中的代码。

这些额外操作都会产生 Token 消耗。

### 官方 Skills 和 MCP 的支持

现在不少前端框架都提供了官方 AI 编程辅助工具，但 AI 并不一定会主动使用它们。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ebf84cf8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4mibiaYcMd6pekhz4avicVK7jnvNQSC6EicTbNBn2X9zIZOia3iaEBfR3gJNicnUBkkiaV3x0Tj8NFSL9NlIkz0AmMpTEvRia58ZO95fBtxaKVSQLezU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)所以，框架提供官方 Skills 只是第一步，如何让 AI 正确、高效地使用这些资源，同样重要。

### 框架自身的设计

框架的抽象层级、样板代码、API 设计、项目结构，都可能影响 AI 的开发效率。

例如，Angular 在五次实验中有两次因为生成的 SSR 应用不满足反向代理环境的要求，未能通过规范测试。

## **AI 时代，前端框架的选择标准变了**

过去，我们选择前端框架时，比较关注开发者体验（DX）。但现在，或许也应该开始关注 Agent 体验（AX）。

| 传统技术选型 | AI 时代新增的考量 |
| --- | --- |
| 人的学习成本 | AI 的理解成本 |
| 人的开发效率 | AI 的开发效率 |
| 技术文档质量 | AI 检索文档的效率 |
| 代码可维护性 | AI 的长期维护成本 |
| 插件与组件生态 | Skills、MCP 生态 |
| 人力成本 | Token 消耗与模型费用 |

当然，我们不能因为这次实验就认定 Nuxt 比 Next.js 更好，或者 Angular 不适合 AI 编程。

毕竟，这只是一个特定模型、特定应用场景下的实验，不同模型、不同业务需求都可能产生不同的结果。

但有一点是值得我们思考的：

**当越来越多的前端代码由 AI 编写时，一个框架是否容易被 AI 理解、是否能够降低 AI 开发成本，也应该成为技术选型的参考依据。**

而且，不仅仅是前端框架，组件库、CSS 方案、构建工具，甚至我们自己的项目架构，都可能影响 AI 编程的成本。

未来选择技术栈时，我们可能不仅要考虑自己用起来是否舒服，还要考虑 AI 用起来是否高效。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=09a988d2&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2MTIyNDUwMA%3D%3D%26mid%3D2247537261%26idx%3D1%26sn%3Dfd3053550118e540a1a814ea04df10e5)
