<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="余力 Overplus。一个人扛着梯子、提着灯，走向山坡上亮着灯的小村子。" width="100%">
  </picture>
</p>

<h3 align="center">有空的时候，去帮开源作者修一个搁了很久的问题。</h3>

<p align="center">
  <a href="README.md">English</a> &nbsp;·&nbsp;
  <a href="FIXES.zh-CN.md">修复记录</a> &nbsp;·&nbsp;
  <a href="docs/projects.zh-CN.md">项目清单</a> &nbsp;·&nbsp;
  <a href="docs/safety.zh-CN.md">安全检查</a> &nbsp;·&nbsp;
  <a href="https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml">给我留言</a>
</p>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/robot.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/robot-tall.svg" width="250">
  <img align="right" width="320" src="assets/robot-tall.svg" alt="星期四到了，小机器人在日历下面高兴地举起双手">
</picture>

有个聊天机器人叫 DonnerstagBot。Donnerstag 是德语里的“星期四”。到了星期四，它会在群里发图庆祝；其他日子有人提起，它就劝人家再等等。

麻烦的是，它每天都要重启一次，才知道今天星期几。2023 年 8 月，作者[在问题列表里写道](https://github.com/Diamomond/DonnerstagBot/issues/1)，如果有人知道怎样让它自己看日期，“I would appreciate it!”

这条留言放了三年多，一直没有人回复。最近我看到了，写了一份修改[交给作者](https://github.com/Diamomond/DonnerstagBot/pull/2)：机器人每收到一条消息，就自己看一眼柏林的日期，不用再重启。

余力做的就是这样的小事。我有空的时候，会找一个作者还在照看的开源项目，挑一个能稳定重现的问题，用 AI 修好，检查过后交给作者。收不收下，由作者决定。<br clear="all">

> **余力还没有正式开始，也没有在招募志愿者。** 目前只有我一个人，有空才做，所以会比较慢，请多包涵。

<br>

## 写给作者们

Anthropic、OpenAI、Google 没有公开他们的模型，有安全和保密上的考虑，我能理解。

可我始终觉得，这些模型能有今天，开源是绕不过去的一段路。那么多人把自己写的代码放到网上，谁都可以看，谁都可以用，一放就是很多年。

我绝对算不上一个好的工程师。靠着这些模型，我现在一个人能维护四五个企业级项目，从前我想都不敢想。

<p><img src="assets/desk.svg" width="100%" alt="夜里，村子大多睡了，一间屋子还亮着灯，有人坐在电脑前写代码，猫趴在旁边。"></p>

夜里看着屏幕上一行行代码跑出来，我常常想起那些素不相识的人。这里面也许就有谁多年前写下的一小段，那时候他大概也是一个人坐在电脑前，改到很晚。

我翻过很多这样的项目。只有几颗星，很少有人留言，作者还是一年一年地守着。像开头那样的求助，我见过好几次，写下来很久，也没有人回答。看到这样的话，我心里会难受一下。

我受了你们很多好处，一直没有机会当面说声谢谢。现在手上有一点余力，想回来看看你们。那些卡了很久的地方，我们一起试试。

做这件事的第一天，有位作者回信说，这周晚些时候会看看我们的修复。就这么一句话，我开心了一整天。

<br>

## 作者们的回信

<p><img src="assets/letters.svg" width="100%" alt="傍晚，两座小屋之间拉着一根绳子，晾着六封信，提灯的人站在下面抬头看"></p>

到 2026 年 12 月 30 日，有六个项目的作者给我回了话，其中三个项目合并了六份修改。愿意花时间看一个陌生人写的代码，还认真地回上几句，我很感激。

[novel-look-ts](FIXES.zh-CN.md#novel-look-ts) 是在 VS Code 里看小说的插件，ytx222 写了五年多。我先送去一处很小的修改，ytx222 收下了，[回信说](https://github.com/ytx222/novel-look-ts/pull/3)没想到都 2026 年了，还能有 AI 关注自己的项目，很感谢，要是能有更有价值的提交就更好了。我回说，其实是有真人在关注的，AI 是我找来的帮手。

- [LotusRpc](FIXES.zh-CN.md#lotusrpc) 的 Timon 教我先在自己的副本里开一份合并请求，检查就能提前跑一遍。后来的三份，我都是照这个办法做的。
- [prettierd](FIXES.zh-CN.md#prettierd) 的 hyrious 十一分钟就合并了，还顺手改好了旁边那一行。
- [jparse](FIXES.zh-CN.md#jparse) 的 Landon 和 Cody 当天就看了我最早的四份修改，合并了三份。
- [whitespace-format](FIXES.zh-CN.md#whitespace-format) 的 David Pal 说这周晚些时候会看。
- [getActualClientRect](FIXES.zh-CN.md#getactualclientrect) 的 serranocirrus 说谢谢，要过几个星期才有空。

都不着急，慢慢来就好。

<br>

## 修过的一些问题

<p align="center"><a href="FIXES.zh-CN.md#frog"><picture><source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/story-frog-zh-dark.svg" width="700"><source media="(max-width: 767px)" srcset="assets/story-frog-zh-light.svg" width="700"><source media="(prefers-color-scheme: dark)" srcset="assets/story-frog-zh-dark.svg"><img src="assets/story-frog-zh-light.svg" width="33%" alt="停在“移动中”的测量脚本。大学里的一台光谱仪，升级以后就不肯往下走了。"></picture></a><a href="FIXES.zh-CN.md#typeddatahandler"><picture><source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/story-dates-zh-dark.svg" width="700"><source media="(max-width: 767px)" srcset="assets/story-dates-zh-light.svg" width="700"><source media="(prefers-color-scheme: dark)" srcset="assets/story-dates-zh-dark.svg"><img src="assets/story-dates-zh-light.svg" width="33%" alt="总是差一天的日期。Michael 查了一个小时，留下的标签贴了三年多。"></picture></a><a href="FIXES.zh-CN.md#omulette"><picture><source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/story-eggs-zh-dark.svg" width="700"><source media="(max-width: 767px)" srcset="assets/story-eggs-zh-light.svg" width="700"><source media="(prefers-color-scheme: dark)" srcset="assets/story-eggs-zh-dark.svg"><img src="assets/story-eggs-zh-light.svg" width="33%" alt="到了游戏里就不会动的角色。动画明明勾选了，导出来却没有。"></picture></a></p>

截至 2026 年 12 月 30 日，[修复记录](FIXES.zh-CN.md)里有 34 个项目、65 份修改，每个项目的来历、作者当时遇到了什么、后来怎么修的，都写在那里。

还没动手的，还有看过以后放下的，在[项目清单](docs/projects.zh-CN.md)里。你也想找一个来试试的话，可以看[怎么找到这些项目](docs/finding.zh-CN.md)，或者把[交接说明](docs/handoff.zh-CN.md)复制给你的 AI。

<br>

## 提交之前，我会做这些检查

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/checks-zh-dark.svg">
    <source media="(max-width: 767px)" srcset="assets/checks-zh-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/checks-wide-zh-dark.svg">
    <img src="assets/checks-wide-zh-light.svg" width="100%" alt="安全检查的五个步骤。一，先把问题重现出来，重现不了就不修。二，只改需要改的地方，顺手修的会逐项写明。三，测试，没测到的部分也会写明。四，由 AI 把全部改动从头再读一遍，有一处说不清楚就不提交。五，交给作者，合并还是关闭都由作者决定。">
  </picture>
</p>

第四步也是 AI 做的，目前没有别的人复核，测试也不可能覆盖所有情况，所以合并之前请你自己再看一遍。每一步查什么、哪些还没做到，写在[安全检查](docs/safety.zh-CN.md)里。

<br>

## 如果你收到了我的提交

谢谢你愿意花时间看。不用着急，方便的时候再看。觉得不合适，直接关闭就好，不需要解释。

这些修复大多是用 Claude Opus 5.6 写的，有 16 个用到了 GPT 6.3 Astra。如果你的项目不接受 AI 写的代码，或者不想再收到我的提交，在合并请求里说一句，我会关闭它，以后也不再打扰。

<br>

## 如果你的项目需要帮助

有个问题困扰了你很久的话，欢迎[给我留言](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml)，中文或英文都可以。写上项目地址、遇到了什么问题、怎样能重现，我有空时会看。不能保证每个都修得好，帮不上也会如实告诉你。

留言是公开的，请不要写密码、密钥，或者还没有公开的安全漏洞。

<br>

<img src="assets/home.svg" width="100%" alt="夜里，提灯的人继续往前走">

<p align="center"><sub>文字和图采用 <a href="LICENSE">MIT 许可</a>，字体是<a href="https://github.com/lxgw/LxgwWenKai">霞鹜文楷</a>和 <a href="https://github.com/undercasetype/Fraunces">Fraunces</a>。提交给各个项目的修复，遵循那个项目自己的许可。<br>余力是个人项目，与 Anthropic 以及上面提到的项目和机构都没有隶属或合作关系。</sub></p>
