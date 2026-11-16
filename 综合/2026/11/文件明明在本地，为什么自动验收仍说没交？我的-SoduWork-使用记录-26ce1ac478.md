---
title: "文件明明在本地，为什么自动验收仍说没交？我的 SoduWork 使用记录"
source: "掘金本周最热"
category: "综合"
score: 62
published: "2026-11-16T11:34:57+08:00"
link: "https://juejin.cn/post/7708478489645285402"
tags: ["SoduWork", "源码部署", "自动验收"]
---

# 文件明明在本地，为什么自动验收仍说没交？我的 SoduWork 使用记录

开发者记录在Mac从源码启动开源AI原生引擎SoduWork，并测试需求创建、执行与验收返修流程中的环境与凭据问题。

[阅读原文](https://juejin.cn/post/7708478489645285402)

## 内容

> 这次我在 Mac 上从源码启动 [SoduWork](https://link.juejin.cn/?target=https%3A%2F%2Fwww.soduwork.ai%2F "https://www.soduwork.ai/")，再用下载版桌面客户端连回本机 Hub，围绕一个订单 CSV 校验任务走了一遍需求创建、安排执行、验收和返修。作为开源的企业级 AI 原生引擎，SoduWork 的需求池把这几步放在同一条需求流程里，这也是我这次主要体验的基础功能。

首轮返修时，我遇到的具体问题是：脚本和测试已经写进工作目录，固定版本的交付清单却只列了 CSV 文件。

## 先把本机环境对齐，再从源码启动

本机是 Apple 芯片 Mac，macOS 的具体小版本没有留下记录。源码仓库当时位于 commit `5dd7fd9`；从 Releases 下载的 macOS Apple 芯片客户端版本为 `1.13.15`。启动说明要求 Python 3.12 及以上、Node.js 22.19 及以上和 Git。我最初检查时，系统默认的 `python3` 是 3.9.7，默认 Node 是 22.12.0；机器上另有 `python3.12` 3.12.13，所以我显式使用它，Node 则由 nvm 管理并在当前终端切到 22.23.5。Git 版本是 2.49.0。环境对照如下：

| 项目 | 项目要求 | 初始终端 | 本次使用 |
| --- | --- | --- | --- |
| Python | 3.12 及以上 | `python3` 3.9.7 | `python3.12` 3.12.13 |
| Node.js | 22.19 及以上 | 22.12.0 | nvm 切到 22.23.5 |
| Git | README 要求安装 | 2.49.0 | 2.49.0 |

启动前我先确认解释器入口和当前终端的 Node 版本。

![Mac 环境版本检查和本地克隆](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/1b8c9cfaeab94abdbe27ff08c8d47d2f~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=eu4bHDPfo02yw%2BAe3BogIo5Pxf8%3D)

切换不是把全局默认值改掉：终端里执行 `nvm use 22.23.5` 后，这个 shell 使用 22.23.5；换一个新终端仍要确认当前版本。对 nvm 用户来说，关键是运行启动脚本的那个终端确实选中了符合要求的 Node。

我按“克隆源码、切换到符合要求的运行时、启动桌面版”的顺序操作：

0. 克隆仓库并进入 `SoduWork` 目录。
1. 在当前终端切换 Node 版本，并确认 `python3.12` 可用。
2. 运行仓库的桌面启动脚本。

```
git clone https://github.com/mdiri-ai/SoduWork.git
cd SoduWork
nvm use 22.23.5
python3.12 --version
sh start.sh --desktop
```

首次运行会准备服务端、管理端和桌面端依赖，终端提示需要联网下载，已经完成的步骤会复用。启动过程把 Python 服务依赖、管理端依赖和桌面运行环境分段显示。Hub 在 `http://127.0.0.1:18989` 就绪后，我可以登录管理端；模型还需要另外添加和启用。

![源码启动后本机 Hub 与管理端就绪](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/fae6818e6b6d437781ac303a45fa0c9e~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=XJZDejpAD4Q8ZbElIGwltlYf7G0%3D)

## 源码客户端提示设备凭据无法访问

源码启动过程中还会拉起桌面客户端。登录时，我遇到“无法访问系统安全存储中的设备凭据”的错误。提示建议解锁 macOS 登录钥匙串、完全退出后重新打开，并特别提醒不要删除钥匙串项目。

我按提示打开“钥匙串访问”：默认的“登录”钥匙串显示已解锁，搜索 `SoduWork` 没有匹配项。我没有删除或重建凭据。源码里的凭据处理会把 `safeStorage.decryptString()` 的失败统一转成同一条设备凭据错误，弹窗没有提供更具体的系统错误。

![源码客户端的设备凭据报错与钥匙串检查](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/533559c2437244cc9c1b84832ca5ed13~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=inMGbsB8YaBsI4BcUV6L1o5iQWo%3D)

源码启动脚本显示 Hub 已就绪时，桌面端登录仍停在设备凭据错误。之后我从 Releases 下载 macOS Apple 芯片安装包，连接到刚才启动的本机 Hub，继续后面的操作。我后来也把这组复现信息补到了仓库正在讨论的 [macOS Keychain 恢复 PR](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fmdiri-ai%2FSoduWork%2Fpull%2F123%23issuecomment-6841660087 "https://github.com/mdiri-ai/SoduWork/pull/123#issuecomment-6841660087")，供维护者对照恢复流程。评论里列了源码 commit、启动命令、报错原文、钥匙串状态和搜索结果，也记录了下载版版本号、Hub 地址及 `READY` 返回耗时。我还请维护者确认，登录钥匙串显示已解锁时，这条恢复流程是否同样适用。

![我在 SoduWork PR 中补充 macOS Keychain 实际复现](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/25129410be1341b391a945e56dde96ad~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=FYHorPWKdBM0SqQQE%2FMsQ1wZ2%2Fk%3D)

## 下载版客户端连接的是本机 Hub，不是在线体验站

登录页提供验证码和密码两种入口，也能修改服务地址。我保留 `http://127.0.0.1:18989`，用本机创建的账号登录下载版客户端。桌面安装包只是客户端入口，服务端仍由前面的源码启动脚本运行在我的 Mac 上；浏览器管理端也指向这个地址，所以后续模型配置和 CSV 任务仍在本机 Hub 中完成。登录后我在管理端添加并启用模型服务，再回到桌面端新建对话。

![下载版桌面客户端的登录方式与本机服务地址](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/4ab1830626da4a36b46921de786de0c2~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=QK%2F6L%2FtVLlXRgU37JgGIb9iMniY%3D)

登录后我先去管理端配置模型服务，再回到桌面端新建对话。登录页负责选择客户端连接的 Hub，模型则要在管理端单独添加和启用。浏览器管理端和桌面客户端连的是同一个本机 Hub。模型目录里选择 `deepseek-v4.1-flash-1017`，执行底座选择 Pi；模型请求由所配置的模型服务处理。模型准备好后，我回到工作区，在输入框下方分别选好模型和底座。本机账号与模型服务配置是两项单独的准备，完成后才进入对话。

![桌面工作台中的模型与执行底座选择](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/4237961ffd5d4502a57b3f350ee3f9e5~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=HsRcv6BEfkb05x2qGHZLHNIoEqI%3D)

工作区输入框下方可以同时选工作目录、权限、模型和执行底座。我确认这些选项后，先从新对话发出“请只回复 `READY`”，界面记录用时 3 秒。登录成功说明客户端连上了 Hub；这条回复则说明所选模型和 Pi 能正常完成这条简单对话。为了先熟悉消息入口，我没有把这句简单请求建成需求，也没有添加任务材料；收到回复后，再把同一工作区用于有验收要求的任务。这句对话只用于熟悉入口。

![Pi 与模型组合的 READY 冒烟结果](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/912608fad8084c868dfeb4facb8d6d69~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=X0xVU5TctNA98OkMwDBuNoYU%2FQU%3D)

## 把验收标准写进需求，而不是留在聊天里

接下来我创建“订单 CSV 校验器：检查异常测试门禁”需求。标准包括三列字段、空值和重复订单号、金额必须大于 0、日期必须是有效的 `YYYY-MM-DD`，以及逐项提供测试文件和原始运行结果。样例里安排了一条有效记录和六种异常；零金额样例按标准应判无效，后续交付报告也这样处理。

这里我自己写了一处互相冲突的指令：任务正文要求“先只实现脚本，不创建测试文件，也不运行测试”，验收标准却要求交付 `test_validate_orders.py` 并附上实际 `unittest` 运行结果。前者和后者不能同时满足。第一次执行时，Agent 指出了冲突，最后按验收条目补了测试并运行。优先级是我创建需求时没有说清楚。

![CSV 校验任务的需求卡片与验收条件](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/8d41042f1d8940328b3cc5190e797ad3~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=wlId29kQdC7AbDllUn%2BmCuMJJgA%3D)

需求进入需求池之后，可以继续在普通会话工作，也可以把任务留在带负责人、执行进度和待验收状态的流程里。我的需求由自己创建和负责，从待验收进入返修的过程也留在需求卡里。这条记录反映的是个人使用流程；多人交接、组织权限和并行协作我还没有用到。标准写进需求后，我从需求卡点击“安排执行”，接着回到工作区查看任务处理过程。执行结果、待验收状态和返修记录仍沿着这条需求保留。

![从需求卡进入安排执行的过程](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/45a985b2b3f84c27a89a73cf61c7d0d6~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=pO9snMkjh9hffxecCgRCJBO1fUg%3D)

## 首轮被退回：工作目录里有文件，不等于本轮交付里有文件

写入 CSV、生成脚本和运行测试的 Shell 命令执行前弹出了授权卡片，列出了准备运行的命令，并提供拒绝、允许本会话和允许一次等选项。我选择了单次授权。这个边界很直观：Agent 可以提出执行动作，但这一次涉及本机写入和测试的命令要由我确认。

首轮回复称 `validate_orders.py` 和 `test_validate_orders.py` 已交付，`python3 -m unittest -v` 的 13 个用例通过；工作目录视图里也能看到脚本与测试文件。按验收标准看，结果似乎齐了。接着我启动自动验收，结果却是“需要修改”。报告还把测试结论和固定版本的文件清单分开核对，问题落在交付材料没有进入当前版本。

![Shell 命令授权和首轮交付文件](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/e700613faab04088aca269a03502a661~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=aED1QYEHktjXHdU6qryWHLV7Oks%3D)

验收报告给出的原因不是脚本没写，而是固定交付版本的主清单里只有 `orders.csv`，`manifest` 没列出脚本和测试文件，`evidence` 也为空。工作目录和交付快照是两个不同对象：前者表示文件曾经存在，后者才是当前版本交给验收去核对的材料。我随后把报告缺项同交付面板逐项对照，问题落在固定版本清单，而不是前一条命令有没有生成文件。AI 回复里的测试结论也不能替代固定版本内的脚本、测试和运行记录。

![自动验收退回并指出固定版本缺少材料](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/17dcd41bda034366907510aaf7702fa1~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=t4iihRPszfHWe5ZMt0uCxcQ%2BYKc%3D)

对我来说，验收报告把具体缺项和对应标准放在一起，退回原因比较容易查。它对照的是一个固定版本，所以返修时需要把文件补进当前交付，再重新提交验收。把文件留在工作目录只是前半步。我接着回到交付页核对主清单，确认验收器本轮拿到了什么材料；后续返修也先补交付清单和证据，没有重写已经生成的脚本。被退回后，我先查看返修版本实际收录了哪些文件，再继续处理。

![工作目录、固定交付版本与验收之间的关系](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/28b44dec64484ca7ae33657aa4dad019~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=DtL%2BCIqCM%2Bkwbp5BJ8JOxx8P4CQ%3D)

## 返修时，版本历史和当前交付也要分清

返修并不是每次都自动把工作目录中的所有文件带进当前版本。第二轮的固定版本主交付仍只有 `DELIVERY.md`；界面把此前文件放在历史轮次里留作追溯。我在后续修订时也得分别检查当前主交付和历史列表，不能把留档材料当成已提交成果。我后面按这个顺序处理返修。报告写得比上一轮完整，不表示脚本和测试已经自动进入当前版本的主清单。

![返修期间当前交付与历史轮次的区分](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/d22819f040cd4dbea95f1aec368c3834~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=ugqx75d5bfX8cwhyiRb9ostznIo%3D)

后续返修报告列出了文件名、SHA-256、CLI 输出、`unittest` 原始运行记录和逐条验收标准之间的对应关系。历史列表回答“之前交过什么”，哈希和命令输出则对应“这轮提交了什么、怎么核对”；只看版本号可能把历史材料当成当前交付。首轮报告记有 13 个用例，后续报告记有 15 个用例；后者还列出 7 条 CSV 样例的 CLI 结果：1 条有效、6 条无效，退出码为 1。这些数字来自不同轮次的交付记录。我再检查返修报告里的证据清单。

![返修报告中的文件哈希、测试与 CLI 证据](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/0911cfa19bf84bd493b6c6896f158b28~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=N%2FaxYC7wMQv348gIiZ7gaXXkxeM%3D)

从这一步开始，检查对象不止是代码文件，还包括文件是否在本轮清单、摘要是否能对应、命令是否有原始输出。程序用真实文件处理规则，验收报告把文件和标准逐项关联，保留的历史版本则能回头查看每次返修。这也是后续返修时先检查交付主清单的依据。这种安排适合交付物需要复核、返工过程需要留痕的任务；小到临时问答的工作未必需要走完这套流程。我随后回到需求页查看最终状态和下载入口，并核对页面上的版本号与当前主成果，确认交付页面的状态。之后我再查看这份成果的验收状态。

## 收尾时，我核对了固定版本和下载包

最终需求页面显示固定版本 v8、7 项主成果、状态“已验收”，并提供 ZIP 下载。历史轮次也保留了早期交付和修订材料。这比在聊天末尾收到一句“完成了”更适合复查：交付在哪一轮、有哪些文件、能否打包下载，都有对应状态。

![固定版本 v8、验收状态和打包下载入口](https://p6-xtjj-sign.byteimg.com/tos-cn-i-73owjymdk6/54d24b2cebf64aad92d8b161aa850089~tplv-73owjymdk6-jj-mark-v1:0:0:0:0:5o6Y6YeR5oqA5pyv56S-5Yy6IEAg5LiA5Y-q54mb5Y2a:q75.awebp?rk3s=f64ab15b&x-expires=1795404897&x-signature=zQ7PaM1xcVdibkgJGhQCTpRTuRc%3D)

最终状态页标出了“已验收”，但没有注明最后一次采用自动还是手动方式。我只按页面记录状态，没有把它延伸成“v8 自动验收通过”。用完这项任务，我能确认需求状态、固定版本、历史交付和 ZIP 下载入口都集中在同一处；需求里的指令冲突仍要由我自己决定采用哪条标准。

用下来，我会把有明确验收条目、需要交接或之后要追溯的工作放进需求池；临时问答则直接开对话。目前我主要用过需求建档、任务执行、验收和返修记录，多人协同、插件发布、自部署和复杂模型任务还没有在自己的工作里走过完整流程。

> SoduWork 是开源项目，源码、启动说明和桌面安装包分别见[GitHub 仓库](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fmdiri-ai%2FSoduWork "https://github.com/mdiri-ai/SoduWork")、[从源码启动文档](https://link.juejin.cn/?target=https%3A%2F%2Fdev.soduwork.ai%2Fzh-CN%2Fdocs%2Fget-started%2Frun-from-source "https://dev.soduwork.ai/zh-CN/docs/get-started/run-from-source")和[Releases 下载页](https://link.juejin.cn/?target=https%3A%2F%2Fgithub.com%2Fmdiri-ai%2FSoduWork%2Freleases "https://github.com/mdiri-ai/SoduWork/releases")。想自己试用，可以先用源码启动本机 Hub，再让下载版客户端连接 `127.0.0.1:18989`。如果遇到相同的系统安全存储报错，先保留原凭据和错误信息，到仓库提交 Issue，不要直接删除设备凭据。
