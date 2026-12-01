---
layout: article.njk
title: FinalShell 开着顺手，顺手把 Gemini 流式输出跑通了
description: 用 FinalShell 连上服务器后，怎么在 Node.js 和 Python 里把 Gemini API 的流式输出跑起来。给出完整可复制的两个示例，说明关键参数和常见返回为空、卡住的问题，照着做十分钟能出结果。
date: 2026-12-01
generated: true
category: 技术教程
tags: ["移动端","会话管理","端口转发"]
heroImage: "/static/images/photo-1486406146926-c627a92ad1ab.jpg"
heroAlt: "FinalShell 开着顺手，顺手把 Gemini 流式输出跑通了 配图"
---

我在 FinalShell 4.5.12 里连上一台测试服务器，想验证 Gemini API 的流式输出到底怎么接。这种本地写代码、服务器跑脚本的组合很常见，顺手把过程记录了下来，方便下次复用。

这篇文章解决的就是 Gemini API 流式输出的接入难题。看完你就能掌握从本地到服务器的完整调用链路，自己动手跑通一个流式响应的例子，并学会保存 FinalShell 会话配置以提高效率。

流式输出说白了就是边生成边返回，不用等整段跑完。下面两个示例都是能直接跑的版本。

## 三步把环境跑起来

**第一步**：在 FinalShell 终端里确认 Node 和 Python 版本。

```bash
node -v && python3 --version
```

Node 18+、Python 3.9+ 就够用。

**第二步**：装依赖。Node 用 `npm i @google/genai`，Python 用 `pip install google-genai`。两个 SDK 现在都统一到新包名了，别装旧包。

**第三步**：把 API Key 放到环境变量里，别写死在代码里。

```bash
export GEMINI_API_KEY="你的key"
```

## Node.js 版本

```js
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({ apiKey: process.env.GEMINI_API_KEY });
const stream = await ai.models.generateContentStream({
  model: "gemini-2.5-flash",
  contents: "用三句话解释什么是流式输出",
});

for await (const chunk of stream) {
  process.stdout.write(chunk.text ?? "");
}
```

关键是 `generateContentStream` 这个方法和 `for await` 循环。我第一次写时忘了加 await，拿到的不是流对象，直接报错。

## Python 版本

```python
from google import genai

client = genai.Client()
stream = client.models.generate_content_stream(
    model="gemini-2.5-flash",
    contents="用三句话解释什么是流式输出",
)

for chunk in stream:
    print(chunk.text or "", end="", flush=True)
```

`flush=True` 一定要加，不然缓冲会把效果吞掉，看起来像没流式。

我在 FinalShell 里跑这两个脚本时，习惯把命令历史翻出来改改参数，[命令历史的小技巧](/blog/finalshell-command-history-tips/)挺省事。如果终端里中文输出乱码，那是编码没配对，可以看[编码问题处理](/blog/finalshell-encoding-charset-fix/)。

## 常见问题

**流式返回一直是空的？** 先确认 key 有效，再检查模型名拼写。`gemini-2.5-flash` 写错一个字母就会静默失败。

**Node 报 stream is not async iterable？** 说明你拿到的是普通响应而不是流，检查是不是误用了 `generateContent`。

跑通之后建议把这段脚本和会话一起留着，下次换机器直接复制。
## 延伸阅读

若需进一步查阅，可先看本站以下教程：

- [多环境会话树](/blog/finalshell-session-group-management/)
- [SSH 密钥轮换](/blog/finalshell-ssh-key-configuration/)
