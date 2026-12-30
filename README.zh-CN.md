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
  <a href="docs/handoff.zh-CN.md">交给你的 AI</a> &nbsp;·&nbsp;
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

## 作者们的回信

<p><img src="assets/letters.svg" width="100%" alt="傍晚，两座小屋之间拉着一根绳子，晾着六封信，提灯的人站在下面抬头看"></p>

到 2026 年 12 月 30 日，有六个项目的作者给我回了话，其中三个项目合并了六份修改。愿意花时间看一个陌生人写的代码，还认真地回上几句，我很感激。

<a id="novel-look-ts"></a>

### 其实是有真人在关注的

<picture>
  <source media="(max-width: 767px)" srcset="assets/bookmark.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/bookmark.svg" width="270">
  <img align="left" width="340" src="assets/bookmark.svg" alt="书里新添了几页，红书签还夹在原来的地方">
</picture>

<sub><a href="https://github.com/ytx222/novel-look-ts">novel-look-ts</a> · ytx222 · 2021 年 9 月起</sub>

在 VS Code 里看小说的插件，ytx222 写了五年多。我先送去一处很小的修改，ytx222 收下了，[回信说](https://github.com/ytx222/novel-look-ts/pull/3)没想到都 2026 年了，还能有 AI 关注自己的项目，很感谢，要是能有更有价值的提交就更好了。

我回说，其实是有真人在关注的，AI 是我找来的帮手。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

第一份修改补的是代码里的一处注记。有个类型太复杂，编译器推断不出来，ytx222 就先放着，注明是暂时的。补上以后，看书的人感觉不到有什么不同，所以那句话我很认同。

我就换成读者的样子用了一遍。追连载的时候，书会越写越长。我拿一本只有两章的书，读到第二章中间，再往文件末尾加上第三章。目录里看得到新的一章，点“下一章”，却说已经是最后一章了。关掉再打开，又回到了第一章。

[第二份修改](https://github.com/ytx222/novel-look-ts/pull/4)会先核对前面的内容，只要没有变，就把进度留在原来的地方，接着往下读。切换阅读模式时进度往回跳、从网盘下载时可能盖掉本地同名的书，也一起改了。这份还在等 ytx222 有空来看。

我在 VS Code 里试过。网盘只用本地搭的服务测过。旧书要先用新版打开一次，之后再更新，进度才留得住。

</details>

<a id="lotusrpc"></a>

### Timon 教我的办法

<picture>
  <source media="(max-width: 767px)" srcset="assets/lotus-letter.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/lotus-letter.svg" width="270">
  <img align="left" width="340" src="assets/lotus-letter.svg" alt="荷塘里漂着一只纸船，载着一封回信">
</picture>

<sub><a href="https://github.com/tzijnge/LotusRpc">LotusRpc</a> · Timon Zijnge · 2022 年 11 月起</sub>

有了它，电脑可以直接指挥单片机（电器里的那种小芯片）做事。Timon 写了四年，还在标题旁边放了一朵小花 🌼。

[第一份修改](https://github.com/tzijnge/LotusRpc/pull/328)送过去，有几项检查没过。Timon 回信道了谢，教我先在自己的副本里开一份合并请求，检查就能提前跑一遍。后来的三份，我都是照这个办法做的。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

今年 11 月 Timon [发现](https://github.com/tzijnge/LotusRpc/issues/310)，参数和函数同名的时候，生成的代码编译不过。原因、例子和几种改法都写在里面，我照着其中一种做完了。我顺便提到还有两个名字也会这样，Timon 请我单独记下来，[这一份](https://github.com/tzijnge/LotusRpc/pull/332)把它们也改好了。

另外两处是试用的时候碰到的。请单片机算 5 减 3，如果先写 3、后写 5，[送过去就成了 3 减 5](https://github.com/tzijnge/LotusRpc/pull/333)，两边都不报错。传“héllo”这样带重音的词，[最后一个字母会丢掉](https://github.com/tzijnge/LotusRpc/pull/334)，后面的数据也跟着读错。

别人送来的修改总会卡在一项要密钥的检查上，Timon 说会去调整设置，以后不再这样。四份都还在等 Timon 看。

</details>

<a id="prettierd"></a>

### 旁边那一行，hyrious 也改好了

<picture>
  <source media="(max-width: 767px)" srcset="assets/two-lines.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/two-lines.svg" width="270">
  <img align="left" width="340" src="assets/two-lines.svg" alt="山坡上两座挨着的小屋，各亮着一扇窗，有人提着灯走上来">
</picture>

<sub><a href="https://github.com/hyrious/prettierd">prettierd</a> · hyrious · 2022 年 2 月起</sub>

在 Sublime Text 里整理代码格式的插件。2022 年 8 月[有用户说](https://github.com/hyrious/prettierd/issues/3)它连不上自己的后台程序，hyrious 加了自动重启，还是不行，自己这边又重现不出来，就一直把这份报告留着。

四年多以后，我找到了一种会这样的情况。[送过去](https://github.com/hyrious/prettierd/pull/5)十一分钟，hyrious 就合并了，还顺手改好了旁边那一行。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

hyrious 觉得原来的插件太慢，就自己写了一个，快五年了。

插件启动后台程序的时候，会告诉它用哪个端口。可是电脑里要是正好设过一个叫 PORT 的环境变量，后台会先听那一个，开到别的端口上去，插件就找不到它了。改成先听插件的，就好了。

合并以前，hyrious 看到旁边读进程号的那一行也是同样的写法，就一起改了。然后关掉了那份报告，说再有人遇到，可以重新打开。这是余力第一份被收下的修改。

接着读代码，又看到一处：文件很大的时候，插件整理的是硬盘上的旧版本，还没保存的内容会丢。[这份修改](https://github.com/hyrious/prettierd/pull/6) hyrious 当天也合并了。

当年那位用户的日志里，后台开在默认的端口上，所以那时候遇到的也许是别的原因。我没有在 Sublime Text 的界面里试过。

</details>

### 还有几封

[jparse](FIXES.zh-CN.md#命令行和开发工具) 的 Landon 和 Cody 当天就看了我最早的四份修改，合并了三份。剩下的一份，Landon 想先在自己那边测过，再仔细看。

[whitespace-format](FIXES.zh-CN.md#命令行和开发工具) 的 David Pal 说这周晚些时候会看。[getActualClientRect](FIXES.zh-CN.md#游戏网页和嵌入式开发) 的 serranocirrus 说谢谢，要过几个星期才有空。都不着急，慢慢来就好。

## 修过的一些问题

截至 2026 年 12 月 30 日，我向 33 个项目送去了 64 份修改。这里再讲九个，其余的都在[修复记录](FIXES.zh-CN.md)里。

<a id="frog"></a>

### 停在“移动中”的测量脚本

<picture>
  <source media="(max-width: 767px)" srcset="assets/frog.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/frog.svg" width="270">
  <img align="left" width="340" src="assets/frog.svg" alt="雪地上的一台光谱仪">
</picture>

<sub><a href="https://github.com/ImperialCollegeLondon/FROG">FROG</a> · Alex Dewar 和同事 · 2022 年 10 月起</sub>

伦敦帝国理工学院的一个课题组用它控制光谱仪。2024 年 12 月，他们升级了一个依赖库，测量脚本从此一运行就停在“移动中”。Alex 担心别的地方也藏着同样的问题，就先把版本固定住，想等有时间再找根源。两年了，还固定着。

我很喜欢这份认真，手上又正好有空，就接着往下查。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

他们主要用这台光谱仪测冰和雪在远红外波段放出多少热量，数据给气候研究用。软件一千七百多次提交，大部分是 Alex 写的。

Alex 在 [issue](https://github.com/ImperialCollegeLondon/FROG/issues/739) 里写了怎么重现，也写了一个能绕过去的办法，可是没有就这样绕过去。

程序登记“移动完成”这个通知时，新版本给的是一个临时对象，刚登记好就被清理掉了，通知也就一直收不到。Alex 担心的别处，我也一处一处看过，没有同样的问题。

[这份修改](https://github.com/ImperialCollegeLondon/FROG/pull/998)在软件自带的模拟设备上跑通了，还没有接过真正的仪器。

</details>

<a id="transport-tracker"></a>

### 偶尔才断一次的连接

<picture>
  <source media="(max-width: 767px)" srcset="assets/transport.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/transport.svg" width="270">
  <img align="left" width="340" src="assets/transport.svg" alt="傍晚的电车">
</picture>

<sub><a href="https://github.com/georgejkaye/transport-tracker">transport-tracker</a> · George Kaye · 2020 年 7 月起</sub>

一个记录自己坐过哪些公交和火车的网站，六年多，一千六百多次提交都是 George 一个人写的。这个月 George [说](https://github.com/georgejkaye/transport-tracker/issues/310)，后台偶尔会卡住，好像是数据库断了，不知道为什么，但想把它修好。

偶尔才发生的毛病，守着它的时候往往不来。我在自己这边搭了一套，帮着守一守。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

我一次次把数据库连接断开，看它会怎么样。程序只在启动时连一次数据库，断了以后还拿着旧的那条，只有重启才会好。

[修改后](https://github.com/georgejkaye/transport-tracker/pull/371)，每次用之前会先检查，断了就重新连上。

George 那台服务器上的连接为什么会断，我这边查不到，合并请求里也写了。

</details>

<a id="typeddatahandler"></a>

### 总是差一天的日期

<picture>
  <source media="(max-width: 767px)" srcset="assets/dates.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/dates.svg" width="270">
  <img align="left" width="340" src="assets/dates.svg" alt="同一时刻，一边是 23 日的夜里，一边是 24 日的白天">
</picture>

<sub><a href="https://github.com/MichaelGoodeaux/TypedDataHandler">TypedDataHandler</a> · Michael Goodeaux · 2023 年 7 月起</sub>

处理日期、数字、邮箱地址的 TypeScript 工具库。建好仓库才两天，Michael 就[遇上一件怪事](https://github.com/MichaelGoodeaux/TypedDataHandler/issues/9)：日期格式化出来总是差一天。查了一个小时左右没查到，只好先把这个功能注释掉，给 issue 贴上“help wanted”。

三年多过去，标签还在。我希望这个功能能重新用起来。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

原因在时区。代码里的 7 月 24 日指的是世界标准时间的零点，美洲这时还是 23 日傍晚，格式化出来就成了 23 日。电脑时区如果设成标准时间，测试又能通过，所以不好发现。

[修改后](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36)我在丹佛、上海等五个时区测过，结果都对。

改动不大。Michael 当初写的两个测试也原样放了回来，里面用的日期，就是建仓库的那一天。

</details>

<a id="omulette"></a>

### 到了游戏里就不会动的角色

<picture>
  <source media="(max-width: 767px)" srcset="assets/eggs.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/eggs.svg" width="270">
  <img align="left" width="340" src="assets/eggs.svg" alt="一个鸡蛋在走路，画成一格一格的动画">
</picture>

<sub><a href="https://github.com/lifelandman/omUlette">omUlette</a> · lifelandman · 2023 年 4 月起</sub>

把 Blender 里的模型和动画导出给 Panda3D 游戏引擎的插件。今年 8 月[有用户来问](https://github.com/lifelandman/omUlette/issues/6)，动画明明勾选了，导出的文件里却没有，导成别的格式又是正常的。

花了很多工夫做好的角色，到了游戏里却不会动，换了谁都会着急。这个插件只有一位作者，我就想分担一点。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

所有提交都是 lifelandman 自己写的，Blender 升到 5.0 以后也跟着做了适配。

要弄清楚哪种情况会漏，得把 Blender 里的几种设置挨个试一遍。试下来，没有放进 NLA 轨道的动画会被跳过，[修改后](https://github.com/lifelandman/omUlette/pull/7)会一起导出。

路上还遇到几处导出崩溃，也一起修了。

我是用脚本调用 Blender 测的，没有在界面上操作过。

</details>

<a id="gofile-uploader"></a>

### 文件名里的“美”字

<picture>
  <source media="(max-width: 767px)" srcset="assets/files.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/files.svg" width="270">
  <img align="left" width="340" src="assets/files.svg" alt="写着中文字的文件正飞向云端">
</picture>

<sub><a href="https://github.com/alexmi256/gofile-uploader">gofile-uploader</a> · Alex Mihailescu · 2023 年 9 月起</sub>

往 Gofile 网站传文件的命令行工具。去年 9 月 Alex 发现，文件名里有“美”这类字的时候，传上去会变成一串符号。试过的办法都一条条记在 [issue](https://github.com/alexmi256/gofile-uploader/issues/17) 里，最后说没有别的思路了。

这份记录帮了我很大的忙。前面的路 Alex 都走过了，我接着往下。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

用浏览器上传正常，把请求复制出来重发也正常，换了几种编码都没用，这些 Alex 都试过。我就去查发送请求的那个库，发现它默认会给英文以外的字符转码。

[修改后](https://github.com/alexmi256/gofile-uploader/pull/21)，中文和日文的文件名能原样传上去。

今年 3 月前后网站改版，整个工具都用不了。Alex 在 README 开头写明了，说已经开始查。这份修改也一起处理了，免费账号可以重新上传。

我用游客账号在真实网站上试过，付费账号没有试。

</details>

<a id="wells4hydrogeology"></a>

### 三千多口井，只剩两个编号

<picture>
  <source media="(max-width: 767px)" srcset="assets/wells.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/wells.svg" width="270">
  <img align="left" width="340" src="assets/wells.svg" alt="一排水井，通到地下的含水层">
</picture>

<sub><a href="https://github.com/RJbalikian/wells4hydrogeology">wells4hydrogeology</a> · RJ Balikian · 2023 年 1 月起</sub>

伊利诺伊州的地质调查局和水资源调查局，用打井时留下的记录建立地下的分层模型。去年 2 月 RJ [开了一个 issue](https://github.com/RJbalikian/wells4hydrogeology/issues/37)，只有两句话：有个函数好像不如以前稳定，不确定为什么，可能和 Linux 有关。

说不清哪里不对的问题，别人很难接手，也就容易一直放着。我想先替 RJ 找找看。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

我用项目自带的样例数据一步步试这个函数，发现 3782 口井的编号处理完只剩下 2 个。编号有 12 位，存它的类型最多放得下 10 位，超出以后数字就错了，而且不报错。

[修改后](https://github.com/RJbalikian/wells4hydrogeology/pull/54)编号能正确保留。

RJ 当初遇到的是不是这个问题，我不确定，合并请求里也写了。

</details>

<a id="black-holes"></a>

### 2013 年写下的一堂课

<picture>
  <source media="(max-width: 767px)" srcset="assets/mirror.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/mirror.svg" width="270">
  <img align="left" width="340" src="assets/mirror.svg" alt="宇航员朝镜子发出一道光，光又折了回来">
</picture>

<sub><a href="https://github.com/sxs-collaboration/www_black-holes_org">black-holes.org</a> · Leo C. Stein、Michael Boyle 等</sub>

一群研究黑洞的科学家办的网站，2013 年写了一课讲相对论，还配了动画。动画是用 Flash 做的，后来的浏览器都放不了。去年 2 月 Leo 专门加了一个播放器，让它重新动起来。

在手机那么宽的窗口里，动画有一截看不到，我想帮着补上这一点。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

这一课讲的是，“同时”在两个人眼里可以不一样。课文请读者自己按下按钮，一幅一幅看。第一位宇航员朝镜子打出一道光，光碰到镜子再折回来，第二位正好从旁边飞过。在第一位看来，两人擦肩而过的时候，光刚好碰到镜子。换到第二位那里，这两件事就有了先后。

页面上的字在手机上会自动换行，只有动画的宽和高是写死的。[修改后](https://github.com/sxs-collaboration/www_black-holes_org/pull/565)它会跟着屏幕缩小，在电脑上还是原来的大小。

我用原来的动画在浏览器里试了七种宽度，没有拿真手机试过。

</details>

<a id="valkyrie-themes"></a>

### 站不齐的四位 DJ

<picture>
  <source media="(max-width: 767px)" srcset="assets/airwaves.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/airwaves.svg" width="270">
  <img align="left" width="340" src="assets/airwaves.svg" alt="四位戴着耳机的 DJ 坐在同一排，面前是一台调音台">
</picture>

<sub><a href="https://github.com/R-a-dio/valkyrie-themes">valkyrie-themes</a> · ixces、Wessie、Vin 等 · 2024 年 2 月起</sub>

R/a/dio 是一个网络电台，这里放着它网站的各种主题，圣诞、新年和万圣节都有专门的一套。员工页把 DJ 的照片一排一排摆出来，窗口在某些宽度时，第一排右边两位会比左边两位高出一截。

几个人照看了快三年，我去的前一天还在更新。我也想帮着把照片摆齐。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

有一行样式专门把照片往上提，免得两排之间隔得太远。我先试着删掉它，第一排齐了，第二排却往下掉，第三排掉得更多。原来它是有用的，只是算错了该从第几位开始提。

网页排照片的时候，看的是这一栏有多宽。提照片的时候，看的却是整个窗口有多宽。[修改后](https://github.com/R-a-dio/valkyrie-themes/pull/28)两边看的是同一个宽度，一排放得下四位，就从第五位开始提。

我用样例照片试了八套主题、十六种窗口宽度，没有把整个网站跑起来。

</details>

<a id="ith2ome"></a>

### 多点一下，就少了一篇新闻

<picture>
  <source media="(max-width: 767px)" srcset="assets/news.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/news.svg" width="270">
  <img align="left" width="340" src="assets/news.svg" alt="四张报纸，一只燕子衔着差点丢掉的 30 号">
</picture>

<sub><a href="https://github.com/Tai-Zhou/ITH2Ome">ITH2Ome</a> · Tai-Zhou · 2021 年 5 月起</sub>

在 VS Code 里看 IT 之家新闻的插件，README 里写着“划水特供版”。五年多，八十几次提交都是 Tai-Zhou 一个人的。

网慢的时候，人总会忍不住再点一下“加载更多”，结果列表里少了一篇新闻，按钮倒多出来一个。划水本来就是想歇一会儿，我不想让人被这种小事绊住。<br clear="all">

<details>
<summary>问题出在哪里，怎么修的</summary>
<br>

每点一次，程序都会先把列表的最后一项拿掉，那里本来是“加载更多”的按钮。下一页还没回来又点一次，最后一项已经换成了新闻，拿掉的就是它。程序还记得这篇已经放过，下一页再送来也不收。

[修改后](https://github.com/Tai-Zhou/ITH2Ome/pull/13)，同一页只请求一次，拿到内容才换掉按钮，等的时候多点几下也没关系。

新闻和网速都是我模拟的，没有在 VS Code 的界面和真实的接口上试过。

</details>

## 项目清单和找法

<picture>
  <source media="(max-width: 767px)" srcset="assets/pins.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/pins.svg" width="270">
  <img align="left" width="340" src="assets/pins.svg" alt="公告板上钉着几张纸条，旁边挂着一盏灯">
</picture>

我把手边的单子放在了[项目清单](docs/projects.zh-CN.md)里：哪些已经提交了，哪些还没动手，哪些看过以后放下了，原因也写在上面。

有几个问题要用到 Arduino、NVIDIA 显卡或者 NetBSD 才能验证，我测试的环境里没有。如果你手边正好有，也许能帮上那位作者。<br clear="all">

这些项目是一个一个翻出来的。搜什么话，怎么看作者还在不在，怎么重现，都写在[怎么找到这些项目](docs/finding.zh-CN.md)里，想找找看的话可以照着做。

想让自己的 AI 帮忙的话，[交接说明和提示词](docs/handoff.zh-CN.md)也准备好了，从找问题到提交都有，复制过去就能用。

## 提交之前，我会做这些检查

收到陌生人写的代码，谨慎一点是应该的。每个修复都要走完下面这几步。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/checks-zh-dark.svg">
    <source media="(max-width: 767px)" srcset="assets/checks-zh-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/checks-wide-zh-dark.svg">
    <img src="assets/checks-wide-zh-light.svg" width="100%" alt="安全检查的五个步骤。一，先把问题重现出来，重现不了就不修。二，只改需要改的地方，顺手修的会逐项写明。三，测试，没测到的部分也会写明。四，由 AI 把全部改动从头再读一遍，有一处说不清楚就不提交。五，交给作者，合并还是关闭都由作者决定。">
  </picture>
</p>

有几点要说明。第四步也是 AI 做的，目前没有别的人复核。最早的 35 个修复，还有后来的十几个，这一步是提交以后才补上的。测试也不可能覆盖所有情况，所以合并之前请你自己再看一遍。

每一步查什么、哪些还没做到、发现问题怎么告诉我，写在[安全检查](docs/safety.zh-CN.md)里。

## 如果你收到了我的提交

<picture>
  <source media="(max-width: 767px)" srcset="assets/mail.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/mail.svg" width="270">
  <img align="left" width="340" src="assets/mail.svg" alt="家门口的信箱里放着一封信">
</picture>

谢谢你愿意花时间看。

不用着急，你方便的时候再看。觉得不合适，直接关闭就好，不需要解释。

这些修复大多是用 Claude Opus 5.6 写的，有 15 个用到了 GPT 6.3 Astra。如果你的项目不接受 AI 写的代码，或者你不想再收到我的提交，在合并请求里说一句，我会关闭它，以后也不再打扰。<br clear="all">

## 如果你的项目需要帮助

<picture>
  <source media="(max-width: 767px)" srcset="assets/plane.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/plane.svg" width="270">
  <img align="left" width="340" src="assets/plane.svg" alt="亮着灯的窗口飞出一架纸飞机，提灯的人正朝它走来">
</picture>

如果有个问题困扰了你很久，欢迎[给我留言](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml)。告诉我项目地址、遇到了什么问题、怎样能重现，中文或英文都可以。

我有空时会看，看看能不能帮上忙。我不能保证每个问题都修得好，如果帮不上，也会如实告诉你。

留言是公开的，请不要写密码、密钥，或者还没有公开的安全漏洞。<br clear="all">

## 许可

这个仓库里的文字和图采用 [MIT 许可](LICENSE)，图里的字体是[霞鹜文楷](https://github.com/lxgw/LxgwWenKai)和 [Fraunces](https://github.com/undercasetype/Fraunces)。提交给各个项目的修复，遵循那个项目自己的许可。

余力是个人项目，与 Anthropic 以及上面提到的项目和机构都没有隶属或合作关系。

<img src="assets/home.svg" width="100%" alt="夜里，提灯的人继续往前走">
