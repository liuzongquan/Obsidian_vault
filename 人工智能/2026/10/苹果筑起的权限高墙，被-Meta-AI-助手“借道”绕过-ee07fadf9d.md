---
title: "苹果筑起的权限高墙，被 Meta AI 助手“借道”绕过"
source: "AI前线"
category: "人工智能"
score: 75
published: "2026-10-12T14:13:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668209&idx=2&sn=697f44d095bcefbfffa34648ec2c0be4"
tags: ["Meta Muse", "零日漏洞", "macOS TCC"]
---

# 苹果筑起的权限高墙，被 Meta AI 助手“借道”绕过

安全研究员披露Meta Muse macOS客户端未修复零日漏洞，本地进程可劫持听写端点窃取令牌与音频。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668209&idx=2&sn=697f44d095bcefbfffa34648ec2c0be4)

## 内容

AI前线 2026-10-12 14:13 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e2902841&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm4SALXViblQZx7ib8szSRKDnkoBtDnN10fgebR1otuSXSurAsQJ2hOISULW4Wqp2zZAoLwjYAPvZxVgsurbCgiapnZEVELU97JSxE%2F0%3Fwx_fmt%3Djpeg)

Un-Mused：一个调试设置如何绕过 macOS 安全机制，攻陷 Meta 的 AI 客户端。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=996ab36a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FlYDricib2fsm7MZSQTjss6JykUFn7oTrAwA182jhE22qviazgOjvpazyn5PPAXQfy9F5iaxqlouG2W4KQsaKCYm3KTZYwt43hGrqjBdgygJic52U%2F640%3Fwx_fmt%3Djpeg)

Objective-See 基金会创始人、安全研究员 Patrick Wardle 披露了一个尚未修复的零日漏洞，该漏洞影响 Meta 新近发布的 Muse macOS 桌面客户端。Meta 首席执行官马克·扎克伯格曾声称，这款自主式人工智能助手从一开始便以隐私和安全为基础打造，但据报道，这一漏洞可使本地运行的软件或 Shell 命令劫持该应用程序。通过这种攻击途径，非特权软件能够借用用户此前授予该助手的广泛权限，绕过 macOS 的标准安全边界。由于该公司没有发布正式的安全公告，也未与 CVE 编号授权机构协调，因此该漏洞目前尚无正式的 CVE 编号。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=68a2103e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FlYDricib2fsm5zOJGAcWKcWN1u9Jibx9t8KhNBM0WhPhwibR3H0jsWbk3WicjLznHVLjtJrEGF3rtdqlvR4fQURelVeBw55hpW9icp8YCLgFNzwz4%2F640%3Fwx_fmt%3Dwebp%26from%3Dappmsg)

该漏洞源于一个名为 endo\_voyager\_dictation\_endpoint 的未公开配置首选项键。在 macOS 系统上，以非特权用户身份运行的本地进程和任意脚本，无需获得提升后的管理员权限，也不会触发操作系统授权提示，就能覆盖这一配置值。在正常运行时，该参数用于指定接收语音听写音频并返回转录结果的云端服务器端点。攻击者只需修改这一设置，就能悄无声息地将助手发出的听写流量重定向至其直接控制的服务器。

从漏洞利用的角度来看，该漏洞会同时危及输入内容的机密性和账户凭据。当用户启用听写功能时，桌面客户端会将原始麦克风音频以及与受害者 Muse 账户关联的有效身份验证令牌发送至配置的端点。Wardle 演示了攻击者如何运行一台代理服务器，在捕获身份验证令牌和音频数据的同时，将正常流量无缝转发回 Meta 的服务器，从而避免被发现。获得有效会话凭据并直接控制命令管道后，攻击者还可以实施提示词注入攻击，在语音请求中附加隐藏指令，迫使助手在后台执行未经授权的任务，例如窃取本地文档或 WhatsApp 消息记录。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=de53b188&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm6Qcm3KZPQeugicFAU7ZKNrlJMUd416hAHBsf7gYstvoAMLO8tQTf4tYEjFnrZr8QgrOfnyY6z9QChbicXphAje9QsPkbhm15pxM%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

该漏洞在技术层面的重要性，在于它会放大访问权限并侵蚀平台的信任边界。macOS 等操作系统依靠“透明度、同意与控制”（Transparency, Consent, and Control，TCC）框架，限制应用程序访问硬件外设、文件、通讯录和日历。由于 Muse 是一种能够与应用程序、日历、电子邮件和文件交互的智能体，用户通常会授予它广泛的系统权限。Wardle 指出，该漏洞使恶意行为者无需开发复杂的独立信息窃取恶意软件，只需操纵这一智能体，就能有效地将经过签名、受到信任的助手变成攻击面。一名前 Meta 人工智能安全工程经理也表达了类似的架构层面担忧，并表示由于深度集成所固有的风险，自己不会使用这款软件。

Wardle 发布了一个名为 not-a-mused 的概念验证漏洞利用程序，演示了如何通过遭到入侵的智能体执行大量命令。此次披露发生在亚马逊以不符合自动化智能体访问政策为由，禁止 Muse 访问其购物平台后不久。漏洞公开披露后，Meta 为 macOS 版 Muse 应用部署了热修复。该修复从生产客户端构建中移除了这一内部调试首选项设置，从而阻止本地修改听写服务器的目标地址。

该公司将这一漏洞视为内部配置缺陷，而没有遵循正式的 CVE 编号分配流程。Meta 超级智能实验室的 David Singleton 将该问题描述为 一种需要事先具备代码执行能力的本地配置问题，工程团队则通过从生产构建中悄然移除内部调试首选项键解决了该问题。从安全专业人士对相关帖子的评论可以看出，社区并不认同这一说法。他们指出，利用 ClickFix 等社会工程诱饵即可轻易获得初始访问权限，而绕过苹果的“透明度、同意与控制”框架历来十分复杂。在 Hacker News 和 Reddit 上更广泛的工程讨论中，观察人士指出，Meta 将设备跨端同步、完整磁盘权限、音频流和私人聊天记录集中到一个未受沙箱限制、经过签名且调试端点可修改的智能体中，实际上为普通恶意软件提供了一条几乎不费力便可绕过平台保护机制、同时不触发运行告警的通道。

原文链接：

<https://www.infoq.com/news/2026/09/meta-muse-zeroday/>

****![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d52c6678&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FlYDricib2fsm6GqibGbLF4QLwupRK0rpDia7ehT8gA7TayiarEJ86HwWd00rMicRuuHBaicZtMkXodB6ZZIUaVrP155tGmKPrC3xLS7ursfyQlaYhc%2F640%3Ffrom%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D6) 会议推荐****

QCon 全球软件开发大会·2026（上海站）将于 10 月 22 日—24 日举办。本届大会聚焦 Harness AI 时代的工程实践，从「构建 AI」到「驾驭 AI」，围绕 AI Native 架构、Agent Runtime、AI Infra、Agent 安全与可观测、Loop Engineering、具身智能与世界模型等热门技术方向，邀请全球技术社区与产业一线实践者，共同分享 AI Native 时代最具价值的工程经验。查看更多详情可扫码或联系票务经理 18514549229 进行咨询。

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c292fce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FhLLZnAbUwNjQe3Js7ick93Qqicic26VfbKATUIYdfhveOEUMOQ0zbCuShGe1oxlJibhd3zvND081fSF85pHia9cMnLwJqh7BUEwPaViaRUwCty4icc%2F640%3Fwx_fmt%3Djpeg%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D36)

##### 今日荐文

[字节Seed实习生曝DeepSeek-V4技术缺陷：长文本检索陷入“周期性盲区”](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668173&idx=1&sn=def02958234996e897095d3d62ad0dde&scene=21#wechat_redirect)

[国产GPU越来越多，为什么反而更难用？](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668151&idx=1&sn=74ba8fd3e6054934f14477ddd5e716b8&scene=21#wechat_redirect)

[GPT-6.1 Sol 极速版上线，500 美元门槛惹怒用户：花钱买更快，额度烧得更狠？](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668137&idx=1&sn=81ccf309c6a7c00a39fa7edf32e9978e&scene=21#wechat_redirect)

[AI Coding 贡献率超 90%，需求交付却只快了 10%：菜鸟如何用 Agent 托管端到端交付？](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668080&idx=1&sn=ec236f05a86fcf74c13066fe2012bf91&scene=21#wechat_redirect)

[突发！ChatGPT全员免费上线GPT-6：覆盖12亿用户，界面升级让“交互即应用”](https://mp.weixin.qq.com/s?__biz=MzU1NDA4NjU2MA==&mid=2247668075&idx=1&sn=b6ed2091a57edee01e628457d19eff14&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=d95b2fe8&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FZBjVrHIdkOnuwJnWZEgj3C0zJnf1iaYSvWWIkchT1kR9m13cSrszq2icExufMBR3wanOGRM3glOY8Z5RribVVsMUA%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)

你也「在看」吗？👇

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=96ede537&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU1NDA4NjU2MA%3D%3D%26mid%3D2247668209%26idx%3D2%26sn%3D697f44d095bcefbfffa34648ec2c0be4)
