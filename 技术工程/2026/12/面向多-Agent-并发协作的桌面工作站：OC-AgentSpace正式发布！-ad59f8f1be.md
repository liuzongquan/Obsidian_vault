---
title: "面向多 Agent 并发协作的桌面工作站：OC AgentSpace正式发布！"
source: "腾讯云开发者"
category: "技术工程"
score: 74
published: "2026-12-01T08:45:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698414&idx=2&sn=4bb08afdf1fc5e2862629eb7c1c9c4db"
tags: ["AgentSpace", "OpenCloudOS", "多Agent"]
---

# 面向多 Agent 并发协作的桌面工作站：OC AgentSpace正式发布！

OpenCloudOS推出AgentSpace桌面工作站，为多个Agent提供独立图形桌面与统一管控观测面板。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzI2NDU4OTExOQ==&mid=2247698414&idx=2&sn=4bb08afdf1fc5e2862629eb7c1c9c4db)

## 内容

腾讯云开发者 2026-12-01 08:45 广东

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=358f6934&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_jpg%2FZRhjO8xAWr4GQsqbLmSfEibFZ2ac7fSUaSVZNR4C3Uv7qVibCSgAr5sorLicOYSJAlxSHFWVGlWaibObWR6aRIrSpyQO5IbSqej37mltJDpLWeM%2F0%3Fwx_fmt%3Djpeg)

OpenCloudOS AgentSpace——给云端Agent盖一个真正的"家"！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d6aac159&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FVrmtbm3HWol6kHSOydicWmMNOG63f3HuCuq0qndh1DicdOtVA1ia8LhFQsSuXseVAIY1aU2BL7XwyEgSYwYqnkLpg%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D0)

使用 AI Agent 处理长周期任务，或并发运行多个 Harness 时，很多开发者往往会遇到这样的难题：如果跑在本地电脑，GUI 操作与浏览器任务会持续占用键鼠焦点和系统资源，干扰日常开发；如果迁移到云服务器，传统 Linux 云主机又只有命令行终端，缺乏图形桌面现场，遇到异常卡死时既无法直观排查，也难以人工介入。与此同时，多个 Harness 分散在不同终端窗口中各自运行，任务状态、资源开销与安全边界都处于缺乏统一管控的状态。

基于这些痛点，近日，OpenCloudOS 正式推出面向多 Agent 并发协作的桌面工作站——**OpenClou****dOS AgentSpace**。

它将完整操作系统、真实图形桌面与Agent运行引擎，封装为一个系统镜像，让个人开发机秒变"专属 Agent 工作机"，并兼容任意主流 Harness：

* **统一的工作台面板：通过统一侧边栏，实时掌控所有Agent运行状态，消除多工具切换带来的上下文割裂；**
* **可视的现场：每个 Agent 配备独立的图形桌面，支持后台并发执行代码与 GUI 软件操作，用户可通过浏览器实时查看现场并随时人工接管。**
* **开箱即用的观测与治理：内置 Token 成本统计、调用链回溯与内核级行为采集能力，让云端 Agent 的持续运行透明可控。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=dcb7f471&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSFZQXfWQc1EoaetROYWjpibnBCss5a6lN9thRaMTcIJPjZicaNN1N8spyZezVPXRMMSxaLibOiaPSszwH5icWHZmUS2Y2n7FzWzUs4Q%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D1)

图1：AgentSpace 核心能力展示——给云端Agent盖一个真正的"家"

## 一、在统一控制台里管理多个Harness

### 1. 多Harness的工作台

AgentSpace 将所有 Agent 会话收敛到同一个 Web 控制台中。无论是哪个 Harness 驱动的实例，其运行状态、当前进度与历史产出均在同一面板内实时呈现。开发者无需在不同客户端之间频繁切换，即可在单一视图下完成多任务的派发、监控与结果回收。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=adf27d36&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSHiaCSBbf7gWoiaAJV6p57J2a41B3baMjkq3lBMticyQx97h7XzawMaw4vnRcBzrCyRm1YSYTmLj5ypw2l6SuKhwgnbhwWDlGnxjc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D2)

### 2. 每个 Bot 专属图形操作环境，用户看得见接得住

• **看得见**：对话流与远程桌面同屏展示。AI 光标的移动轨迹、拖选、点击动作，以及界面控件识别、键盘输入和应用交互过程均在画面中实时呈现。

• **接得住**：遇到验证码或需要人工介入时，开发者可直接点击桌面窗口进入全屏接管模式，用自己的键盘鼠标完成操作，随后交还 Agent 继续执行。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=93dedb67&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSEIe5vSNutlCG5wuBhzp7nqld86WQ7GUazDqAaDriaPOlCXYMchwrdc5LJiaRf5aJyia2pWumDknibW5a7h4261mVVGBoo8vWLOWRA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D3)

### 3. 跨 Harness 协同与自主扩展

当单一 Agent 难以独立完成复杂长链路任务时，AgentSpace 提供了跨引擎通信、动态扩缩与远程调度机制：

• **跨 Harness 异步消息互通**：不同引擎的 Bot 之间可通过内置的 send\_message 像发邮件一样互相传递文本、截图与产出，侧边栏实时联动流转状态。

• **Agent 亦可自主创建新 Bot 分工**：不仅人类可新建，Agent 执行长任务时亦可通过系统 MCP 自主创建新 Bot 分担任务；每个 Bot 都拥有专属独立的 X11/VNC 桌面与浏览器，可在后台并发操作真实软件而互不干扰。

• 通讯软件直接远程调度：出门在外无需打开电脑，开发者可通过企业微信或微信等 IM 软件向 Claw 机器人（IMate OpenClaw/Hermes） 发送消息，由其作为云端调度，直接在系统内创建并编排多个 Bot 在各自桌面上并行执行任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a12584ab&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSFSC6DWcfjPbwjp8Gnc7IAsMUrJw18L9icRa16cnvSFgyjSH65hGHVpy9RHL0hoteusiarG4cQF50u7eMbvXem4JKWYynMMTtEkE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D4)

### 4. PC / 手机端均可随时访问工作台

开发机在云端持续在线，开发者无需复杂配置，通过任意浏览器即可随时随地访问工作台。无论在工位还是移动场景，都能在手机或 PC 上自由切换查看各个桌面的运行进展。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c094218&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSGPFOibAyFqBUTFmTqlia1YVhEu5b6TxiaBN0iaA4SCrUm2L4CngB63zft494KCgfSicN9wZbxibosX6t0SqGhx7DHbfNuELx7MXqb64%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D5)

### 5. AgentSight 观测多Agent资源消耗

多 Bot 在后台并发执行长周期任务时，最棘手的问题是“异常死循环导致 Token 持续空耗”和“黑盒操作却无从感知”。为此，AgentSpace 控制台同机集成 AgentSight 观测面板，从成本、调用链与系统行为三个维度提供全链路可观测性：

• Token 成本核算与异常开销识别：跨 Harness 统一汇总历史 Token 与人民币估算费用趋势、自动生成费用周报，并精准识别“失败重试循环”、“低缓存命中”等典型浪费，避免无谓开销，让每一分算力花在明处。

• **任务调用链完整回溯**：清晰还原主会话与子 Agent 层级，从用户指令、模型回复一路下钻到每次工具调用的参数与返回结果，并实时展示关联进程的 CPU 与内存占用。

• **系统级行为与风险核查**：支持按需开启内核级深度采集，直观查看 Agent 实际发生的文件改动、网络端点连接与子进程活动；对工作目录外写入、sudo 提权执行、敏感路径访问等高风险动作，自动提炼诊断线索。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3e261393&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSGxebG9PzfHtADS6lhpicdfsDsB6icys68VS3JvQaeVfOJYl0JwarbFLrm3FMHG3ECypaIM0s3h5JJomxdg5Krxn1FC90HQFiaDsA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D6)

## 二、开箱即用的组件套装

除了统一的管控与观测面，AgentSpace 在操作系统yum源中预置了常用桌面软件与三大标准执行环境，免去了手动下载与配置的繁琐流程。

### 1. 软件源自带桌面应用全家桶

| 分类 | 软件 |
| --- | --- |
| 办公 | LibreOffice、WorkBuddy、腾讯文档 |
| 浏览器 | Chrome、Chromium、Firefox |
| 即时通讯 | 微信、QQ |
| 娱乐 | QQ音乐 |

### 2. 自带computer-use /mobile-use / browser-use执行环境

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=de7b31ec&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSHwEUjuQUUDTMIiag0kKkonJux99IB4asfP6NGns4C9vMSuVCibL0gYAYN7YKmzG74ibx3daCeiaOEp6m4iaXNeTdbAzNiaEERwPeQbg%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D7)

## 三、部署与上手指南

### 1. 获取与部署镜像

AgentSpace 提供 **ISO 与 qcow2 两种镜像格式**，支持**本地虚拟机部署或公有云导入部署**。**建议实例规格配置为 2 核 8GB 内存及以上。**

## 方式一：下载官方镜像

可前往 OpenCloudOS 官方镜像站下载最新构建版本（包含 ISO 与 qcow2 镜像）：<https://mirrors.opencloudos.tech/opencloudos/9/AgentSpace/>

## 方式二：存量 OpenCloudOS 9 节点原地升级

对于已运行 OpenCloudOS 9 的存量机器，可通过安装器完成原地升级：

```
# 安装相关软件包  
sudo dnf install -y agentspace-installer &&sudo agentspace-install  
  
  
# 备注：如您未安装 OpenCloudOS epol 源，请先执行以下命令安装，如已安装，直接执行上面的rpm包安装命令即可  
sudo dnf install -y epol-release
```

说明：对于内网或无公网的环境，可使用安装器对应的 rpm 离线安装包；由于 AgentSpace 依赖软件源中的多个组件，建议通过内网镜像源进行安装。

安装完成后，通过 VNC 登录桌面并打开 AgentSpace 工作台，即可开始初始化配置。

## 方式三：在腾讯云 CVM 上导入自定义镜像

若在腾讯云服务器（CVM）上部署，可参照以下流程导入镜像：

1、进入镜像导入页：将下载好的 OpenCloudOS-AgentSpace-9.6-xxxx.x86\_64.qcow2 镜像文件保存在本地，登录腾讯云云服务器控制台，在左侧导航栏依次选择 【镜像】 → 【导入镜像】

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=4c8b7b1e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSH8ibUwxfb1v5F4dicAwHDjIDicWNAA960pax7sBZBjiaehbPia7g6NCer66jjjPr7sSBBOic5Ky8gu9X7gv8xySSvw970ztibw6nCySQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D8)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7c16d504&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSHWrjIKK8kccq0PJca8vQicIyQE1DKv4b87hyicZ22KyMBPqY5plSibJJ3uRyDhjbCOTQR6QXRicgkfMDZuNBWngHOmXEJfbLlaiayY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D9)

2、**上传镜像至对象存储**：在导入准备页开通对象存储服务并创建存储桶（Bucket），将本地的 qcow2 镜像文件上传至该 Bucket。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d3dee9c7&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSEYicHxicc0lqRbd9HzSOqLfG9AkkIOLDrtAth2e3TB3gf0xxjGYtAjcwMBFWInuQwf3ia1ZrrQNA6Ft6CIiaHhZic2DS2DEzRHfqU4%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D10)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=27869ea1&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSFyQl50ckU6iaiaeic5Ak9sqfJflo0libTq4Lia0icLfMacN2QQsSju2pnK2lHW5mroNTchm65icKHjD580fwDalx1nuGn5iakdDmEqxSk%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D11)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=d70ab24c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSEibWlhGzC0Qk8WvXJEOzibBMicBlib0jtf4oh98K6e2ImUECziaNoEcO3UibCHJQhbSlnARkMnYV3R4470am5zSZqlD4qjeamU8icv9I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D12)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=a80a45b3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSFotfNV9lA8Q1JEWQrAIHOtB7uyibonPzqU217qsKElGs9hrjLBleQbnXYAPpiaGz1C0UNFEbw97C4TRsNH7fQ4I59GJ9e9BjyXs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D13)

3、**执行镜像导入**：返回导入镜像页面，选择与目标 CVM 实例相同的地域，从 COS 列表中选中已上传的 qcow2 文件，填写镜像名称后启动导入任务。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=693bbfce&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSHvMwwrpPD8DbGaoKEib3EpSDIJicXqAvIqIsQOuc1gPsSenXmXItQaSp4sG7BzT2sy4icNEybdniaWm1vPleyTCfCCFR4mX6ZK1aI%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D14)

4、**重装系统切换镜像**：镜像导入完成后，在 CVM 实例列表操作栏选择 【重装系统】 → 【自定义镜像】，并指定刚导入的 AgentSpace 镜像。重装完成后，通过控制台 VNC 登录 即可执行首次初始化。如图：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=5cb25059&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSE9BGibkn2ibYla5DXwNdOgpJSEsXhCF71qLdcBkQZVCSRVemSPSpHKyWDMFtE1Onh7eQuQUvClx4ibx8hGYsNAGVTOcxIr8KUo5I%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D15)

### 2. 初始化配置

**a. 打开工作台，设置面板访问密码**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e64d242c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSGOPAmjFdGLecs6l9TgPnmvl2LwprCmUjOrSl8icaic5g2ViaEMBM7Siby4MTun5TR0X3ezBh1amD8OMZytYLkpFZbWm60EVwNvDjA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D16)

在云平台实例详情页记录工作机的公网 IP，并通过 VNC 控制台 登录系统桌面。在自动弹出的初始化向导页面中设置面板访问密码，点击【下一步】。

说明：如果桌面未自动弹出初始化向导，可双击桌面上的 **Agent Space 工作台**，或在 VNC 的浏览器打开 <http://127.0.0.1:8888。>

**b.****配置****HTTPS****外部****访问**

选择**开放 HTTPS**，使用默认的**自签名证书**。在【**访问地址****】**输入工作机的 IP，点击【**完成设置****】**。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d7074d5&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSEriccr9vt6t6PmKpTEwnsMiaNYW5G60bERVULaqOnYowSsdo9p1wjIMrq6YPzzicQz7V109iaWCCT9pn2fbI6eiaZnhAvmz4XvFvJc%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D17)

**c. 获取面板连接地址**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=bb0a35d4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSGYRBsnQdwHQYBAeG9G0ISYzvb1UalFfH68OupHiaNx7dicwYaA9IqLmE41m96IudzicF9A28pia9rU9ibUgRePMDFVhgRibq44Jic788%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D18)

初始化完成后，系统会生成连接配置单。复制完整的 HTTPS 访问地址后，即可关闭云平台的 VNC 窗口。

**d. 从本地电脑浏览器访问面板地址**

在本地电脑浏览器中打开刚刚复制的 HTTPS 地址。由于默认采用自签名证书，首次访问时浏览器会显示安全提示；核对访问地址与配置单一致后，在 Chrome 中点击 **【高级】→【继续前往】。**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=cc48f2ee&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSEFDSicBPYxGuE4HeqBQO3msKiawK1NpRRfXQ7ybMmyGVo8J222AoibXYMsOUhl8tribrHfvg2FI32JrEicH9Dvg2OtZCBDa1KSprFs%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D19)

**e. 登录工作台**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=3de2da69&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSFtPWF5Jm0SCu8ddvHKowncdGIdySfDKrick1VwWeZdNq0Yb57nD3FAiaqiaIMxWdmETjFwYkt0CGbkmou85ZJ67TCyrfedKDTN5U%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D20)

在登录页输入步骤 a 中设置的访问密码，即可进入 AgentSpace 工作台。

连接排障说明：

* 若本地浏览器无法打开面板，请核对完整 URL（包含 https:// 与端口号），并检查云服务器安全组规则是否已放行对应端口。
* 登录后如需再次查看连接信息，可在工作台 【设置】→【访问安全】 中找回连接配置单。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=8d757498&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSHkyhrH3xAjmy6icqibpRhHl6YOkTTUOPhQIkE9Eo8VwSp3Luv2PwjW8I49DIsySHOasV2Q5R5jVSzXNGMqva1nia1oR0ibAELoRPE%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D21)

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=b39183a6&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSG9Bgttm1O3pJ2lwt2pG0mVCx1AxKM53xolzTVQbZyeRU6RPVH6eNEudJUVPpgEXlnsYFmwHrbFSKvOLeLFnPWyJTbEgFJoCd0%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D22)

**体验 OpenCloudOS AgentSpace**

**赢社区限定周边！**

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=46c4f2fa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSGg7D7CZp4Q2WM43rno9xGwvKmg3Avx9ylgaoibksK3r4OMaoo6ibkvY1L965MkXRfnLhcndDVjeibeXf927b7KNxVppYDJ0nrgGU%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D23 "undefined")

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=7a447775&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2F32NFGWstQSFTJRKZTMOZjoUasnKhCmXqW5eZkOqic7nB8fG8YgcgvKzYUd1bmX9dVbQDicdwszo3aJWKBug7cyU5ibMWoVxduK4opsbAZ7z1Xw%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D24)

欢迎大家上手体验 OpenCloudOS AgentSpace，我们准备了 3 重定制好礼，**名额有限，先到先得**：

**🌂玩法一：提建议，赢「OpenCloudOS 定制雨伞」（共 10 把）** 在本文评论区留言，提出对 AgentSpace 有价值的改进建议与功能期待。被官方精选的前 10 条留言即可获奖。

**🎁玩法二：晒安装截图，赢「惊喜盲盒」（共 15 个）** 参照文末指南完成 AgentSpace 部署，截取一张你的工作台或远程桌面实跑画面，私信 OpenCloudOS 公众号。前 15 位完成真实部署打卡的开发者直接获奖。

**👔玩法三：发体验文章，赢「OpenCloudOS 定制卫衣」****（共 10 件）** 体验后在 CSDN、知乎、掘金、公众号、小红书 等任一外部平台，发布原创体验笔记或实测文章（不少于 300 字 + 实测截图），并私信 OpenCloudOS 公众号，附上文章链接。前 10 位符合要求的作者即可获赠定制卫衣，优质文章还将获得 OpenCloudOS 官方公众号署名转载推荐！

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=9c46f784&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2F32NFGWstQSFeibJzvoYRnktVeXLHZTseDe0e9vIJz6nicGwS70uHicqfHysmuwN2icrnFUVPzhf5O1ibS4qbXJWlsg0MXxH1vn8uYslHKiagYn6Ls%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D25)

*OpenCloudOS 开源社区是由操作系统、云平台、软硬件厂商与个人携手打造中立开放、安全稳定且高性能的 Linux 操作系统及生态。目前已实现从源社区、商业版、到社区稳定版全链路覆盖，旨在输出经海量业务验证的企业级稳定操作系统版本，为行业解决国产操作系统上下游供应问题，促进基础软件可持续发展。*

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=056d67ea&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_gif%2FVrmtbm3HWolLgsQ5gibYbJerNGYVu0lAEvqXsW1MMazYP85bZTcLDTPwNOpibg0ibHXK5QLSsGPF3piaYvAUQu8shQ%2F640%3Fwx_fmt%3Dgif%26from%3Dappmsg%26wxfrom%3D5%26wx_lazy%3D1%26tp%3Dwebp%23imgIndex%3D1)

[![](https://wechat2rss.bestblogs.dev/img-proxy/?k=51f5efa3&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FVrmtbm3HWokyfBQeVFRdTxQDbYP77rJ3lzVBkT7oIprziapaiblLdwQs2zcFOgHJ5UL3MGd9y3jRFPpibooS3elzQ%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg%23imgIndex%3D27)](http://mp.weixin.qq.com/s?__biz=Mzg3MTY3NDU3Mw==&mid=2247494073&idx=1&sn=a160499c433e7b6c21afda4a3dac961e&chksm=cef84e1bf98fc70d9442a664a650acde31b05c9bb5de476a55e5251a38e0edeeadada25edf30&scene=21#wechat_redirect)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=de243d24&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzI2NDU4OTExOQ%3D%3D%26mid%3D2247698414%26idx%3D2%26sn%3D4bb08afdf1fc5e2862629eb7c1c9c4db)
