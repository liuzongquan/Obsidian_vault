---
title: "Expo 放大招！推出专为 AI 编程设计的全平台框架！"
source: "前端充电宝"
category: "人工智能"
score: 72
published: "2026-12-04T13:37:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2MTIyNDUwMA==&mid=2247537336&idx=1&sn=4ff0e003f7ef29b87d081314f5d03ab2"
tags: ["Exact框架", "AI编程", "Charlie Cheever"]
---

# Expo 放大招！推出专为 AI 编程设计的全平台框架！

Expo 联创 Charlie Cheever 开源面向 AI Agent 的全平台框架 Exact，含统一 Agent Driver 供 AI 自测与验证。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2MTIyNDUwMA==&mid=2247537336&idx=1&sn=4ff0e003f7ef29b87d081314f5d03ab2)

## 内容

原创 CUGGZ 2026-12-04 13:37 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=32d6f930&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2F4mibiaYcMd6pcarXJdzr4Igiaibtzibp6CBWfLFyeiaJSINrykPoKkqvaCr8VVCN1RTlpV4bscyxbZwlTPhuE6XicpKYokKTRP8aRtVkkWfgzMc9Uo%2F0%3Fwx_fmt%3Djpeg)

进入 AI 编程时代之后，大家似乎已经没有以前那么关心前端框架了。

以前学习一个新框架，可能需要花上几周的时间，熟悉它的语法、API 和开发规范。现在直接把需求交给 Claude Code 或 Codex，即使是自己不熟悉的框架，也能借助 AI 完成开发。

但如果有一个框架，从设计之初就是为了让 AI 更好地编写代码、更高效地完成开发任务，甚至能够让 AI 自己运行、测试和验证应用呢？

这样的框架，或许反而更值得我们关注。

最近，Expo 联合创始人 Charlie Cheever 开源了一个专为 AI Agent 设计的全平台应用框架——Exact。

它采用 Rust 构建核心运行时，支持 Web、iOS、Android、macOS、Windows、Linux 等多个平台，甚至还重新设计了一门 UI 描述语言。

与传统框架最大的不同在于，Exact 不仅考虑如何让开发者更高效地开发应用，还从语言设计、运行时到测试工具，全方位考虑了 AI Agent 的开发体验。

**过去的框架在研究如何让程序员更好地写代码，而现在，已经有人开始研究如何设计一个让 AI 更好用的框架了。**

## **不只是跨端，而是全平台开发**

Exact 官方并没有将自己称为 Cross-platform Framework（跨平台框架），而是 All-platform Framework（全平台框架）。

它希望通过一套代码覆盖尽可能多的平台，同时保留各个平台自身的优势。

与部分跨端框架采用统一渲染引擎不同，Exact 会根据平台选择不同的渲染方式。

| **平台** | **渲染方式** |
| --- | --- |
| Web | 原生 DOM 和 CSS |
| iOS | UIKit 原生控件 |
| macOS | AppKit 原生控件 |
| Android | 硬件加速 Canvas 和部分原生控件 |
| Windows | DirectX 11 / CPU 绘制 |
| Linux | GPU / CPU 绘制 |

除此之外，项目还包含电视、手表和终端等平台的相关实现，不过各平台的成熟度并不一致。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=c2fd7bd8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_svg%2FQ3auHgzwzM4ib88mZ7zAm02nNFrZKa7nmicswIO8E5PH5o0qdM9jxK0T6tsADU2lSC49YCPLoteXyBiaiblegp8EMwmm1cPlcc2M0xia7cKnVd2h6sUKnVSqvcg%2F640%3Fwx_fmt%3Dsvg%26from%3Dappmsg)

尤其是 Web 端，Exact 直接利用浏览器原生的 DOM 和 CSS，不需要在浏览器中再运行一套独立的布局引擎。

## **为什么要专门为 AI 设计框架？**

现在 Claude Code、Codex 已经能够使用 React Native、Flutter 等框架开发应用，为什么还要重新设计一个框架？

如果你经常使用 AI 开发移动端应用，应该会发现一个问题：AI 写代码已经很强了，但它验证代码的能力还有很大的提升空间。

比如，让 AI 开发一个登录页面，代码很快就能写完。但接下来呢？

它还需要启动模拟器、运行应用、查看界面、输入账号密码、点击登录按钮、检查登录结果。

这些工作在不同平台上，往往需要借助不同的工具来完成。

Exact 干脆将这些能力直接纳入了框架的设计中。

它提供了一套统一的 Agent Driver，让 AI 可以通过相同的操作接口，与不同平台上的应用进行交互。

| **操作** | **AI 能够做什么** |
| --- | --- |
| `tree` | 获取界面元素结构 |
| `screenshot` | 查看应用运行截图 |
| `tap` | 点击界面元素 |
| `type` | 输入文本 |
| `state` | 获取应用状态 |
| `layout` | 检查界面布局 |
| `logs` | 查看运行日志 |
| `clock` | 控制测试时间 |
| `prefer` | 设置系统环境偏好 |
| `perf` | 获取性能信息 |

这样一来，AI 开发完一个功能之后，就可以自己运行应用、模拟用户操作、检查运行结果。如果发现问题，再修改代码并重新验证。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bece1336&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_svg%2FQ3auHgzwzM4ERdqgNYAbAOlSjkS62S5OUPoic24dqwBV3yFC5vUIv6NO2Rg31qqoBXzLiarLFPjA4dC5yK1GLyNsj5W8dedibH2zYI1DSyJo3TicXFfvm826TQ%2F640%3Fwx_fmt%3Dsvg%26from%3Dappmsg)

让 AI 不仅能够写代码，还能够验证自己写的代码。

Exact 甚至提供了可控制的测试时钟。比如测试一个一分钟后触发的功能，AI 可以在受控测试环境中直接推进时间，而不用真的等待一分钟。

这对于需要反复运行和验证应用的 AI Agent 来说，可以节省不少时间。

## **重新设计了一门 UI 语言**

Exact 没有采用 React 的 JSX，也没有采用 Flutter 的 Dart Widget，而是设计了一门名为 Contract 的声明式 UI 语言。

一个简单的计数器，写起来是这样的：

```
component App  
  state count = 0  
  action increment  
    count = count + 1  
  view  
    button press=increment  
      text `Count: ${count}`
```

组件、状态、操作、视图，都通过明确的语法来表达。

Contract 负责界面及状态描述，复杂的业务逻辑则可以交给 TypeScript 或 Rust。

相比传统 JavaScript 框架，Contract 的限制更多。例如，视图中不能随意执行 JavaScript，UI 表达式不能存在隐藏的副作用，异步操作需要放在相应的数据层中。

过去设计框架时，我们通常希望提供足够的灵活性，让开发者可以根据业务需求自由选择实现方式。

但对于 AI 来说，灵活性并不总是好事。

同一个需求有十几种实现方式，可能意味着 AI 需要花费更多 Token 去理解、选择和验证方案。

Exact 希望通过更加明确的语法和架构约束，减少 AI 在开发过程中的试错成本。当然，这种设计是否真的比 JSX、Vue SFC 更省 Token，还需要更多实验来验证。

## **性能和开发效率怎么样？**

Exact 对运行性能和开发反馈速度也提出了很高的要求。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3a2938e9&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4mibiaYcMd6pfHubDibH5FYj2ib25b2WCXR1rsu8jH8Sa7HAeibpDUfj2F80QianCYRqeQw1yicVdHiay19j45ln12iae4ql7XTTQ98TDeysXrbibBpws%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

官方还公布了一组 RealWorld 应用的性能测试数据。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f2214a1c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F4mibiaYcMd6pdcgTosqhUoonnJfRhwyzMLUz4JG6iauz9sicH8cX6PibGcFzBP2C1EXRH31kZfnQfcZ5w4PlQDgRmDkh7vrUcw6QYWRUBRbgTnKM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

在这次测试中，Exact 版本的应用比 React SSR 版本完成 Hydration 的时间早约 300ms 进入可交互状态。

不过，这些数据来自官方的特定测试场景，不能直接认为 Exact 在所有业务场景下都比 React 更快。前面提到的两个 100ms，也是框架设定的性能目标，而非所有应用的实际表现。

## **专门为 AI 设计，真的能降低 AI 成本吗？**

前几天，我们刚刚分享过一篇文章：《原来前端框架也影响 AI 成本、开发效率！12 种框架实测，差距惊人！》

当时，前端开发者 Nolan Lawson 让 AI 使用 12 种技术方案开发同一个宝可梦应用，结果发现，不同框架的 Token 消耗最多相差约 2.5 倍。

而 Exact 的创始人在发布项目时，也使用了同一个应用进行测试。

按照他公布的结果：

• Exact 的 Web 性能与 Astro 接近。

• AI 使用 Exact 完成正确实现的速度比 Next.js 更快，费用大致相当。

• Astro 在这次测试中的开发费用和时间仍然更有优势。

Exact 是一个全新的框架，大语言模型在训练阶段很可能没有接触过它。

按照过去的经验，AI 使用一个不熟悉的框架，需要花费更多时间查阅文档，开发成本应该更高。

但如果框架本身具有简洁的语法、明确的约束、完善的文档，以及能够让 AI 自主验证的工具，那么即使模型没有学过这个框架，也有可能获得不错的开发效率。

这或许是未来框架设计的一个新方向。

## **Expo 要放弃 React Native 了吗？**

当然不是。

Exact 虽然来自 Expo 团队，但目前并没有取代 React Native 的计划。

Charlie Cheever 在发布项目时也明确表示，Expo 将继续支持现有框架和 React Native 生态。

简单对比一下这三种应用开发方案：

| 对比项 | React Native | Flutter | Exact |
| --- | --- | --- | --- |
| UI 语言 | JSX | Dart | Contract |
| 业务逻辑 | JS / TS | Dart | TS / Rust |
| 渲染方式 | 原生组件 | 自有渲染引擎为主 | 平台差异化渲染 |
| AI 开发 | 可接入外部工具 | 可接入外部工具 | 内置统一 Agent 接口 |
| 开发生态 | 成熟 | 成熟 | 早期阶段 |

目前 Exact 仍然处于早期开发阶段，暂时没有稳定版本和向后兼容性承诺，距离成熟的商业应用框架还有很长的路要走。

## **以后，框架可能不只是为程序员设计的**

这段时间，前端领域发生了不少有意思的变化。

Chrome、Firefox、Edge 开始联合为 AI 编写 Web 开发 Skills；传统 IDE 开始向 Agent 工作台转型；开发者开始研究不同前端框架的 Token 消耗。

现在，连应用框架自身都开始围绕 AI 的开发方式重新设计了。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=ff140a8b&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F4mibiaYcMd6pdG4eCyomlJ79KJlswMqXhxsovicPKlD0NRKBoKnjc8dYLBbick0FxXP2IvMkkqfzrUdTAZlMJfSiaYIA5mtcxg9u17Wwpx5iaAoGo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

过去，我们选择框架，主要考虑自己写代码是否舒服、开发效率是否足够高。

但如果未来的大部分代码都是由 AI 编写的，那么框架是否容易被 AI 理解，是否能够降低 Token 消耗，是否方便 AI 自主测试和验证，也应该成为框架设计者需要考虑的问题。

Exact 最终能不能成功，现在还很难判断。

但它提出的这个方向，我觉得比框架本身更值得关注。

**当写代码的主力逐渐从人变成 AI，那些曾经专门为人类设计的开发框架，是不是也到了需要重新设计的时候？**

> GitHub 开源地址：<https://github.com/expo/exact>

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=b9177cb1&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2MTIyNDUwMA%3D%3D%26mid%3D2247537336%26idx%3D1%26sn%3D4ff0e003f7ef29b87d081314f5d03ab2)
