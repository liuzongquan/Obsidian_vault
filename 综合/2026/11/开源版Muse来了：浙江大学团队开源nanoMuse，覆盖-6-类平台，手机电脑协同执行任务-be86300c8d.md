---
title: "开源版Muse来了：浙江大学团队开源nanoMuse，覆盖 6 类平台，手机电脑协同执行任务"
source: "魔搭ModelScope社区"
category: "综合"
score: 82
published: "2026-11-03T17:30:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515222&idx=1&sn=c1e09d71b5a61bf8961d111408e5f1ae"
tags: ["nanoMuse", "跨平台Agent", "浙大开源"]
---

# 开源版Muse来了：浙江大学团队开源nanoMuse，覆盖 6 类平台，手机电脑协同执行任务

浙江大学团队开源跨平台个人智能体nanoMuse，覆盖6类平台，支持手机与电脑协同执行任务并在敏感操作前等待确认。

[阅读原文](https://mp.weixin.qq.com/s?__biz=Mzk3NTc1NTU0Mw==&mid=2247515222&idx=1&sn=c1e09d71b5a61bf8961d111408e5f1ae)

## 内容

魔搭ModelScope社区 2026-11-03 17:30 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=6b0ff1fe&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2Fia2awwZLWFZRVqHwltWEGqmDRDxavCOKmGgNBAX4VBTNfdibocarKe9iagzRPhMrPabtr4DRtxHVpJNeHJEic06p2FLBYGianUT6jdRZfPkqCA8I%2F0%3Fwx_fmt%3Djpeg)

浙江大学团队开源跨平台个人智能体 nanoMuse，支持 Android、iOS、macOS 等六大平台协同执行任务，实现手机与电脑间的无缝联动。

浙江大学研究者 Guangyi Liu、Yong Liu、Jiangning Zhang 开源了个人智能体 nanoMuse。它希望把分散在手机和电脑上的任务串联起来：用户可以从手机发起请求，把任务交给电脑继续执行；即使 App 退出，任务也能在后台运行，遇到删除、付款等难以撤销的操作时，再停下来等待确认。  
nanoMuse 覆盖 Android、iOS、macOS、Windows、Linux 和网页 6 类平台，手机端、桌面端、网页控制台及设备中继均以 GPL-3.0-or-later 协议开源。用户既可以使用社区中继和免费模型额度，也可以接入自己的 API Key、自建中继。当前最新版本为 1.0.9 Tiller， GitHub Star 数已超过 3.1k。

### 开源地址：

论文链接：  
<https://modelscope.cn/papers/2610.08699>  
代码仓库：  
<https://github.com/nano-muse/nanoMuse>  
项目主页：  
<https://nanomuse.cn/>

**01**

**不只连接云电脑，让智能体用上自己的设备**

许多 Agent 可以在云端通过浏览器和 API 完成任务，但无法直接操作用户手机中的原生应用。如果订单信息在手机里、表格在电脑上，用户仍需要手动搬运信息，或者向不同助手重复描述需求。  
nanoMuse 解决的是这种跨设备断点。例如任务需要“从手机找到订单号，再填入 Mac 表格”：手机读取信息，电脑处理文件，其他设备查看结果。下图中的手机、电脑和网页共享对话，分别承担不同步骤，不同端上的聊天窗口相互关联。  
多设备协同示意：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=10a57c79&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2Fia2awwZLWFZSQ4CJic8W4PFduYRdBejLhpeepicKLrauwicS0HgabxtKpT7TWkSkv2UiayoW7NicT6nOeicUDTK8M3BafaEZpm4IPqGS6fzRIzPTpo%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

多设备之间的系统实现：Android 和桌面端各自携带智能体、工具和权限检查模块，通过Hub 与中继交换消息和委托任务，网页连接后端运行时，iPhone 和 iPad 可以参与对话及审批，但受 iOS 限制，不能操作其他应用的屏幕。  
下图nanoMuse的系统设计，图中上半部分是各设备的执行环境，中间是连接设备的中继，底部是可选择的模型服务。单设备可以使用自己的模型密钥独立运行，多设备协同则需要中继；中继代码同样开放，可以自行托管，模型可以自由选择。

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=54008fdc&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZQvwWr0hoicNxb7icqYvkjna0ybwSqqvEbyBd1yu6qXicUictDnXCgdKwG7bzib3DpNkic589MQ4uF4sxia405en6eSTWeLWwQKIxrhyY%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

和Muse、OpenMinis的对比：

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=f2719bf4&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2Fia2awwZLWFZS3G3A0SJViaQ8mZKXIB9gibd68Y8MPUuJ3kia8RcrNSBhk0vicrOfRm8Ykt8yrqHMeH8WHobyan4f1IaibicP4fibAaW8PR8hAaa8wnA%2F640%3Fwx_fmt%3Dpng%26from%3Dappmsg)

**02**

**本地部署与手机联动**

推荐使用 nanoMuse 桌面客户端搭配手机应用：电脑负责执行本地任务，手机用于提交指令、查看结果和处理授权确认。以下以魔搭 API-Inference 提供模型推理，无需在本地下载模型或配备推理 GPU；设备联动使用 nanoMuse 的账号与中继服务，与模型接口分别配置。

### 电脑与手机安装

电脑端从官网下载对应安装包，支持 Windows 10 及以上、macOS 12 及以上和 Linux x64。桌面客户端已打包运行依赖，无需另外安装 Python 环境。  
手机端通过官网入口安装 Android APK，或通过 TestFlight 安装 iOS 版本。需要操作电脑桌面时，优先使用桌面客户端，而不是 Docker 容器。  
客户端下载：

<https://nanomuse.cn/>

### 接入魔搭 API-Inference

使用魔搭 API-Inference 前，按平台要求完成阿里云账号关联与实名认证，并在魔搭个人中心创建 Access Token。模型是否支持 API-Inference、调用额度及限制，以模型页面和平台说明为准。  
访问令牌：

<https://modelscope.cn/my/myaccesstoken>

示例模型：

<https://modelscope.cn/models/Qwen/Qwen3.5-35B-A3B>

在 nanoMuse 的模型连接设置中添加自定义 OpenAI 兼容接口，填写以下配置：

接口类型：OpenAI 兼容 / Chat Completions

Base URL：<https://api-inference.modelscope.cn/v1>

API Key：你的魔搭 Access Token

模型 ID：Qwen/Qwen3.5-35B-A3B

这里的 OpenAI 表示接口协议，实际请求发送到魔搭 API-Inference。  
电脑和手机需要独立调用模型时，应分别配置接口和访问令牌。API Key 不会随 nanoMuse账号自动同步，也不要把令牌放进聊天消息或任务正文。

### 登录账号并连接设备

在电脑和手机上登录同一个 nanoMuse 账号，并使用同一个中继服务。使用官方服务时，无需额外部署服务器；仅填写相同的魔搭模型接口，并不能让两个设备自动连接。  
登录后打开 Devices（设备）页面，确认电脑和手机均出现在设备列表中，并检查目标设备的在线状态。后续通过设备页面的“Ask this device”入口，或在消息中使用 @设备名 ，即可把任务交给指定设备执行。

### 从手机向电脑提交任务

假设设备列表中电脑的名称为 Mac ，可以在手机上发送：

@Mac 计算每月储蓄 3000 元、一年的累计储蓄，

并把计算过程和结果写入你的工作目录 savings.txt。

电脑会在自己的会话中执行任务。需要授权的操作会出现确认请求，手机端可以查看任务回复并处理授权；电脑端也可以查看或停止任务。  
生成的 savings.txt 保存在电脑的工作目录中。会话同步主要传递文本，不代表生成的文件或图片会自动复制到手机，需要文件时应另行传输。  
电脑执行任务期间应保持开机、nanoMuse 在线，并具备任务所需权限。如果手机作为被调用的目标设备，应用需要保持前台打开，不能依赖后台持续在线。  
Android 在开启 Hands 并授予相应权限后，可以执行手机屏幕操作。iOS 不支持自动操作自身屏幕，但可以向电脑提交任务、查看结果和处理授权确认。普通任务委派不需要一开始就开放全部远程控制权限。

### 可选：Python 源码运行

如果需要修改代码或运行 Web 界面，也可以使用 Python 源码方式。这是桌面客户端的替代方案，不是电脑与手机联动的必装步骤；需要完整电脑桌面操作体验时，仍优先使用桌面客户端。  
准备 Python 3.11 及以上环境，安装项目：

pip install uv

git clone <https://github.com/nano-muse/nanoMuse.git>

cd nanoMuse

uv venv

source .venv/bin/activate

uv pip install -e ".[dev]"

nanomuse config init

以上为 macOS/Linux 激活方式；Windows PowerShell 使用：

.\.venv\Scripts\Activate.ps1

在已激活的环境中配置魔搭接口并启动。以下环境变量写法适用于 macOS/Linux：

export NANOMUSE\_LLM\_PROVIDER="openai"

export NANOMUSE\_LLM\_BASE\_URL="<https://api-inference.modelscope.cn/v1>"

export NANOMUSE\_LLM\_MODEL="Qwen/Qwen3.5-35B-A3B"

export NANOMUSE\_LLM\_API\_KEY="替换为你的魔搭 Access Token"

export NANOMUSE\_LLM\_TOOL\_MODE="auto"

# 允许未登录时使用，但跨设备联动仍需登录

export NANOMUSE\_CLOUD\_REQUIRED=0

nanomuse serve

打开终端输出的 Web 地址，登录与手机相同的 nanoMuse 账号，再按前面的 Devices 流程进行联动。手机通过中继服务发现电脑，不需要把电脑的本地 Web 端口直接暴露到公网。

点击阅读原文，即可跳转论文详情~

---

```
```
👇点击关注ModelScope公众号获取

更多技术信息~
```
```

[阅读原文](https://modelscope.cn/papers/2610.08699)

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=003117c2&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzk3NTc1NTU0Mw%3D%3D%26mid%3D2247515222%26idx%3D1%26sn%3Dc1e09d71b5a61bf8961d111408e5f1ae)
