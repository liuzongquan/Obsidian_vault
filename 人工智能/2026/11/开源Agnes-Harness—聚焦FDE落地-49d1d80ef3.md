---
title: "开源Agnes Harness—聚焦FDE落地"
source: "山行AI"
category: "人工智能"
score: 72
published: "2026-11-30T12:47:00+08:00"
link: "https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247491334&idx=1&sn=33250676585a3763a654316dd708865d"
tags: ["Agnes Harness", "智能体框架", "Apache-2.0"]
---

# 开源Agnes Harness—聚焦FDE落地

山行AI开源Agnes Harness，面向FDE落地的可插拔智能体运行框架，采用Apache-2.0许可。

[阅读原文](https://mp.weixin.qq.com/s?__biz=MzU2NzkxNDY0Ng==&mid=2247491334&idx=1&sn=33250676585a3763a654316dd708865d)

## 内容

原创 山行AI 2026-11-30 12:47 浙江

![](https://wechat2rss.bestblogs.dev/img-proxy/?k=e3110f1d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_jpg%2FWHl70lu0cr5EJN0uf04bBI4XwFFEyWN7N8TdS896MpEAnzuiaF1r2tVfUbicib0LW0RUWPd7gMoicCxiaickHKWfL8YQg4acFjcZntn1CSb6Uh6nw%2F0%3Fwx_fmt%3Djpeg)

Agnes Harness：面向FDE落地的harness

![Agnes Harness：面向前线交付工程（FDE）的可插拔智能体运行框架。LLM 是大脑，Agnes Sys1 是小脑，Harness 是记忆，MHS 是身体。](https://wechat2rss.bestblogs.dev/img-proxy/?k=8f236651&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FWHl70lu0cr6cHmNVDeicadMfR2Q81jQXaDiaYdsoxgOF4nOAt4wM1J0eXXXZe50nJTL5hJwhwVKibGkGB375dRzMUuicPJMIgw7SaoZPU34KNMc%2F640%3Ffrom%3Dappmsg)

Agnes Harness：面向前线交付工程（FDE）的可插拔智能体运行框架。LLM 是大脑，Agnes Sys1 是小脑，Harness 是记忆，MHS 是身体。

### 以信任为根基，为真实世界而生。

让 AI 进入真实工作流，把每次部署积累的能力变成可复用插件。

开发者预览版（pre-alpha）｜Apache-2.0 许可证｜Node.js 24.10 及以上｜持续维护的检查平台：macOS 和 Linux

快速开始[3] · 架构[4] · 编写插件[5] · 体验示例[6] · 黑客松项目[7] · 完整文档[8]

开发者预览版（pre-alpha） · 源码构建[9] · Apache-2.0[10]

从上一版升级？ 这是一个不迁移旧数据的新版本。请先阅读升级指南[11]，备份并清理旧环境，然后重新开始。

![Agnes Harness 架构介绍：LLM 负责推理，Agnes Sys1 负责判断，Harness 保存记忆，MHS 通过 AgnesHub 接入设备。](https://wechat2rss.bestblogs.dev/img-proxy/?k=d0d74f99&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FWHl70lu0cr5bLofw7CJH7jzY7b50e0OzZOt4njEicETFJpfybMwkU0aCuT200n0rLicyn2zg10LQ3MaLrnfnSqoJzSRhcXSB8cvNtAPwMKoGo%2F640%3Ffrom%3Dappmsg)

Agnes Harness 架构介绍：LLM 负责推理，Agnes Sys1 负责判断，Harness 保存记忆，MHS 通过 AgnesHub 接入设备。

LLM 是大脑，Agnes Sys1 是小脑，Harness 是记忆，MHS 是身体。

同一套开源底座，面向业务智能体、企业交付与物理世界。查看架构[4]

把 AI 带进真实部署环境，难点很少只在模型。客户的系统、负责审批的人，以及每个现场各不相同的细节，都需要处理。Agnes Harness（AGH）连接模型和工具，也连接任务状态与业务界面。把差异放进插件，让 Harness 执行工作并留下记录，再把验证过的能力带到下一次部署。

![AGH 在真实项目中工作：智能体读取退款规则和订单数据，运行命令前请求审批，验证结果，返回可核对的表格，并在 Trace 视图记录每一步。](https://wechat2rss.bestblogs.dev/img-proxy/?k=a98c0c83&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr4yZk4bxLibNoiaW7BfavuxABqMrhuUmPSxmTarHLDu4CZ08Dme8BKsD15vbthnibyXqLwA1rU99AmVURnTyZJxKLvkkRATQm6U9k%2F640%3Ffrom%3Dappmsg)

AGH 在真实项目中工作：智能体读取退款规则和订单数据，运行命令前请求审批，验证结果，返回可核对的表格，并在 Trace 视图记录每一步。

读代码，运行命令前先询问，验证，回答，并记录每一步。

### 目录

• AGH 是什么，不是什么[12]

• 架构：大脑、小脑、记忆与身体[4]

• AGH 能为部署团队做什么[13]

• 编写插件[5]

• 演示视频与复现[14]

• 社区黑客松[15]

• 公开评测[16]

• 从源码运行[9]

• 新产品与旧环境[17]

• 当前状态与路线图[18]

• 常见问题[19]

• 社区与许可证[20]

### AGH 是什么，不是什么

AGH 是面向前线交付工程（Forward Deployed Engineering，FDE）的开源智能体运行框架：在用户环境中工作，把系统集成、可用的界面和持续迭代变成真正交付的软件。每次部署新增的能力都以插件提供，包括工具、智能体循环、模型适配器、Web 面板、Skills、连接和服务。插件还可以声明可直接启动的智能体，以及供部署管理员选作工作台的应用。了解 FDE 和应用场景 →[21]

为了帮助你选择合适的试用方式，先说明它不是什么：

• 不是托管服务。 AGH 是开发者预览版，需要从源码构建，在自己的环境中运行。

• 不是任意插件代码的沙箱。 普通后端插件作为受信任的代码在进程内运行；审批和命令沙箱仅适用于受支持的执行路径。参见安全与信任[22]。

• 不是经过认证的设备驱动。 MHS 是 AGH 自己的设备协议，独立于 MCP。实时控制和物理安全仍由设备控制器负责。

• 尚未完成。 API、配置和插件接口仍在演进，可能发生变化。

### 架构：大脑、小脑、记忆与身体

AGH 将模型推理与结构化判断结合起来，也接入持久任务上下文和物理能力。Agnes Sys1 是 Agnes 自研的判断模型，也是为 AGH 添加决策模型时的默认选择。配置模型后，可以开启需要的判断功能，例如检查会话标题是否仍然合适，或者检测回复是否在完成承诺的操作之前就结束了。配置 Agnes Sys1[23]。

![AGH 架构：LLM 是大脑，Agnes Sys1 是小脑，Harness 是记忆，MHS 是身体。同一个运行时支持企业 FDE 交付和 MHS 设备集成。](https://wechat2rss.bestblogs.dev/img-proxy/?k=c47a3caa&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FWHl70lu0cr5jPB2t2AELvyfYDDVdQSmX9ZBZfvUuBiaKOicjzr5PEiasy50dIkiaT45Y54W9KdPDSIlw6WX6iaTlrTFRzS0yQ83eXtbsI88b4Ssk%2F640%3Ffrom%3Dappmsg)

AGH 架构：LLM 是大脑，Agnes Sys1 是小脑，Harness 是记忆，MHS 是身体。同一个运行时支持企业 FDE 交付和 MHS 设备集成。

| 角色 | 在 AGH 中的含义 | 当前范围 |
| --- | --- | --- |
| LLM／大脑 | 理解请求，推理任务，提出行动建议 | 模型账户和模型适配器插件 |
| Agnes Sys1／小脑 | 根据任务上下文回答结构化问题，为判断功能提供支持 | 默认辅助模型适配器，提供国内测试和国际网关预设（配置[23]） |
| Harness／记忆 | 会话历史、任务状态、执行记录，以及 Skills 中可复用的方法 | 运行时本身，负责执行、记录、恢复和治理 |
| MHS／身体 | 接入设备能力，让任务读取物理状态并请求执行动作 | 官方插件，集成中 |

客户端（Web、CLI、终端界面和 SDK）连接每个 home 对应的一个 App Server。Core 负责持久化事实、授权和恢复。Worker 承载插件的不同代际版本，连默认循环都是插件 @agnes/loop-default。插件代码按会话固定；MCP 定义和 Skills 是按会话能力组合筛选的动态资源。

请求的实际路径与源码归属，见架构指南[24]和插件契约[25]，也可以查看源码地图[26]。

### AGH 能为部署团队做什么

### 1. 业务智能体就是一个插件

智能体需要访问你的订单查询、知识库和内部 API。如果把这些功能直接写进智能体，每个客户就都需要一个分叉版本。

在 AGH 中，可以把业务循环、工具、模型适配器、角色设定和 Skills 打包成一个可安装插件，也可以通过 MCP[27] 连接现有服务。每个会话只获得自己选定的能力，客服智能体的工具不会出现在无关会话中。安装插件时，会在运行任何内容之前展示版本、来源、完整性摘要、能力和许可证。业务事件也可以触发工作。按需开启 GitHub 和通用 Webhook 触发器[28]，就能在正常策略下启动普通会话。

![在 Web 工作台安装插件：检查来源，核对完整性、能力和许可证，确认启用；随后智能体调用新的 demo_text_stats 工具，输入与结构化输出都会被记录。](https://wechat2rss.bestblogs.dev/img-proxy/?k=63bb602e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr6ZzNFSbzs4kl0gJJuPSBiaRG1gGiaevcDtl1ZMVLuy93ia5EnnxWBPfJ8Fp405Z0cNPUtTnicrf259M9TW1RibYQiaYAH41cJxY7xB8%2F640%3Ffrom%3Dappmsg)

在 Web 工作台安装插件：检查来源，核对完整性、能力和许可证，确认启用；随后智能体调用新的 demo\_text\_stats 工具，输入与结构化输出都会被记录。

插件机制脚本[29] · 开发者教学示例[30] · Acme 应用[31]

### 2. 升级时不替换进行中的工作

新会话使用审阅过的新插件代码；已有会话在重启后仍保留自己的后端代码，包括工具、钩子、循环和扩展接口。外部操作的结果不确定时，必须先核对，再决定是否重新派发。

![从新来源将文本统计插件升级到 2.0.0：新会话得到 v2 新增的句子计数，已经打开的会话仍运行 v1；插件的版本页显示，一个进行中的会话继续使用其固定版本工具。](https://wechat2rss.bestblogs.dev/img-proxy/?k=0447d28e&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FWHl70lu0cr6rDK3vKibk7QkyVKTgPzSsiaa0PzA0wiaa1nHyb05plTQX4Wo3zTs1WqrpRUT8kmhMane1TGQxXzoy7cuw6Hj02xGaiaVSF4bprUg%2F640%3Ffrom%3Dappmsg)

从新来源将文本统计插件升级到 2.0.0：新会话得到 v2 新增的句子计数，已经打开的会话仍运行 v1；插件的版本页显示，一个进行中的会话继续使用其固定版本工具。

运行热升级演示[32] · 会话与恢复[33] · 插件生命周期[34]

### 3. 工作在 Web 上开始，在终端中继续

CLI、Web 和 SDK 共享相同的后端会话。在终端使用 /resume <id> 恢复 Web 会话，历史记录、工具记录和结果都已经在那里；在终端中补充的内容，也会显示在 Web 的同一条对话里。

![终端界面恢复一个从 Web 开始的会话，显示历史、工具记录和结果表，回答后续问题；回到 Web，同一条对话已经更新。](https://wechat2rss.bestblogs.dev/img-proxy/?k=15e63139&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr52I6XZrSCfpmj5742rXsSwlCVR5nOQxGU9UfymGkYlpOFWLGAfvEDDxNsH1a4Zva9wbVXDickGEGRy7t7hnGpVtxjkLC0iaGDV0%2F640%3Ffrom%3Dappmsg)

终端界面恢复一个从 Web 开始的会话，显示历史、工具记录和结果表，回答后续问题；回到 Web，同一条对话已经更新。

### 4. “AI 改了什么，谁批准的？”

默认情况下，运行命令会等待你的审批，可以选择仅允许一次、在本会话中允许，或者拒绝。Trace 视图按时间线保留模型调用、工具和审批记录。包信任和工具审批，加上执行约束与会话记录，为系统集成提供了明确的控制点。参见安全与信任[22]。

![退款检查的 Trace 视图：模型和工具活动的时间线，工具与审批筛选器，以及打开的 shell 命令记录，展示智能体实际运行的 Python 代码。](https://wechat2rss.bestblogs.dev/img-proxy/?k=96c48d92&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FWHl70lu0cr4Zyby8n1xrINqyibBrXIAnJMpzmHbKPmctciarow9OJUJvDr83oP1zzPFqrJvcibibagObqxiaSyia4dm4GtSibZicQDw0iaicXtX20uldQ%2F640%3Ffrom%3Dappmsg)

退款检查的 Trace 视图：模型和工具活动的时间线，工具与审批筛选器，以及打开的 shell 命令记录，展示智能体实际运行的 Python 代码。

### 5. 下一次部署从上一次积累的能力开始

让智能体起草 Skill 或插件并测试，然后在发布前审查文件和权限。来源记录会保留起草会话与人工审阅过程。学习形成的文件记忆可以保存工作区偏好，智能体对记忆的访问默认关闭。

![智能体起草 refund_window 插件，运行六项测试后提交；在插件的待审阅列表中，由人检查文件和权限，然后批准并发布。](https://wechat2rss.bestblogs.dev/img-proxy/?k=72c6c81c&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr69LokebRz7JT8XtWZb2Wn4g4qt3wFt1aVto1YxfucuXlW8nicQMMic8khlyGqc4tibWlC7u8UoxHHW6OHvZcT0McictWfrqUGonCo%2F640%3Ffrom%3Dappmsg)

智能体起草 refund\_window 插件，运行六项测试后提交；在插件的待审阅列表中，由人检查文件和权限，然后批准并发布。

运行技能成长演示[35] · 候选审阅[36] · Skills[37] · 记忆[38]

### 6. 每种角色都需要自己的界面

客服主管和仓库操作员需要的界面并不相同。可以为 Web 工作台添加前端面板[39]，再通过全栈插件[40]连接后端服务。对话框也支持语音[41]，包括听写、朗读和免手动操作的语音对话。

![免手动操作的语音对话：智能体监听并转写有关企业退款的口头提问，在停顿后发送，朗读回答，然后继续监听。](https://wechat2rss.bestblogs.dev/img-proxy/?k=50a8531a&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr4PS8K2fico3WftOrjB7PcS8CxZZcsmqib7RpQ8fx6G6y55G1wSbNv8zO5h75BjNHJBjfzEibm7qGcYNGMV4iaCyr2xIpY55xlKE8o%2F640%3Ffrom%3Dappmsg)

免手动操作的语音对话：智能体监听并转写有关企业退款的口头提问，在停顿后发送，朗读回答，然后继续监听。

### 7. 现场还有设备

从巡检到仪器协同，现场工作会把设备状态、人工判断和业务流程连接起来。Agnes MHS（Model Hardware Standard）是 AGH 自己的开放设备协议：设备连接 AgnesHub，注册自己的状态、工具和数据源，并接受调用；MOS（Model Observation Standard）则持续传送设备观测到的内容。在这个版本中，MHS 成为官方插件，其集成工作仍在进行。

### 编写插件

在已构建的源码目录[9]中，使用隔离的 home 添加一个回显工具，无须声明智能体或应用：

export AGH\_SOURCE="$PWD"

export AGH\_HOME="$(mktemp -d /tmp/agh-hello.XXXXXX)"

export AGH\_HOME="$(cd "$AGH\_HOME" && pwd -P)"

export AGNES\_PROFILE=local-dev

AGH\_WORKSPACE="$(mktemp -d /tmp/agh-hello-workspace.XXXXXX)"

cd "$AGH\_WORKSPACE"

mkdir -p .agh/plugins

node "$AGH\_SOURCE/templates/create-agh-plugin.mjs" tool hello-tool .agh/plugins/hello-tool --local

node "$AGH\_SOURCE/agnes.mjs" dev .agh/plugins/hello-tool

node "$AGH\_SOURCE/agnes.mjs" --new -p 'call plugin\_hello\_tool {"message":"hello"}'

![在终端中使用模板创建 hello-tool，通过 agnes dev 为新会话加载插件，然后在新会话中使用本地演示模型调用 plugin_hello_tool。](https://wechat2rss.bestblogs.dev/img-proxy/?k=1b52cb2d&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr5js7S6Nxsl7onQClibwFkTZwV9tUA0q9D66G0ow9fmwtAZVjibvfLhBTf14jpJFtPLU3fVanF6iaSBmIiaYexW2BrJtTjkKVTCCVw%2F640%3Ffrom%3Dappmsg)

在终端中使用模板创建 hello-tool，通过 agnes dev 为新会话加载插件，然后在新会话中使用本地演示模型调用 plugin\_hello\_tool。

同一个模板也能创建带面板的工具、智能体循环、模型适配器，或者 MCP 与 Skills 插件。以下每个教程都提供源码、步骤和预期结果。

| 示例 | 你会看到什么 | 可以据此构建什么 |
| --- | --- | --- |
| 工具[42] | 调用 demo\_text\_stats，获得字符数和词数 | 订单查询、数据检索或其他业务功能 |
| 面板[39] | 加载自己的侧栏面板并更新其版本 | 为某种角色展示任务信息和业务状态 |
| 全栈插件[40] | 在面板中读取后端结果，再查看更新和回滚 | 将业务服务与界面一同打包 |

插件快速开始[43] · 插件开发[44] · 不配置模型账户也能体验[45]

分享你的插件。 将插件放进独立的 GitHub 仓库，把 package.json 放在根目录，使用 vX.Y.Z 标签发布版本，并添加 GitHub 话题 agh-plugin，让它出现在 github.com/topics/agh-plugin[46]。之后，任何人都能使用 agh plugins add git:<https://github.com/><owner>/<repo>#vX.Y.Z 安装某个发布版本。官方插件也会列入 AGH 插件市场索引[47]。

### 演示视频与复现

### MHS 火星救援：协调设备

![火星救援视频预览：模拟基地、设备观测和任务执行记录。点击封面或播放按钮，在 YouTube 观看英文演示。](https://wechat2rss.bestblogs.dev/img-proxy/?k=4228c194&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fmmbiz_png%2FWHl70lu0cr67PwSnic2uV115TZf9xT9lC4PKpK17Lc1ju4acHelxLlIhq9vKmp6T0icGgwnibgvksVMbvQMKnGwpZUUvcNQ3yxicibmCjKmLskXU%2F640%3Ffrom%3Dappmsg)

让智能体派出跳跃式飞行器寻找宇航员，再协调机器人和气闸把人带回来。AGH 运行任务，AgnesHub 通过 MHS 调用设备，MOS 返回相机图像、位姿和其他观测信息。视频录制于上一版本；MHS 插件接入后会重新提供复现步骤。

演示指南[48]列出了可运行的产品演示和开发者脚本。它们默认使用全新的隔离 home 和确定性本地模型，不会向外部发送业务消息。

### 社区黑客松

查看黑客松项目档案[7]。每一届活动都链接到各个项目自己的 GitHub 仓库。

### 公开评测

公开的 Agents’ Last Exam（ALE）排行榜[49]通过专业任务评估完整的智能体系统，包括模型、运行框架和工具。Agnes Harness 搭配 Agnes 2.5 Pro Beta 的总通过率为 21.7%，总得分为 42.7。

![Agnes Harness 搭配 Agnes 2.5 Pro Beta 的 Agents’ Last Exam 成绩：总通过率 21.7%，总得分 42.7%，近期任务通过率 31.3%，全领域通过率 23.6%，ALE-CLI 通过率 25.7%、得分 50.2%；旁边是排行榜相近条目的节选，各条目使用的模型和设置有所不同。](https://wechat2rss.bestblogs.dev/img-proxy/?k=1483bcba&u=https%3A%2F%2Fmmbiz.qpic.cn%2Fsz_mmbiz_png%2FWHl70lu0cr7xy7re9s6NBSMuicNAnxVNHFYpKiahWzmv39K2UJ5rT7IEjPf5udf06fALFEnX9XA9FciaJn2F97nVMYgb6hOebaLTEmQJUQFAUU%2F640%3Ffrom%3Dappmsg)

Agnes Harness 搭配 Agnes 2.5 Pro Beta 的 Agents’ Last Exam 成绩：总通过率 21.7%，总得分 42.7%，近期任务通过率 31.3%，全领域通过率 23.6%，ALE-CLI 通过率 25.7%、得分 50.2%；旁边是排行榜相近条目的节选，各条目使用的模型和设置有所不同。

成绩取决于模型版本、设置和工具配置。最新数据请以排行榜为准。

### 从源码运行

运行时支持 Node.js 24.10+。源码构建通过 mise 使用 .node-version[50]指定的精确补丁版本，同时需要 pnpm 10.34.5 和所在平台的原生构建工具（参见安装说明[51]）。运行 AGH 前，请阅读安全与信任[22]。在仓库根目录执行：

mise trust

mise install

mise exec -- node tools/toolchain/run.mjs install --frozen-lockfile

mise exec -- node tools/toolchain/run.mjs --filter @agnes/cli build:local

mise exec -- node agnes.mjs serve

打开终端打印的本地地址。首次运行指南[52]会介绍账户设置、模型选择和第一个会话的创建，每一步都可以跳过。模型测试和真实模型对话可能产生费用。可以先尝试这个请求：

阅读这个项目并说明其主要目录。不要修改文件，也不要运行安装命令。

保持 serve 运行。在另一个终端使用相同的 AGH\_HOME 和 AGNES\_PROFILE，运行 node agnes.mjs 打开终端界面，或运行 node agnes.mjs sessions --json 查找共享的历史记录。完整流程见快速开始[3]。文档提供英文[8]和简体中文[53]版本。

### 新产品与旧环境

上一款产品的会话、插件、设置和账户不会迁移。按照升级指南[11]，停止旧守护进程，备份并移走旧 home 和适用的外部目录，然后配置全新环境。指南覆盖 macOS、Linux 和 Windows 的路径，以及准确的拒绝信息。启动时绝不会删除或转换旧环境。

E\_HOME\_VERSION 表示 home 布局不受支持；在受支持的 home 中，E\_DATA\_DIR\_STALE／E\_DATA\_DIR\_NEWER 使用另一套数据格式恢复[54]流程。

### 当前状态与路线图

AGH 处于开发者预览阶段。

| 领域 | 状态 |
| --- | --- |
| 共享会话的 Web 工作台、CLI、终端界面和 SDK | 可用 |
| 智能体循环、工具审批、Trace 和恢复 | 可用 |
| 插件：工具、循环、模型适配器、面板、Skills、钩子、MCP 和服务 | 可用，存在已记录的限制 |
| 插件升级时，让运行中的会话继续使用固定版本代码 | 可用 |
| 智能体起草 Skills 和插件，并由人审阅 | 可用 |
| Webhook 触发器、对话框中的语音 | 可用，需按需启用 |
| Agnes Sys1 判断 | 可通过可选的判断插件[55]使用 |
| MHS 设备集成 | 官方插件，集成中 |
| 命令沙箱与执行约束 | 取决于平台 |
| 平台 | macOS 和 Linux 有持续维护的检查；Windows 尚未完成端到端测试 |

接下来： 接入 MHS 插件，完成 Windows 端到端测试，并发布公开软件包版本。

对外部操作的效果，系统从不承诺“恰好执行一次”，普通插件 JavaScript 也不受隔离。参见支持范围与已知限制[56]、验证指南[57]和网络部署[58]。

### 常见问题

可以把 AGH 用于生产环境吗？

目前还不能。AGH 是开发者预览版，没有公开发布的软件包、安装程序，也没有升级承诺。需要在自己的环境中验证部署、审计和隔离要求。

旧会话和设置会迁移吗？

不会。这个版本从全新的 home 开始，参见新产品与旧环境[17]。

插件在沙箱里运行吗？

普通后端插件作为受信任的代码在进程内运行，因此请只安装你信任的软件包。审批和命令沙箱适用于受支持的执行路径，不会隔离任意插件代码。

可以使用哪些模型？

模型通过模型账户和模型适配器插件接入，可用能力取决于各提供商的模型目录。本页演示使用 Agnes AI agnes-3.0-flash 录制。不同模型的质量和工具选择会有差异。

MHS 现在能控制设备吗？

在这个版本中，MHS 正作为官方插件接入。即使完成接入，取消 AGH 任务也不能证明设备已经安全停止；互锁和急停仍由设备控制器负责。

### 社区与许可证

AGH 是开源项目。如果你正在把 AI 引入真实部署环境，欢迎 Star 项目并 Watch 关注更新。

• 试用并提供反馈： 运行一个示例，通过 Issue 报告问题和使用场景。

• 构建并分享插件： 在许可证允许的范围内，为自己的项目开发插件、连接工具和构建工作台。

• 贡献代码： 核心目前由维护团队开发，代码和文档拉取请求仅接受邀请。参见贡献政策[59]。

请按照安全政策[60]私下报告漏洞。

项目自有代码采用 Apache License 2.0[10]。第三方组件、改编文件和部分示例保留各自的许可条款，参见 NOTICE[61] 和许可详情[62]。

### 参考链接

[1] 简体中文　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.zh-CN.md>

[2] 云端工作台集成预览　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/remote-frontend.md>

[3] 快速开始　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/quickstart.md>

[4] 架构　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#architecture>

[5] 编写插件　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#write-a-plugin>

[6] 体验示例　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/demo.md>

[7] 黑客松项目　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/community/hackathons/README.md>

[8] 完整文档　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/README.md>

[9] 源码构建　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#run-from-source>

[10] Apache-2.0　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/LICENSE>

[11] 升级指南　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/upgrade-from-previous.md>

[12] AGH 是什么，不是什么　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#what-agh-is-and-what-it-is-not>

[13] AGH 能为部署团队做什么　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#what-agh-does-for-a-deployment-team>

[14] 演示视频与复现　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#demo-videos-and-reproduction>

[15] 社区黑客松　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#community-hackathons>

[16] 公开评测　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#public-benchmark>

[17] 新产品与旧环境　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#new-product-and-old-environments>

[18] 当前状态与路线图　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#current-status-and-roadmap>

[19] 常见问题　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#faq>

[20] 社区与许可证　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/README.md#community-and-license>

[21] 了解 FDE 和应用场景 →　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/why-agh.md>

[22] 安全与信任　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/security.md>

[23] 配置 Agnes Sys1　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/judgment.md#configure-a-judgment-model-then-enable-detection>

[24] 架构指南　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/develop/architecture.md>

[25] 插件契约　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/develop/architecture-plugins.md>

[26] 源码地图　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/develop/source-map.md>

[27] MCP　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/mcp.md>

[28] GitHub 和通用 Webhook 触发器　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/webhooks.md>

[29] 插件机制脚本　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/examples/demos/business-agent/README.md>

[30] 开发者教学示例　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/examples/fde/README.md>

[31] Acme 应用　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/examples/acme/README.md>

[32] 运行热升级演示　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/examples/demos/hot-upgrade/README.md>

[33] 会话与恢复　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/sessions.md>

[34] 插件生命周期　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/packages.md>

[35] 运行技能成长演示　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/examples/demos/growing-skills/README.md>

[36] 候选审阅　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/extend/agent-built-plugins.md>

[37] Skills　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/skills.md>

[38] 记忆　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/memory.md>

[39] 前端面板　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/develop/frontend.md>

[40] 全栈插件　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/develop/fullstack.md>

[41] 语音　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/voice.md>

[42] 工具　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/develop/backend.md>

[43] 插件快速开始　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/extend/quickstart.md>

[44] 插件开发　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/develop/plugins.md>

[45] 不配置模型账户也能体验　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/demo.md#run-locally-without-a-model-account>

[46] github.com/topics/agh-plugin　<https://github.com/topics/agh-plugin>

[47] AGH 插件市场索引　<https://github.com/AgnesAI-Labs/agh-plugin-market>

[48] 演示指南　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/demos.md>

[49] Agents’ Last Exam（ALE）排行榜　<https://agents-last-exam.org/leaderboard>

[50] .node-version　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/.node-version>

[51] 安装说明　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/install.md>

[52] 首次运行指南　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/getting-started.md>

[53] 简体中文　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/README.zh-CN.md>

[54] 数据格式恢复　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/install.md#data-format-and-upgrade>

[55] 判断插件　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/judgment.md>

[56] 支持范围与已知限制　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/reference/limitations.md>

[57] 验证指南　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/maintainers/verification.md>

[58] 网络部署　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/guide/deployment.md>

[59] 贡献政策　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/CONTRIBUTING.md>

[60] 安全政策　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/SECURITY.md>

[61] NOTICE　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/NOTICE>

[62] 许可详情　<https://github.com/AgnesAI-Labs/agnes-harness/blob/main/docs/maintainers/provenance.md>

[63] AgnesAI-Labs／agnes-harness　<https://github.com/AgnesAI-Labs/agnes-harness>

声明：本文由山行整理自：AgnesAI-Labs／agnes-harness[63]，为英文项目说明的中文译文。

[跳转微信打开](https://wechat2rss.bestblogs.dev/link-proxy/?k=e4a66822&r=1&u=https%3A%2F%2Fmp.weixin.qq.com%2Fs%3F__biz%3DMzU2NzkxNDY0Ng%3D%3D%26mid%3D2247491334%26idx%3D1%26sn%3D33250676585a3763a654316dd708865d)
