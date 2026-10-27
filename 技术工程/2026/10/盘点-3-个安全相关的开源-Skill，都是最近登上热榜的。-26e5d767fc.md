---
title: "盘点 3 个安全相关的开源 Skill，都是最近登上热榜的。"
source: "逛逛GitHub"
category: "技术工程"
score: 70
published: "2026-10-27T10:03:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538101&idx=2&sn=078856eda8d5566656a5ef45fdd0f971"
tags: ["security-audit-skill", "NVIDIA OpenShell", "Agent沙箱"]
---

# 盘点 3 个安全相关的开源 Skill，都是最近登上热榜的。

盘点Cloudflare安全审计Skill与NVIDIA OpenShell等三个面向Agent的安全开源项目。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538101&idx=2&sn=078856eda8d5566656a5ef45fdd0f971)

## 内容

原创 逛逛 2026-10-27 10:03 北京

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=aa5ba6f7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FM2ibDBMdECU2a4SxkCx4KmNPrt2McZvhI9jITa2CktVCmkibluttqU8GKYA6ibnDQwZ6D8I7SickicT0cAnTUm6YKr86hibibQLuHkoNGicF4bWEdKk%2F0%3Fwx_fmt%3Djpeg)

**01

**Cloudflare 开源的安全 Skill****

确实最近一周有很多安全相关的开源项目获得了很多的 Star。

具体因为啥，应该大家都知道，就是那个 PHP 的漏洞吧。

比如第一个推荐的开源项目就是 Cloudflare 开源的 security-audit-skill。

能让 Agent 按照一套完整流程检查代码里的安全问题。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=1cbea6af&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU3KJLoKEJF9c5wJxu0CXGbz9Ktld6lIOjSs6bwdib3BWicwxkTGXHRXTAz5w5rNwt49tWKwAic6bjYCjH54R8WFjyqrdjriauA12K4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)![](https://mp.weixin.qq.com/s?__biz=MzUxNjg4NDEzNA==&mid=2247538101&idx=2&sn=078856eda8d5566656a5ef45fdd0f971)

它会先梳理项目结构和外部输入，再把不同部分交给独立的 Agent 检查，最后整理成报告。

发现问题后会换一个 Agent 来复核。

验证者会尝试推翻前面的判断，追踪相关代码，检查漏洞成立需要满足的条件。

比如一个下载接口看起来缺少权限检查，还得继续看看，调用它之前是否已经做过身份验证。

把这条路径查清楚，才能判断它到底会不会暴露数据。

最后的结果会区分已经确认、仍待验证和已经排除的问题。

你可以看到哪些线索有证据支撑，哪些还需要继续查，后续也更容易跟进修复。

```
开源地址：https://github.com/cloudflare/security-audit-skill
```

**02

**给长期运行的 AI Agent 设定访问范围****

NVIDIA OpenShell 能把 AI Agent 放进隔离环境，并通过策略规定它可以接触哪些文件和网络服务。

对于准备让 Agent 持续执行任务的开发者，这些限制会影响它能承担什么工作。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e7d2037a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU1cNlEzxj6B9WYUlmgM9NVPjaEBX19V5AmVQKhyWS6SgqmedxeNvm5ibsplahGGNL7x5zovSJC44VJboXhqu0DAKsuiciba4hCaf4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

例如，让 Agent 维护一个代码项目，需要给它读取源码、下载依赖的权限。

电脑里的私人目录和其他业务资料，可在它的访问范围之外。

OpenShell 会在运行时检查文件访问、系统调用和网络连接，把配置好的规则落实到执行环境中。

它也处理访问服务时用到的凭据。

发往批准端点的请求，由运行环境注入真实凭据，减少 Agent 接触密钥的机会。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d7662dfa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FM2ibDBMdECU0YM0qQEIhf8FI8jmJ69jS2BicVHYoYht01olVdoq0ic6NAMnSkLxk7aA6ohQzj3icZf0CxKebURvkUS0Eb1IxfMGEHJgbHHYBj70%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

当任务需要扩大访问范围时，策略变更还会经过检查，可能带来风险的新增权限需要人工审核。

上手时，需要先准备符合支持要求的系统，以及容器或虚拟化环境，再安装命令行工具、创建沙箱。

默认沙箱是最小化的 Ubuntu，里面没有预装 Agent，还需要按文档继续配置。

它适合愿意花时间管理权限、运行环境和访问策略的开发者与团队。

```
开源地址：https://github.com/NVIDIA/OpenShell
```

**03

**安全测试经验 Skill****

Claude-Red 把不同领域的安全测试方法整理成 Skill。

内容包括 Web 应用、身份认证、云环境和接口安全。

也包括整理证据、撰写报告的方法。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6135dc34&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU3hN2XyTy5cQU1qF6xnv0k4jDAiaNx6QptBU0lHQBNb2oIxib49Zh6cpQ821sIXpfVSvVXbBStLHDCCnneHdVSYmk3Ucn5MP0vno%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

这些 Skill 可以帮助 Agent 梳理检查方向，确定需要观察什么现象、下一步怎样验证。

到了写报告的阶段，又能参考相应方法，把证据、影响和修复建议交代清楚。

这样，专业经验就有了一套可以反复参考的工作步骤。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=906e6a79&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FM2ibDBMdECU1icxrMR4XdtCkRlsolbUYgzJVSo6J4ZNnuaUSmIt226xzZnicyL4OXxMKeyTZLMb2jwwDwpaANeyQGibWRQVGW4hEhbvQO4cTn0Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

我看了一下，这个 skill 其实更适合有一定基础的安全从业者，用于授权测试、漏洞研究或 CTF 训练。

```
开源地址：https://github.com/SnailSploit/Claude-Red
```

03

**点击下方卡片，关注逛逛 GitHub**

这个公众号历史发布过很多有趣的开源项目，如果你懒得翻文章一个个找，你直接关注微信公众号：逛逛 GitHub ，后台对话聊天就行了：

![图片](https://wechat2rss.bestblogs.dev/img-proxy/?k=020d9acb&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FePw3ZeGRrux2sRxwJzmfe1lK8ic33XvtVPsIPCMV7hjicmScibtxIZ1NsjXxNoVNMb3zLy32Al7PSpfbVAtrACYqQ%2F640%3Fwx_fmt%3Dother%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26wx_co%3D1%26tp%3Dwebp%23imgIndex%3D11)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=8e93d9ea&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzUxNjg4NDEzNA%3D%3D%26mid%3D2247538101%26idx%3D2%26sn%3D078856eda8d5566656a5ef45fdd0f971)
