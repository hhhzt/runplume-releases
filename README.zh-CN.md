<p align="center">
  <img src="assets/runplume.png" width="92" height="92" alt="Runplume">
</p>

<h1 align="center">Runplume</h1>
<p align="center"><strong>离开电脑，也能在 iPhone 上接着用 Codex 和 Antigravity。</strong></p>
<p align="center">
  简体中文 · <a href="README.md">English</a> · <a href="https://hhhzt.github.io/runplume-releases/">帮助与支持</a>
</p>

Runplume 把 iPhone 连到你自己的 Windows 电脑。出门前让 AI 修改代码，路上就能查看进度、回答问题，或打开文件差异逐行检查。回到电脑，仍可在原来的会话里继续。

![Runplume 界面预览。汇总台式机和笔记本上的 Codex 与 Antigravity 会话，在手机上继续对话并逐行查看代码改动。](assets/preview-zh.png)

## 下载工作台

**[下载 Windows x64 最新版](https://github.com/hhhzt/runplume-releases/releases/latest)** · 在发布页顶部选择「下载 Windows 安装包」。

连接电脑需要在 iPhone 上安装 Runplume。iPhone 版暂未开放公开下载。

首版没有 Windows 发布者签名，安装时可能显示「未知发布者」或 SmartScreen 提醒。请按发布页的步骤核对安装包的 SHA-256。校验值不符或来源不明时，请勿运行。

| 设备 | 需要准备 |
| --- | --- |
| Windows x64 电脑 | Runplume Desktop，以及已安装并登录的 Codex CLI 或 Antigravity CLI |
| iPhone | Runplume 手机 App。首次扫码时允许使用相机和本地网络 |

## 手机上能做什么

- **继续对话**　打开电脑上的已有会话，补充要求，处理待回答的问题和审批。
- **检查变更**　查看修改过的文件和逐行差异，再决定下一步怎么做。
- **接收提醒**　任务完成或需要你处理时，直接从通知回到对应的会话。

## 下一版计划

首发后的第一次更新计划加入 **Claude Code** 和 **Mac 工作台**。届时，你可以在同一部 iPhone 上查看 Windows 和 Mac 上的会话。

<details>
<summary>查看下一版概念图（功能尚未上线）</summary>

![下一版概念预览。Mac 和 Windows 会话出现在同一个列表里，手机正在继续 Mac 上的 Claude Code 对话。](assets/concept-zh.png)

</details>

## 安全与隐私

- **由你授权**　新手机连接前，需要你在电脑上确认。手机丢失或换机后，可在「已授权手机」中撤销访问。
- **会话端到端加密**　手机与电脑之间的对话、指令和文件均采用端到端加密。Runplume 服务器无法解密会话内容，也不保存聊天记录、指令或文件副本。
- **锁屏隐私**　离线推送不含聊天正文。想在锁屏上只看任务状态，可在「通知设置」中开启「隐藏电脑名和会话名」。

为建立连接和统计用量，Runplume 会处理网络地址、设备标识、使用时长和流量。电脑上的 AI 工具可能按你的设置将内容发送给相应的服务商。

## 第一次连接

1. **在电脑上**打开 Runplume Desktop，在「本机环境」确认已检测到 CLI。开启「远程访问」，点「扫码配对」。
2. **在 iPhone 上**打开 Runplume，点「扫码连接」。同一 Wi-Fi 下可直接扫码。若电脑已显示跨网配对码，手机也可以用蜂窝网络扫码或手动输入配对码。
3. **核对手机名称和两端的六位数字**，确认无误后在电脑上点「允许连接」。手机选中这台电脑，打开一个会话即可。

电脑需要保持开机、联网，工作台可以在托盘运行。已授权手机可查看会话并发出可能修改文件的指令。请勿分享配对二维码或配对码。

## 更新与反馈

- 首次安装请选择空目录。后续可在工作台「设置 → 版本与更新」中检查更新。工作台会在安装更新前验证更新签名和文件完整性。
- 登录手机 App 后，在「设置 → 意见反馈」里提交问题、查看回复。请勿附上密码、配对码或私有项目内容。
