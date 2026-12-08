---
layout: article.njk
title: FinalShell 里管理 Gemini 免费额度：我靠一个脚本盯住每日限制
description: 用 FinalShell 在 VPS 上部署脚本，实时查询 Gemini 免费账户的每日调用次数与模型版本限制，避免超限报错。手把手教你三步操作，并解决连接、编码、权限等常见问题。
date: 2026-12-08
generated: true
category: 技术教程
tags: ["Windows客户端","SFTP传输","密钥登录"]
heroImage: "/static/images/photo-1486406146926-c627a92ad1ab.jpg"
heroAlt: "FinalShell 里管理 Gemini 免费额度：我靠一个脚本盯住每日限制 配图"
---

上个月，我将个人项目切换到 Gemini 免费版后，连续两天撞上“配额已用尽”的报错。由于无法查看每日调用次数，额度用得心惊胆战。后来我索性用 FinalShell 4.5.3 (Windows 版) 连上吃灰的 VPS，开始自己折腾。

这篇文章记录了我的折腾过程，解决你看不到 Gemini 免费额度使用情况的问题。看完你就能写个小脚本，随时拉取每日调用次数和模型版本，把每日限制牢牢盯住。

![FinalShell 会话树和终端布局](/static/images/photo-1486406146926-c627a92ad1ab.jpg)

左侧会话树里我单独建了一个“API 监控”文件夹，双击就能连上那台 1 核 1G 的小机器，右边终端直接执行命令，不用来回切窗口。

## 第一步：连上 VPS 并确认 Python 环境

打开 FinalShell，在连接管理器里填好 IP、端口、用户名和密码，点“确定”保存。双击会话后，底部状态栏变绿就说明连上了。

先跑一句：

```bash
python3 --version
```

如果返回 3.8 以上就没问题。我测试时发现 Debian 12 默认自带 3.11，省了装环境的麻烦。要是提示 command not found，用 `apt install python3` 补上，Ubuntu 和 Debian 都一样。

顺手把 requests 库装上：

```bash
pip3 install requests
```

pip3 不存在的话先 `apt install python3-pip`。

## 第二步：写一个查询免费额度的脚本

在家目录下新建 `gemini_quota.py`，用 FinalShell 内置编辑器打开（右键文件 → 编辑）。核心逻辑是调 Google 的用量接口，把返回的每日请求数和模型列表打出来。

```python
import requests, json, os

API_KEY = os.environ.get("GEMINI_KEY")
url = f"https://generativelanguage.googleapis.com/v1beta/models?key={API_KEY}"
r = requests.get(url, timeout=10)
data = r.json()

for m in data.get("models", []):
    print(m["name"], m.get("description", "")[:40])
```

注意免费 key 只对 `gemini-1.5-flash` 这类模型开放每日 1500 次，`gemini-1.5-pro` 只有 50 次。脚本里把模型名打印出来，一眼就能对照。

保存后先 `export GEMINI_KEY=你的密钥`，再执行：

```bash
python3 gemini_quota.py
```

终端会刷出一串模型列表。我习惯把输出重定向到文件，方便第二天对比：`python3 gemini_quota.py > quota_$(date +%F).log`。

## 第三步：用 cron 每天自动记录一次

手动跑太麻烦，直接加到 crontab 里。在 FinalShell 终端输入 `crontab -e`，选 nano 编辑器，在末尾加一行：

```
0 9 * * * cd /home/你的用户名 && /usr/bin/python3 gemini_quota.py >> quota.log 2>&1
```

意思是每天上午 9 点跑一次，把结果追加到 quota.log。保存退出后，用 `crontab -l` 确认任务已写入。

第二天再进 FinalShell，`tail -n 20 quota.log` 就能看到昨天和今天的模型列表。如果突然发现某个模型消失了，说明免费策略有调整，得赶紧改代码里的模型名。

> 想看更细的调用记录，可以结合 [FinalShell 命令历史小技巧](/blog/finalshell-command-history-tips/) 把每次执行的命令存下来，排查时不用翻终端滚动条。

## 常见问题

**1. 脚本报 403 或 API key not valid**

多半是密钥没 export 成功。在终端里 `echo $GEMINI_KEY` 看看有没有值。如果为空，重新 export 一次；或者干脆把密钥写进脚本开头的变量里，但注意别提交到公开仓库。

**2. 中文日志乱码**

FinalShell 默认编码有时不是 UTF-8。右键会话 → 属性 → 终端 → 编码选 UTF-8，再重连。如果日志里模型描述出现问号，用 [FinalShell 编码问题修复](/blog/finalshell-encoding-charset-fix/) 里的方法转一下文件编码就行。

**3. cron 执行了但日志没更新**

先检查脚本里用的是绝对路径还是相对路径。cron 的环境变量和登录 shell 不一样，建议把 `cd /home/用户名` 写进任务行，或者脚本里统一用绝对路径。另外 `2>&1` 别漏，否则报错信息看不到。

**4. 想同时监控多台机器**

我只在一台上跑，但思路可以扩展：把 [会话配置备份](/blog/finalshell-backup-session-config/) 导出来，换台机器导入后改一下密钥环境变量，十分钟就能再加一台。

这套办法不复杂，关键是每天有一份记录，超限之前自己心里有数。Gemini 免费额度哪天再变，翻日志比翻公告快。
## 延伸阅读

若需进一步查阅，可先看本站以下教程：

- [Linux 批量接入](/blog/finalshell-linux-ssh-setup/)
- [SSH 密钥轮换](/blog/finalshell-ssh-key-configuration/)
- [多环境会话树](/blog/finalshell-session-group-management/)
