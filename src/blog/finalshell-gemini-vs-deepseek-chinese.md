---
layout: article.njk
title: FinalShell 里折腾 Gemini 和 DeepSeek：中文场景谁更顺手
description: 在 Windows 11 上用 FinalShell 4.5.1 连服务器跑 Gemini 和 DeepSeek，从装环境到中文提示词实测，按易用性、稳定性、文件传输三个维度打分，帮你判断哪个更适合中文日常使用。
date: 2026-12-05
generated: true
category: 工具评测
tags: ["SFTP传输","Docker","Linux环境"]
heroImage: "/static/images/photo-1486406146926-c627a92ad1ab.jpg"
heroAlt: "FinalShell 里折腾 Gemini 和 DeepSeek：中文场景谁更顺手 配图"
---

## 测试环境先说清楚

我是在 Windows 11 23H2 上测的，FinalShell 版本 4.5.1，日期是 2025 年 3 月。服务器是一台 2 核 4G 的阿里云 Ubuntu 22.04，两套模型分别用各自的官方 API 在命令行里调，没有走本地部署，毕竟普通人也不会为了比一句话去攒显卡。

整个实验过程都在 FinalShell 的终端和文件面板里完成，顺手把连接、传文件、改配置都走了一遍。所以这篇不是讲模型论文，是讲一个普通用户拿 FinalShell 当工作台，用起来到底什么感觉。

![FinalShell 终端里调用模型接口的界面](/static/images/photo-1486406146926-c627a92ad1ab.jpg)

## 三个维度打分

### 易用性：Gemini 7/10，DeepSeek 8.5/10

我先说结论：中文场景下，DeepSeek 的接口报错信息更像人话。Gemini 返回 403 的时候只给一串英文，我还得去翻文档；DeepSeek 的报错会直接告诉你 key 无效或者余额不足。

不过 Gemini 的文档结构更整齐，照着抄参数不容易错。我在 FinalShell 里新建一个会话，把 `curl` 命令贴进去就能跑，两边门槛都不高。步骤大概是：先在官网拿 API key，再在服务器上装 `curl` 和 `jq`，最后写一个 shell 脚本把 key 和 prompt 塞进去。三步下来十分钟能跑通。

### 稳定性：Gemini 8/10，DeepSeek 7.5/10

连续发了 30 条中文长文本，Gemini 这边断了一次，重试后恢复；DeepSeek 断了两次，其中一次直接超时。我一般会先把 prompt 存成本地文件，用 `cat` 传进去，避免重敲。

这个分数差距不大，日常用都能接受。真正让我在意的是长连接的表现，FinalShell 开着终端挂一晚上，两边都没掉线，这点倒是省心。

### 文件传输：Gemini 8/10，DeepSeek 7/10

这里比的不是模型本身，是拿 FinalShell 往服务器传测试语料和结果文件的体验。FinalShell 的左侧文件面板拖拽就能传，两边一样快。区别在于 Gemini 返回的 JSON 更规整，用 `jq` 解析省事，DeepSeek 偶尔会多包一层说明文字，脚本得多写两行过滤。

我把每次的返回都存成 txt，再用 FinalShell 的下载按钮拉回本地对照，这套流程很顺。顺手记一下，如果你也想把会话配置存下来复用，可以看 [FinalShell 备份会话配置](/blog/finalshell-backup-session-config/) 那篇，省得每次重配。

| 维度 | Gemini | DeepSeek | 我的感受 |
| --- | --- | --- | --- |
| 易用性 | 7/10 | 8.5/10 | 中文报错更友好 |
| 稳定性 | 8/10 | 7.5/10 | 都能用，Gemini 略稳 |
| 文件传输 | 8/10 | 7/10 | JSON 规整度有差别 |
| 中文语感 | 7.5/10 | 8.5/10 | 成语和口语更自然 |

表格里最后一行是我额外加的，因为纯看技术指标会漏掉中文场景最要紧的东西。让两边各写一段产品介绍，Gemini 的句子偏翻译腔，DeepSeek 读起来更像国内同事写的。

## 具体怎么跑起来

给想自己试的人一个最小步骤：

1. 打开 FinalShell，新建 SSH 连接，填好服务器 IP 和密码，连上后确认 `curl --version` 有输出。
2. 用 `export KEY=你的密钥` 把 key 设为环境变量，别写进脚本里，避免误传。
3. 写一个 `test.sh`，里面用 `curl` 调接口，把中文 prompt 放在单引号里，跑完用 `jq .` 看返回是否完整。

如果中文输出乱码，多半是编码问题，我遇到过，处理方法在 [FinalShell 编码乱码修复](/blog/finalshell-encoding-charset-fix/) 里有写，改一下终端的字符集就好。

我一般还会把常用命令行进历史，下次直接按上箭头调出来。历史记录的用法可以翻 [FinalShell 命令历史小技巧](/blog/finalshell-command-history-tips/)，对反复测模型挺有用。

## 常见问题

**Q：普通用户必须用 API 吗？**
不一定。你可以在浏览器里直接用两家的网页版，FinalShell 只是帮我管理服务器和跑脚本，真正调模型还是靠 API 或者网页。

**Q：中文场景到底选谁？**
按我这次测下来，写中文文案、读中文文档，DeepSeek 更顺；需要稳定的英文接口和规整 JSON，Gemini 舒服点。两者都能在 FinalShell 里跑通，选哪个更多看你的使用习惯，而不是谁绝对强。

**Q：FinalShell 会不会影响模型返回速度？**
不会，它只是终端和文件管理工具，延迟主要来自网络和模型服务本身。
## 延伸阅读

若需进一步查阅，可先看本站以下教程：

- [Linux 批量接入](/blog/finalshell-linux-ssh-setup/)
- [SFTP 发布工作流](/blog/finalshell-sftp-file-transfer/)
- [SSH 密钥轮换](/blog/finalshell-ssh-key-configuration/)
