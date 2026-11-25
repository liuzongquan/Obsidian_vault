---
title: "OpenBSD 8.0 带来了更广泛的硬件支持、安全性增强以及虚拟化改进"
source: "InfoQ 中文"
category: "行业资讯"
score: 72
published: "2026-11-25T15:45:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297979&idx=3&sn=e321eb4cceebffaf6ea9b63d6aa65540"
tags: ["OpenBSD 8.0", "ARM64休眠", "多处理器虚拟机"]
---

# OpenBSD 8.0 带来了更广泛的硬件支持、安全性增强以及虚拟化改进

OpenBSD 8.0发布，AMD64内核虚拟地址空间扩展至512GB，支持多处理器虚拟机与ARM64休眠，但NVIDIA GPU仍未支持。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297979&idx=3&sn=e321eb4cceebffaf6ea9b63d6aa65540)

## 内容

InfoQ 2026-11-25 15:45 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b7c1dedc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FhLLZnAbUwNhlGjWGqy3EhhAjpqIhKoAM7Zr13QrDicHRes0nQGv89gZ7Ty8J6LAxcSkg2icMy0cWL1ibouw0FZgPxBicDkHOzPfOobdWP4UmyAM%2F0%3Fwx_fmt%3Djpeg)

OpenBSD 8.0 是一次重大升级，带来了更广的硬件兼容性、更强的安全性、更大的虚拟地址空间，以及对现代架构的支持。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=778e4015&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VPQqHC66RJFpttVIMWG83T3lWHahUD4bvhxlKSayjeV2ibvC5ydqklP9QHDPD3qHJM07TV3IfHstjA%2F640%3Fwx_fmt%3Dgif)

作者 | Sergio De Simone

译者 | 平川

OpenBSD 8.0 是一次重大升级，带来了更广的硬件兼容性、更强的安全性、更大的虚拟地址空间，以及对现代架构的支持，包括对 Intel Arc A 系列显卡的支持、ARM64 休眠功能、RISC-V 改进以及增强的虚拟机支持。

OpenBSD 8.0 在硬件和虚拟化方面的关键改进包括：AMD64 内核的虚拟地址空间 从 4 GB 扩展至 512 GB，使其能够映射拥有超过 4 GB 显存的显卡； 通过 vmm/vmd 支持多处理器虚拟机，每个客户机最多可以拥有 64 个虚拟 CPU，并改进了虚拟硬件和客户机兼容性；扩展了对 RISC-V 的支持，包括 “V” 向量扩展和高级中断架构（Advanced Interrupt Architecture），从而提升了与新型处理器和平台的兼容性；支持 arm64 休眠模式，同时利用 AES 指令实现了更快的交换加密。

尽管 OpenBSD 8.0 引入了对基于 DG2/Alchemist 架构的英特尔 Arc A 系列 GPU 的支持，但 NVIDIA GPU 仍然不在支持之列，部分原因在于 NVIDIA 并未像对 Linux 和 FreeBSD 那样，为 OpenBSD 提供专有二进制驱动程序。

OpenBSD 8.0 还扩展了外设支持，包括 riscv64 K3 PCIe/USB3 组合 PHY、SpacemiT K3 SoC 和 PCIe 控制器，以及 Intel E610、Panther Lake 和 Wildcat Lake 以太网设备。该版本还为三星高级 BIOS 接口（SABI）、Rockchip OTP 存储器以及三星笔记本电池监控器提供了新的驱动程序。无线适配器的支持范围也得到了显著扩展，包括在 qwz 驱动中对高通技术公司 WCN7850 无线网络的支持。

OpenBSD 8.0 中的 httpd 守护进程包含多项增强，包括支持 自定义 HTTP 头、用于请求过滤的头信息拦截 / 丢弃规则、经过改进的 HTTPS 默认加密算法，以及静态文件缓存控制。

在安全方面，OpenBSD 8.0 继续 将安全作为首要任务，并拥有出色的安全记录：

> 我们始终为 OpenBSD 三十余年的安全记录感到自豪——在默认安装中仅出现过两个远程安全漏洞。

新版本集成了 LibreSSL 4.4.0，针对 AIX、FreeBSD、macOS、MinGW、NetBSD 尤其是 Windows 系统，引入了大量兼容层修复，同时还进行了多项内部改进。此外，该版本还带来了 OpenSSH 10.6，禁用了基于 LZ77 的 SSH 压缩功能，并拒绝在命令行用户名中使用 $ 和 \ 字符，以缓解潜在的 shell 注入漏洞。除此之外，该版本还包含其他多项增强功能。

关于这个新版本，Hacker News 上有一个帖子主要讨论了 OpenBSD 的几个重要方面。用户 ctolsen 强调了该系统的简洁性及其对传统 Unix 哲学的遵循：

> OpenBSD 给人的感觉正是 \*nix 系统应有的样子。初次运行 ps aux 时，只列出大约 10 条。pf 设计得非常合理。man 页一如既往地出色。对安全与密码学的重视、服务管理、pledge/unveil 功能……

使用 OpenBSD 已近 20 年的 用户 nanolith 盛赞该系统在升级过程中的稳定性和一致性，并且指出：“它非常稳定，以至于我在升级时几乎察觉不到变化，除非特意去找。”不过，他也指出，鉴于 OpenBSD 不支持 ZFS、Btrfs 或 GeFS 等高级文件系统，对于大型服务器而言，它可能并非最佳选择。

原文链接：

<https://www.infoq.com/news/2026/10/openbsd-8-released/>

声明：本文为 InfoQ 翻译，未经许可禁止转载。

点击底部********阅读原文********访问 InfoQ 官网，获取更多精彩内容！****

**END**

**转发，点赞，在看，安排一下？**![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=07743c14&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FhLLZnAbUwNhPfdsLSlEjrQ4AWIhsrln2InLuwekX9d6o25MY7FJiay5cHOGeLxj2KE4PnNtzA5CojibEAkY73WfPywThWOU8Q5xjGsazuoRLc%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D9)

今日好文推荐

[具身智能没有“速胜论”：从 70% 到 99.999%，机器人走出实验室还有多远](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297878&idx=1&sn=f9cb7c839949ed4c00abcb4acc925659&scene=21#wechat_redirect)

[叶军（不穷）的创业构思、待办、未来策略，以及8个值得追的问题](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297836&idx=1&sn=1cab01bbb010dc7db0c71aab00973513&scene=21#wechat_redirect)

[黄仁勋杀回英伟达，董事会全票同意！老黄：迫不及待投入工作](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297803&idx=1&sn=b07d30198af3bc60c5c1720c36bb2484&scene=21#wechat_redirect)

[GLM-5.4 编程能力暴涨、3D惊艳，但推理变久了？智谱押注双路线：首发Loop架构，下一代继续 Scaling](https://mp.weixin.qq.com/s?__biz=MjM5MDE0Mjc4MA==&mid=2651297766&idx=1&sn=21b855566f7531c9c4b2c5d12ad21cfa&scene=21#wechat_redirect)

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=23e01128&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_gif%2FYriaiaJPb26VNBX66P2F9dF2yuYfbcibGMuaBYgvK62MGPE9HhgU2vptFAUZdaO2cGKCsP4h1DnibIGywKSkFv9b6g%2F640%3Fwx_fmt%3Dgif%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D2)

[阅读原文](https://www.infoq.cn/article/ENG8g3E0RX3IiuvgD7BG)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=6cb3fa1f&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMjM5MDE0Mjc4MA%3D%3D%26mid%3D2651297979%26idx%3D3%26sn%3De321eb4cceebffaf6ea9b63d6aa65540)
