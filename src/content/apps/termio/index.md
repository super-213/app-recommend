---
title: Termio
description: 在一个 macOS 终端窗口里并行运行 Claude Code、Codex 和开发服务，随时查看各会话的进度。
origin: recommended
tags: [macOS, 开发工具, agent]
icon: ./images/icon.png
download: https://downloads.termio.sh/termio.dmg
installCommand: brew install --cask termio-sh/tap/termio
website: https://www.termio.sh/
repository: https://github.com/termio-sh/termio
---

## 把多个开发会话放进同一个窗口

如果你经常一边让 Claude Code 改代码，一边用 Codex 排查另一个问题，还要留意开发服务器的输出，Termio 可以把这些会话放进同一个原生 macOS 终端窗口。你可以按项目整理标签，用分屏同时看几个任务。侧栏会标出哪些编码助手正在运行、哪些已完成、哪些在等你回复。

![Termio 的项目侧栏，以及同一窗口内的 Codex、Claude Code 和开发服务器输出](./images/desktop.webp)

## 在终端旁边检查改动

编码助手改完文件后，可以在同一窗口打开项目文件树，查看 Git 差异，或用全文搜索定位改动涉及的代码。内置编辑器支持语法高亮和自动保存，适合随手做小改动。并行修改同一仓库时，也可以从侧栏为不同任务创建 Git worktree，让每个编码助手在自己的工作目录里做事。[查看面板说明](https://www.termio.sh/docs/inspector)

## 长任务可以稍后接回

退出 Termio 后，只要会话所在的机器继续运行，后台进程就会继续工作。你也可以通过 SSH 把会话放在自己的远程主机上，断线后再接回原来的终端。宿主机休眠时任务会暂停，重启会结束原进程。[查看会话保留规则](https://www.termio.sh/docs/persistence)

用 TestFlight 安装 iPhone 测试版并完成配对后，可以在手机上看同一个终端会话，也可以直接回复编码助手的提问。手机需要能通过局域网或你配置的隧道连接到会话所在的机器。[查看 iPhone 配对说明](https://www.termio.sh/docs/iphone)

![iPhone 版 Termio 中打开的 Codex 终端会话](./images/iphone.webp)

## 系统与安装

Termio 免费开源，支持 macOS 14（Sonoma）及以上版本，兼容 Apple 芯片和 Intel Mac。可以下载官方 DMG，或通过 Homebrew 安装。请先在运行会话的机器上单独安装要用的编码助手 CLI，并确保它在 `PATH` 中。[官方安装文档](https://www.termio.sh/docs/installation)
