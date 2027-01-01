# 交给你的 AI

[English](handoff.md) · [怎么找到这些项目](finding.zh-CN.md) · [安全检查](safety.zh-CN.md) · [回到首页](../README.zh-CN.md)

<p><img src="../assets/handoff.svg" width="100%" alt="夜里，提灯的人照着亮，小机器人拿着一张清单"></p>

如果你也想帮开源作者修一个搁了很久的问题，可以把这一页交给你自己的 AI 编程助手。怎么找、怎么修、怎么跑检查、怎么写说明、怎么提交，我平时的做法都整理在[给 AI 的交接说明](agent-handoff.zh-CN.md)里，它读完就能照着做。

余力还没有招募志愿者，用这份材料不用告诉我，也不用署余力的名字。提交是你自己的，用你自己的账号，由你来回答作者。

## 在 Codex 里用余力

把这个仓库下载到 Mac 或其他电脑，在 Codex 里打开仓库根目录，新开对话，输入 `$overplus`。可以先试一句话。

> $overplus 帮我找两个最近还在维护的中文项目。先让我看看作者是怎么求助的、有没有人接手、你打算怎样验证。只读，不公开操作。

[查看技能](../.agents/skills/overplus/SKILL.md) · [换设备后接着做](../.agents/skills/overplus/references/session.md)

## 开始之前

- 准备一个隔离的环境，比如虚拟机、容器或者云端环境，里面不要放自己的文件、密码、钱包和浏览器登录。陌生的仓库可能有恶意代码。
- 准备一个 GitHub 账号，在[邮箱设置](https://github.com/settings/emails)里打开“Keep my email addresses private”，免得邮箱跟着提交一起公开。
- 先自己把[交接说明](agent-handoff.zh-CN.md)读一遍。

## 复制给 AI

把尖括号里的内容换成你的。AI 打不开链接的话，就把交接说明的全文一起贴给它。

**一，找一个问题**

```text
请先完整读完这份交接说明，再开始：
https://raw.githubusercontent.com/escape8585885555-blip/overplus/main/docs/agent-handoff.zh-CN.md

这次只做第 1 步和第 2 步：帮我找 3 个值得修的问题，按把握从大到小排。
我熟悉的语言：<比如 Python>
我能测试的系统和设备：<比如 Linux，没有显卡>

每个问题写明：项目和 issue 链接、作者最近一次亲自提交的日期、有没有人在修、
项目对 AI 代码的规定、打算怎么重现、怎么验证。
没查到的写没查到。不要 fork，不要留言，不要提交任何东西。
```

**二，修好它**

```text
请先完整读完这份交接说明，再开始：
https://raw.githubusercontent.com/escape8585885555-blip/overplus/main/docs/agent-handoff.zh-CN.md

要修的问题：<issue 链接>
我的 GitHub 账号：<账号>
我能测试的系统和设备：<比如 Linux>
你是什么模型：<型号，会写进合并请求>

从第 2 步做到第 5 步，再写好第 7 步的正文草稿。边做边写工作记录。
重现不了就停下来告诉我，不要硬修。
fork、推送、开合并请求、留言，每一样都先给我看内容，等我同意再做。
```

**三，另外检查一遍**

新开一个对话来做，不要接着上一个。能换一个模型更好。

```text
请先完整读完这份交接说明，再开始：
https://raw.githubusercontent.com/escape8585885555-blip/overplus/main/docs/agent-handoff.zh-CN.md

你没有参与这个修复，只做第 6 步，只看，不改代码。
代码在：<本地目录或分支链接>
要检查的提交：<完整的提交编号>
正文草稿：<贴在这里>

从头读完全部改动，按第 6 步的格式给我结论。有一处说不清楚，就写不通过。
```

**四，提交以后**

```text
请先完整读完这份交接说明，再开始：
https://raw.githubusercontent.com/escape8585885555-blip/overplus/main/docs/agent-handoff.zh-CN.md

我的合并请求：<链接>
现在的情况：<检查失败了，或者作者留言了>

照第 5 步和第 9 步处理。先告诉我原因和打算怎么做，回复先给我看草稿。
```

## 中间要你自己做的

- **看懂改动。** 提交之前自己读一遍，看不懂的地方让 AI 讲明白。讲不明白就不要提交。
- **点头。** 公开出去的东西，每一样都先看过再同意。
- **回答作者。** 作者来问，是在问你。
- **放下。** 重现不了、没法验证，或者项目不收 AI 写的代码，就换一个。

一次修一个就好。同一位作者手上，最多放两个还没处理的合并请求，对方多半也是一个人在维护。

## 几个可以参考的

- [trains_tweaks #14](https://github.com/Partonetrain/trains_tweaks/pull/14)：重现步骤和修改前后的对比。
- [gofile-uploader #21](https://github.com/alexmi256/gofile-uploader/pull/21)：没有测到的、没有通过的，都写了出来。
- [jparse #81](https://github.com/xexyl/jparse/pull/81)：只解决了一部分，所以没有写“修复了这个 issue”。
- [LotusRpc #328](https://github.com/tzijnge/LotusRpc/pull/328)：我在 GCC 和 Clang 上测过才提交，到了作者那边还是有五项检查失败。作者建议先在自己的 fork 里把检查跑一遍，这个办法我也刚开始用。

<br>

这些做法不能保证没有错误，[安全检查](safety.zh-CN.md)里写了我还没做到的地方。哪里写得不对，或者你有更好的办法，欢迎[告诉我](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml)。
