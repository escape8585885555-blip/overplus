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
  <a href="docs/finding.zh-CN.md">怎么找项目</a> &nbsp;·&nbsp;
  <a href="docs/handoff.zh-CN.md">交给你的 AI</a> &nbsp;·&nbsp;
  <a href="docs/safety.zh-CN.md">安全检查</a> &nbsp;·&nbsp;
  <a href="https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml">给我留言</a>
</p>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/robot.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/robot.svg" width="270">
  <img align="right" width="380" src="assets/robot.svg" alt="星期四到了，小机器人在日历前高兴地举起双手">
</picture>

有个聊天机器人叫 DonnerstagBot。Donnerstag 是德语里的“星期四”。到了星期四，它会在群里发图庆祝；其他日子有人提起，它就劝人家再等等。

麻烦的是，它每天都要重启一次，才知道今天星期几。2023 年 8 月，作者[在问题列表里写道](https://github.com/Diamomond/DonnerstagBot/issues/1)，如果有人知道怎样让它自己看日期，“I would appreciate it!”

这条留言放了三年多，一直没有人回复。最近我看到了，写了一份修改[交给作者](https://github.com/Diamomond/DonnerstagBot/pull/2)：机器人每收到一条消息，就自己看一眼柏林的日期，不用再重启。

余力做的就是这样的小事。我有空的时候，会找一个作者还在照看的开源项目，挑一个能稳定重现的问题，用 AI 修好，检查过后交给作者。收不收下，由作者决定。<br clear="all">

> **余力还没有正式开始，也没有在招募志愿者。** 目前只有我一个人，有空才做，所以会比较慢，请多包涵。

## 写给作者们

Anthropic、OpenAI、Google 没有公开他们的模型，有安全和保密上的考虑，我能理解。

可我始终觉得，这些模型能有今天，开源是绕不过去的一段路。那么多人把自己写的代码放到网上，谁都可以看，谁都可以用，一放就是很多年。

我绝对算不上一个好的工程师。靠着这些模型，我现在一个人能维护四五个企业级项目，从前我想都不敢想。

<p><img src="assets/desk.svg" width="100%" alt="夜里，村子大多睡了，一间屋子还亮着灯，有人坐在电脑前写代码，猫趴在旁边。"></p>

夜里看着屏幕上一行行代码跑出来，我常常想起那些素不相识的人。这里面也许就有谁多年前写下的一小段，那时候他大概也是一个人坐在电脑前，改到很晚。

我翻过很多这样的项目。只有几颗星，很少有人留言，作者还是一年一年地守着。像开头那样的求助，我见过好几次，写下来很久，也没有人回答。看到这样的话，我心里会难受一下。

我受了你们很多好处，一直没有机会当面说声谢谢。现在手上有一点余力，想回来看看你们。那些卡了很久的地方，我们一起试试。

做这件事的第一天，有位作者回信说，这周晚些时候会看看我们的修复。就这么一句话，我开心了一整天。

## 修过的一些问题

截至 2026 年 12 月 30 日，我向 33 个项目送去了 61 份修改。五个项目的维护者给我留了言，三个项目合并了六份修改。第一个合并的是 [prettierd](FIXES.zh-CN.md#命令行和开发工具)，作者 hyrious 当天就看了，还把旁边一处同样的问题也改了。

下面挑了十二个项目。前六个慢慢讲，后面还有[六个小故事](#再讲六个小故事)，点开题目就能读。其余的在[修复记录](FIXES.zh-CN.md)里。

<picture>
  <source media="(max-width: 767px)" srcset="assets/frog.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/frog.svg" width="270">
  <img align="right" width="380" src="assets/frog.svg" alt="雪地上的一台光谱仪">
</picture>

### FROG

[FROG](https://github.com/ImperialCollegeLondon/FROG) 是伦敦帝国理工学院一个课题组用来控制光谱仪的软件。代码从 2022 年 10 月写到现在，一千七百多次提交，大部分是 Alex Dewar 写的。

2024 年 12 月，他们升级了一个依赖库，之后测量脚本一运行就停在“移动中”。Alex 担心别的地方也藏着同样的问题，就先把版本固定住，想等有时间再把根源找出来。两年了，版本现在还固定着。

我很喜欢这份认真，手上又正好有空，就接着往下查。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

他们主要用这台仪器测冰和雪在远红外波段放出多少热量，数据给气候研究用。

Alex 在 [issue](https://github.com/ImperialCollegeLondon/FROG/issues/739) 里写了怎么重现，也写了一个能绕过去的办法，可是没有就这样绕过去。

程序登记“移动完成”这个通知时，新版本给的是一个临时对象，刚登记好就被清理掉了，通知也就一直收不到。Alex 担心的别处，我也一处一处看过，没有同样的问题。

[这份修改](https://github.com/ImperialCollegeLondon/FROG/pull/998)在软件自带的模拟设备上跑通了，还没有接过真正的仪器。

</details>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/transport.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/transport.svg" width="270">
  <img align="left" width="380" src="assets/transport.svg" alt="傍晚的电车">
</picture>

### transport-tracker

[transport-tracker](https://github.com/georgejkaye/transport-tracker) 是一个网站，用来记录坐过哪些公交和火车。George Kaye 从 2020 年 7 月写起，六年多，一千六百多次提交都是自己一个人写的，今年写得最勤，有八百多次。

这个月 George [开了一个 issue](https://github.com/georgejkaye/transport-tracker/issues/310)：后台偶尔会卡住，好像是数据库连接断了，不知道是什么引起的，但想把它修好。

偶尔才发生的毛病，守着它的时候往往不来。我在自己这边搭了一套，帮着守一守。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

我一次次把数据库连接断开，看它会怎么样。程序只在启动时连一次数据库，断了以后还拿着旧的那条，只有重启才会好。

[修改后](https://github.com/georgejkaye/transport-tracker/pull/371)，每次用之前会先检查，断了就重新连上。

George 那台服务器上的连接为什么会断，我这边查不到，合并请求里也写了。

</details>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/dates.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/dates.svg" width="270">
  <img align="right" width="380" src="assets/dates.svg" alt="同一时刻，一边是 23 日的夜里，一边是 24 日的白天">
</picture>

### TypedDataHandler

[TypedDataHandler](https://github.com/MichaelGoodeaux/TypedDataHandler) 是 Michael Goodeaux 写的 TypeScript 工具库，处理日期、数字、邮箱地址这些常见数据。仓库是 2023 年 7 月 24 日建的，今年 10 月刚发了 1.0.5。

建好仓库才两天，Michael 就[遇上一件怪事](https://github.com/MichaelGoodeaux/TypedDataHandler/issues/9)：日期格式化出来总是差一天。查了一个小时左右没查到原因，只好先把这个功能注释掉，给 issue 加了“help wanted”标签。

三年多过去，标签还在，这个功能也还停在那里。我希望它能重新用起来。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

原因在时区。代码里的 7 月 24 日指的是世界标准时间的零点，美洲这时还是 23 日傍晚，格式化出来就成了 23 日。电脑时区如果设成标准时间，测试又能通过，所以不好发现。

[修改后](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36)我在丹佛、上海等五个时区测过，结果都对。

改动不大。Michael 当初写的两个测试也原样放了回来，里面用的日期，就是建仓库的那一天。

</details>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/eggs.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/eggs.svg" width="270">
  <img align="left" width="380" src="assets/eggs.svg" alt="一个鸡蛋在走路，画成一格一格的动画">
</picture>

### omUlette

[omUlette](https://github.com/lifelandman/omUlette) 是一个 Blender 插件，把模型和动画导出成 Panda3D 游戏引擎用的 egg 格式。lifelandman 从 2023 年 4 月开始写，所有提交都是自己写的，Blender 升到 5.0 以后也跟着做了适配。

今年 8 月[有用户来问](https://github.com/lifelandman/omUlette/issues/6)：动画在列表里看得到，也勾选了，导出的文件里却没有，导成别的格式又是正常的。

花了很多工夫做好的角色，到了游戏里却不会动，换了谁都会着急。这个插件只有一位作者，我就想分担一点。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

要弄清楚哪种情况会漏，得把 Blender 里的几种设置挨个试一遍。试下来，没有放进 NLA 轨道的动画会被跳过，[修改后](https://github.com/lifelandman/omUlette/pull/7)会一起导出。

路上还遇到几处导出崩溃，也一起修了。

我是用脚本调用 Blender 测的，没有在界面上操作过。

</details>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/files.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/files.svg" width="270">
  <img align="right" width="380" src="assets/files.svg" alt="写着中文字的文件正飞向云端">
</picture>

### gofile-uploader

[gofile-uploader](https://github.com/alexmi256/gofile-uploader) 是往 Gofile 网站传文件的命令行工具，Alex Mihailescu 从 2023 年 9 月开始写。

去年 9 月 Alex 发现，文件名里有“美”这类字的时候，传上去会变成一串符号。试过的办法都一条条记在 [issue](https://github.com/alexmi256/gofile-uploader/issues/17) 里，最后说没有别的思路了。今年 3 月前后网站改版，整个工具都用不了。

这份记录帮了我很大的忙。前面的路 Alex 都走过了，我接着往下。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

用浏览器上传正常，把请求复制出来重发也正常，换了几种编码都没用，这些 Alex 都试过。我就去查发送请求的那个库，发现它默认会给英文以外的字符转码。

[修改后](https://github.com/alexmi256/gofile-uploader/pull/21)，中文和日文的文件名能原样传上去。

网站改版的事，Alex 在 README 开头写明了，说已经开始查。这份修改也一起处理了，免费账号可以重新上传。

我用游客账号在真实网站上试过，付费账号没有试。

</details>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/wells.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/wells.svg" width="270">
  <img align="left" width="380" src="assets/wells.svg" alt="一排水井，通到地下的含水层">
</picture>

### wells4hydrogeology

[wells4hydrogeology](https://github.com/RJbalikian/wells4hydrogeology) 是伊利诺伊州地质调查局和水资源调查局一起做的，用打井时留下的记录建立地下的分层模型。代码主要是 RJ Balikian 写的，2023 年 1 月开始，这个月还在更新。

去年 2 月 RJ [开了一个 issue](https://github.com/RJbalikian/wells4hydrogeology/issues/37)，只有两句话：有个函数好像不如以前稳定，不确定为什么，可能和 Linux 有关。

说不清哪里不对的问题，别人很难接手，也就容易一直放着。我想先替 RJ 找找看。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

我用项目自带的样例数据一步步试这个函数，发现 3782 口井的编号处理完只剩下 2 个。编号有 12 位，存它的类型最多放得下 10 位，超出以后数字就错了，而且不报错。

[修改后](https://github.com/RJbalikian/wells4hydrogeology/pull/54)编号能正确保留。

RJ 当初遇到的是不是这个问题，我不确定，合并请求里也写了。

</details>

## 再讲六个小故事

<details>
<summary><b>作者说，能不能再帮个更有用的忙</b> · novel-look-ts</summary>
<br>

<p><img src="assets/bookmark.svg" width="400" alt="书里新添了一页，红书签还留在原处"></p>

ytx222 写了五年多的 [novel-look-ts](https://github.com/ytx222/novel-look-ts)，让人在 VS Code 里也能读小说。我头一回替他改的地方，读书的人大概一辈子也碰不到。

他[收下了](https://github.com/ytx222/novel-look-ts/pull/3)，道了谢，又说，要是能有点更有价值的提交就更好了。

于是我找来一本只有两章的书，读到第二章的一半，停下来，给它续上第三章。

书架上已经看得见第三章了。点“下一章”，它说读完了。关上再打开，我又回到了第一章。

[第二回交过去的修改](https://github.com/ytx222/novel-look-ts/pull/4)，我想读连载的人用得上了。以后作者往后写，前面的字没动，书签就还夹在昨天读到的地方。

</details>

<details>
<summary><b>我去帮忙，先跟作者学了一招</b> · LotusRpc</summary>
<br>

<p><img src="assets/lotus-letter.svg" width="400" alt="一只纸船载着回信，经过一朵荷花"></p>

Timon 写的 [LotusRpc](https://github.com/tzijnge/LotusRpc) 能让电脑请一块小小的单片机替它算一道题。

我交了[第一份修改](https://github.com/tzijnge/LotusRpc/pull/328)，有几项检查没过。Timon 回信教了我一个办法。在我自己的副本里也给自己开一份合并请求，就能先把检查跑起来，不必每次等他来点一下。

往后那三份，我就照他说的做了。里面有一道题很简单，五减三。

我把减数写在前面，两个数都标好了名字。送到另一头，成了三减五。两边都没觉得哪里不对。

现在[测试里](https://github.com/tzijnge/LotusRpc/pull/333)把这道题写了两遍，先写五，先写三。两个信封拆开来，里面的东西得一模一样。

</details>

<details>
<summary><b>第一排站齐了，后面两排怎么办</b> · valkyrie-themes</summary>
<br>

<p><img src="assets/airwaves.svg" width="400" alt="四位戴着耳机的 DJ 排在调音台后面"></p>

[R/a/dio](https://github.com/R-a-dio/valkyrie-themes) 把电台里的人一排排介绍给听众。有一种窗口大小很有意思。第一排四位 DJ，右边两位的照片比左边两位高出一截。

我找到一行把照片往上提的代码，删掉，再看。果然齐了。

再往下看，第二排往下掉了 24 个像素，第三排掉了 48 个。

我把那行又请了回来。它原本是管两排之间空多少的，只是算错了第二排从谁开始。[改好以后](https://github.com/R-a-dio/valkyrie-themes/pull/28)，第一排四个人站齐了，后面的人一个也不用挪。

</details>

<details>
<summary><b>少了一篇新闻，多了一个按钮</b> · ITH2Ome</summary>
<br>

<p><img src="assets/news.svg" width="400" alt="四张报纸，一只燕子衔着差点丢掉的 30 号"></p>

在 Tai-Zhou 写的 [ITH2Ome](https://github.com/Tai-Zhou/ITH2Ome) 里，新闻读到底，有个“加载更多”。

我给它准备了四篇用来测试的新闻，编号 40、30、20、10，两篇一页。故意让第二页来得慢一点，等的时候又点了一下。

40、20、10。下面是两个“加载更多”。

头一次点，拿掉了按钮。第二次点，按钮已经不在了，就把挨着它的 30 拿掉了。再把 30 送去，程序还记得这篇登过，坚持不要。

[改过以后](https://github.com/Tai-Zhou/ITH2Ome/pull/13)，我又连点了两下。这回四篇都在，按钮也只有一个。

</details>

<details>
<summary><b>十三年前的一堂课，今天用手机看</b> · black-holes.org</summary>
<br>

<p><img src="assets/mirror.svg" width="400" alt="宇航员发出一道光，光从镜子折回"></p>

一位宇航员朝镜子打出一道光。光照到镜子，又回到她身边。从另一位宇航员那里看过去呢？

2013 年，[black-holes.org](https://github.com/sxs-collaboration/www_black-holes_org) 的作者把这堂相对论课写在网上。讲到这里，请读者按一下“Play 1”。

我照着按了。浏览器调到手机那么宽，前面的字都放得下，轮到看光怎么走，画面却有一截在外头。

我在本地用的还是当年的动画。[改了装它的框和播放器](https://github.com/sxs-collaboration/www_black-holes_org/pull/565)，再按一下，这回一趟来回都看得全了。没在真手机上试过。

</details>

<details>
<summary><b>四年多，十一分钟，还有旁边那一行</b> · prettierd</summary>
<br>

<p><img src="assets/two-lines.svg" width="400" alt="提灯的人走上山坡，两座相邻的小屋各亮着一扇窗"></p>

2022 年，有人告诉 hyrious，整理代码的插件连不上它自己的后台程序。hyrious 加了自动重启，没管用。自己这里又碰不到，就把[这条留言](https://github.com/hyrious/prettierd/issues/3)留着。

四年多以后，我在自己这边试出一种办法，能让它们找不到对方。我改了读端口号的地方，[交了过去](https://github.com/hyrious/prettierd/pull/5)。

十一分钟不到，hyrious 就合并了。打开一看，里面多了一份提交。他顺手把旁边读父进程号的那一行也改了。

这是余力第一份被收下的修改。我改了一行，他也改了一行。

</details>

## 项目清单和找法

<picture>
  <source media="(max-width: 767px)" srcset="assets/pins.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/pins.svg" width="270">
  <img align="right" width="380" src="assets/pins.svg" alt="公告板上钉着几张纸条，旁边挂着一盏灯">
</picture>

我把手边的单子放在了[项目清单](docs/projects.zh-CN.md)里：哪些已经提交了，哪些还没动手，哪些看过以后放下了，原因也写在上面。

有几个问题要用到 Arduino、NVIDIA 显卡或者 NetBSD 才能验证，我测试的环境里没有。如果你手边正好有，也许能帮上那位作者。

这些项目是一个一个翻出来的。搜什么话，怎么看作者还在不在，怎么重现，都写在[怎么找到这些项目](docs/finding.zh-CN.md)里，想找找看的话可以照着做。

想让自己的 AI 帮忙的话，[交接说明和提示词](docs/handoff.zh-CN.md)也准备好了，从找问题到提交都有，复制过去就能用。<br clear="all">

## 提交之前，我会做这些检查

收到陌生人写的代码，谨慎一点是应该的。现在每个修复都要走完下面这几步，才会提交给你。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/checks-zh-dark.svg">
    <img src="assets/checks-zh-light.svg" width="600" alt="安全检查的五个步骤。一，先把问题重现出来，重现不了就不修。二，只改需要改的地方，顺手修的会逐项写明。三，测试，没测到的部分也会写明。四，由 AI 把全部改动从头再读一遍，有一处说不清楚就不提交。五，交给作者，合并还是关闭都由作者决定。">
  </picture>
</p>

有几点要说明。第二遍检查也是 AI 做的，目前没有别的人复核。最早的 35 个修复和另外 6 个用 GPT 写的修复，是提交以后才补查的。测试也不可能覆盖所有情况，所以合并之前请你自己再看一遍。

每一步查什么、哪些还没做到、发现问题怎么告诉我，写在[安全检查](docs/safety.zh-CN.md)里。

## 如果你收到了我的提交

<picture>
  <source media="(max-width: 767px)" srcset="assets/mail.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/mail.svg" width="270">
  <img align="right" width="380" src="assets/mail.svg" alt="家门口的信箱里放着一封信">
</picture>

谢谢你愿意花时间看。

不用着急，你方便的时候再看。觉得不合适，直接关闭就好，不需要解释。

这些修复大多是用 Claude Opus 5.6 写的，有 12 个是用 GPT 6.3 Astra 写的。如果你的项目不接受 AI 写的代码，或者你不想再收到我的提交，在合并请求里说一句，我会关闭它，以后也不再打扰。<br clear="all">

## 如果你的项目需要帮助

<picture>
  <source media="(max-width: 767px)" srcset="assets/plane.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/plane.svg" width="270">
  <img align="left" width="380" src="assets/plane.svg" alt="亮着灯的窗口飞出一架纸飞机，提灯的人正朝它走来">
</picture>

如果有个问题困扰了你很久，欢迎[给我留言](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml)。告诉我项目地址、遇到了什么问题、怎样能重现，中文或英文都可以。

我有空时会看，看看能不能帮上忙。我不能保证每个问题都修得好，如果帮不上，也会如实告诉你。

留言是公开的，请不要写密码、密钥，或者还没有公开的安全漏洞。<br clear="all">

## 许可

这个仓库里的文字和图采用 [MIT 许可](LICENSE)，图里的字体是[霞鹜文楷](https://github.com/lxgw/LxgwWenKai)和 [Fraunces](https://github.com/undercasetype/Fraunces)。提交给各个项目的修复，遵循那个项目自己的许可。

余力是个人项目，与 Anthropic 以及上面提到的项目和机构都没有隶属或合作关系。

<img src="assets/home.svg" width="100%" alt="夜里，提灯的人继续往前走">
