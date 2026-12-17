---
layout: article.njk
title: FinalShell 里管密钥和会话，顺手记一下 Gemini 隐私模式怎么用
description: 这篇实操帖先带你用 FinalShell 在 2025 年 1 月版里管理 SSH 密钥和会话，再顺手演示 Gemini 隐私模式的开启步骤，帮你少留聊天记录、也少踩连接不上服务器的坑。
date: 2026-12-17
generated: true
category: 工具教程
tags: ["Windows客户端","SFTP传输","密钥登录"]
heroImage: "/static/images/photo-1486406146926-c627a92ad1ab.jpg"
heroAlt: "FinalShell 里管密钥和会话，顺手记一下 Gemini 隐私模式怎么用 配图"
---

前几天帮朋友配服务器，他一边用 FinalShell 连着机器，一边在旁边开 Gemini 问命令，问完又担心聊天记录留在账号里。我干脆把两边的事放在一篇里讲：先讲 FinalShell 怎么把密钥和会话管好，再讲 Gemini 的隐私模式在哪开、能帮你到什么程度。

## 第一步：在 FinalShell 里把 SSH 密钥准备好

我用的是 FinalShell 4.5.12（2025 年 1 月更新）。打开后右侧是连接面板，左下角有一排小图标，点那个齿轮状的设置入口，能找到「密钥管理器」。

1. 点「新建」，选 RSA 或 Ed25519，我一般用 Ed25519，短一点也够用。
2. 给密钥起个能认出来的名字，比如 `work-prod`，别叫 `key1`，过两周你自己都忘了。
3. 生成后把公钥复制出来，粘到服务器的 `~/.ssh/authorized_keys` 里。
4. 回到连接弹窗，在「认证方法」里切到「公钥」，选中刚才那把密钥。

这一步做完，后面连服务器就不用每次敲密码了。我测试时发现，FinalShell 的密钥管理器会把私钥存在本地配置目录，换电脑记得先导出备份，不然只能重新生成。

## 第二步：会话树和连接弹窗的实际样子

左侧会话树是 FinalShell 最顺手的地方。点「新建会话」，右侧会弹出一个连接窗口，上半部分是 IP、端口、用户名，下半部分是认证方式和编码设置。

连接弹窗右下角有两个容易被忽略的选项：一个是「保存密码」，一个是「自动登录」。公用电脑上这两个都别勾，尤其是自动登录，别人一打开软件就能进你的机器。

会话多了以后，建议在左侧会话树里建文件夹分类，比如「生产」「测试」「个人」。我习惯把生产环境的会话标成红色，误点的时候能多看一眼。想批量整理可以先看看这篇 [FinalShell 备份与导出会话配置](/blog/finalshell-backup-session-config/)，比手动一个个拖快得多。

## 第三步：开启 Gemini 的隐私模式

Gemini 的隐私模式（临时对话）和 FinalShell 没关系，但很多人是边连服务器边问，所以放在一起说。

1. 打开 Gemini 网页或 App，在输入框左下角或侧边栏找到「临时对话」入口。网页版是侧边栏里的一个虚线气泡图标，App 里在新建对话旁边。
2. 点进去后，顶部会提示这是一次临时对话，聊天不会出现在历史记录里。
3. 在这个会话里正常提问，比如「这条 rsync 命令漏了什么参数」。

要注意的是，隐私模式只是不把对话存进你的历史记录，模型训练相关的设置是另一回事，需要在账号设置里单独关。另外临时对话关掉页面就没了，重要结论记得自己复制出来。

## 常见问题

**连不上服务器，提示公钥认证失败？** 先确认服务器上 `authorized_keys` 的权限是 600，目录 `.ssh` 是 700。权限不对，sshd 会直接拒绝。

**中文命令输出乱码？** 在连接弹窗的编码设置里改成 UTF-8，如果服务器是老的 GBK 环境，参考 [FinalShell 编码与字符集乱码修复](/blog/finalshell-encoding-charset-fix/) 的做法。

**历史命令找不到了？** FinalShell 有命令历史面板，也可以按这篇 [FinalShell 命令历史使用技巧](/blog/finalshell-command-history-tips/) 里的方式搜索。

**隐私模式开了，聊天记录还在？** 检查是不是在普通对话里开的，临时对话必须从入口进去，中途切换会失去临时属性。

![FinalShell 会话树与连接弹窗界面](/static/images/photo-1486406146926-c627a92ad1ab.jpg)

我自己现在的习惯是：服务器相关的敏感命令，先在 FinalShell 里试，拿不准的再开临时对话问 Gemini，问完就关。两边都不留多余的痕迹，省心。
## 延伸阅读

若需进一步查阅，可先看本站以下教程：

- [SSH 密钥轮换](/blog/finalshell-ssh-key-configuration/)
- [Linux 批量接入](/blog/finalshell-linux-ssh-setup/)
- [多环境会话树](/blog/finalshell-session-group-management/)
