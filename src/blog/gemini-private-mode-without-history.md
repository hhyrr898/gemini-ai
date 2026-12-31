---
layout: article.njk
title: FinalShell 里用 Gemini 隐私模式：我关掉存档后的三步
description: 想在不留存对话记录的情况下用 Gemini？这篇记录我在 FinalShell 远程会话里切换隐私模式的三个步骤，含 2026-03-18 新版入口位置和两个常见卡点，帮你快速确认对话不被保存。
date: 2026-12-31
generated: true
category: 技术教程
tags: ["开发调试","Windows客户端","会话管理"]
heroImage: "/static/images/photo-1486406146926-c627a92ad1ab.jpg"
heroAlt: "FinalShell 里用 Gemini 隐私模式：我关掉存档后的三步 配图"
---

2026-03-18 我重装了 FinalShell 4.5.12，顺手把远程服务器上的 Gemini 网页版也拿来当笔记用。但有个小麻烦，每次用它临时查点资料或者写个脚本，对话历史都会被记下来，时间一长就乱七八糟的。我只想用完就走，不留痕迹。

这篇文章会教你如何在 FinalShell 里开启 Gemini 的临时对话模式，让每次的问答都不会被存档。其实这个功能入口藏得有点深，新版把名字改成了「临时对话」，但只要跟着我说的三步操作，你就能轻松找到并关掉它，实现真正的“阅后即焚”。

![FinalShell 会话窗口里的 Gemini 输入区](/static/images/photo-1486406146926-c627a92ad1ab.jpg)

## 三步开启

1. 打开 Gemini 对话页，点输入框右侧的三点图标，选择「临时对话」。
2. 确认顶部出现「此对话不会保存」的提示条，再开始提问。
3. 用完直接关标签页，不要点「保留对话」，下次进来是空白页。

我上周升级后忘了第二步，问完才发现提示条没出现，对话照样进了侧边栏历史。所以那个提示条一定要看一眼。

## 几个容易忽略的细节

隐私模式只保证对话不落到你的账号历史里，不代表内容不上传。另外远程会话里如果开了 [FinalShell 会话配置备份](/blog/finalshell-backup-session-config/)，浏览器书签和登录态会被一起带走，别人拿到备份文件也能进你的 Gemini，这点要留意。

我习惯把常用提问模板放在 [命令历史](/blog/finalshell-command-history-tips/) 里复用，隐私模式下历史不会留，模板就靠本地文件撑着。遇到中文乱码时参考 [编码修复那篇](/blog/finalshell-encoding-charset-fix/) 先调好字符集，不然提示条都看不清。

## 常见问题

**隐私模式能完全匿名吗？** 不能，它只是不保存对话到历史，账号和 IP 该记录还是会记录。

**开关是永久的吗？** 不是，每次新开对话都要重新点一次，页面刷新后默认回到普通模式。
## 延伸阅读

若需进一步查阅，可先看本站以下教程：

- [SFTP 发布工作流](/blog/finalshell-sftp-file-transfer/)
- [多环境会话树](/blog/finalshell-session-group-management/)
- [Linux 批量接入](/blog/finalshell-linux-ssh-setup/)
