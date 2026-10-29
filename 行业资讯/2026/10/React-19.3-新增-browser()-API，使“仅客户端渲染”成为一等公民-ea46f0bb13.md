---
title: "React 19.3 新增 browser() API，使“仅客户端渲染”成为一等公民"
source: "InfoQ 中文"
category: "行业资讯"
score: 68
published: "2026-10-29T13:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296173&idx=3&sn=da64a548971dbc6655e091f2982464fe"
tags: ["React 19.3", "browser() API", "SSR"]
---

# React 19.3 新增 browser() API，使“仅客户端渲染”成为一等公民

React 19.3新增react-dom browser() API，允许组件正式选择不进行服务端渲染。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296173&idx=3&sn=da64a548971dbc6655e091f2982464fe)

## 内容

InfoQ 2026-10-29 13:30 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=76c531b8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNhpBmFVD7iccicVg6FhIyomh0BtKicOuGtXMMg7YAaibXrbeTnC5Ria4XicXpu11iboJjJqiavJDfd2ibpYibAc12icC3SbM2QChttia0Upjvs%2F0%3Fwx_fmt%3Djpeg)

React 19.3 于 9 月 9 日在 npm 上发布，除了稳定的 View Transitions 和 Fragment Refs 外，还悄悄加入了一个规模较小但广受好评的新功能 react-dom browser() API，允许组件正式选择不进行服务器端渲染。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 | Daniel Curtis

  译者 | 平川

React 19.3 于 9 月 9 日在 npm 上发布，除了稳定的 View Transitions 和 Fragment Refs 外，还悄悄加入了一个规模较小但广受好评的新功能 react-dom browser() API，允许组件正式选择不进行服务器端渲染。Aurora Scharff 分享了相关文档，并 宣布 该 API 已经上线，用户可以在 Canary 通道中使用：该通道将值传递给 use() 方法后，组件便会在服务器端暂停执行。

该功能针对的问题对任何从事服务器端渲染（SSR）的人来说都很熟悉。读取 localStorage、window 或设备时区的组件无法在服务器端生成有意义的 HTML，而现有的解决方法都比较笨拙。开发者要么在 effect 内部切换一个已挂载（mounted）标志，要么通过 typeof window !== ‘undefined’ 来控制渲染——当服务器端渲染与客户端首次渲染不一致时，这种模式会导致水合不匹配的问题。

新 API 取代了这两种方法：

```
import { use } from 'react';  
import { browser } from 'react-dom';  
function LocalTime() {  
 use(browser());  
 return <p>{new Intl.DateTimeFormat().resolvedOptions().timeZone}</p>;  
}
```

在服务器端渲染期间，use(browser()) 会暂停组件的渲染，并将最近的 Suspense 边界中的备用内容保留在 HTML 中。在浏览器中，它会返回 undefined，这样组件会在水合后正常渲染。该方法必须由客户端组件调用，并位于 Suspense 边界内，否则服务器端渲染会失败。由于 use() 可以位于条件表达式之后，所以组件仅在必要时才进行延迟渲染，例如，当加载器（loader）提供了 initialData 时，数据钩子会在服务器端进行渲染；否则，则选择跳过该渲染路径。React 还添加了 onBrowserBailout 回调函数和可选的 reason 参数，以便开发团队能够准确报告服务器端渲染被跳过的位置。

该变更最初以 React 核心 PR 的形式推出，This Week in React 将其 描述 为“消除了那些在服务器抑制错误的蹩脚的变通方案”。在跟踪该功能的 问题记录 中，一位贡献者写道，他们“对 browser() API 感到非常兴奋，因为它用比以往更简洁的方法解决了仅限客户端组件的问题”。在谈及此次发布时，一位开发者 称，对于“是否应在服务器端获取数据”这一难题，这种条件性数据获取是“我所见过的、最优雅的解决方案”。

该方案也缩小了与框架专属“逃生舱”机制之间的体验差距。长期以来，Next.js 用户一直通过 next/dynamic 使用 dynamic(() => import(‘./C’), { ssr: false })，而 Astro 则提供了 client:only 指令，但这两者都与各自的打包工具做了绑定。browser() 将这一功能整合到了 React 中，因此它适用于任何 SSR 配置，而不仅仅局限于单一框架。

升级只需要按照 React 19 升级指南，将版本号相应地调整为 react@19.3 和 react-dom@19.3 即可。不过，用户指南 仍然将 browser() 标记为仅限 Canary 通道。因此，在生产环境中使用前，请先确认你的发布通道。

React 是一个用于构建用户界面的开源 JavaScript 库，最初由 Facebook 创建，目前由 Meta 联合庞大的贡献者社区共同维护。它推广了基于组件的模型，将用户界面描述为有状态的函数，并为 Next.js 和 Remix 等服务器端及全栈框架以及通过 React Native 构建的原生应用提供了技术支撑。自 2013 年首次发布以来，它已经成为使用最广泛的前端工具之一。最新版本进一步加强了服务器端渲染、Suspense 以及基于 browser() API 的并发功能。

原文链接：

<https://www.infoq.com/news/2026/10/react-19-3-browser-api/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[Anthropic团队零Rust经验起步，靠Claude完成核心API跨语言重构：CPU省40%，延迟降20%](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296157&idx=1&sn=c39c325949b7d1374796112db7d6caa2&scene=21#wechat_redirect)

[Anthropic 取消编程面试：新人第一次有机会直接和资深工程师竞争](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296130&idx=1&sn=bfb0119da4c343a9dbc290fc2036f533&scene=21#wechat_redirect)

[Claude Code 撑起史上最大 IPO，被封号不退费的中国开发者撑起那 5%“脏收入”](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296067&idx=1&sn=c6f6f20c4cd5e3c829c672de5a61d3ba&scene=21#wechat_redirect)

[微软向 6 万员工发出自愿离职邀请：覆盖全球超四分之一员工，副总裁也在列](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651296053&idx=1&sn=68abf8751578c28117353d61618af9cf&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=38610864&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26tp%3Dwebp%26wxfrom%3D5%26wx_lazy%3D1%23imgIndex%3D2)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=6de3e268&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651296173%26idx%3D3%26sn%3Dda64a548971dbc6655e091f2982464fe)
