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
  <a href="docs/safety.zh-CN.md">安全检查</a> &nbsp;·&nbsp;
  <a href="https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml">给我留言</a>
</p>

<br>

有个聊天机器人叫 DonnerstagBot。Donnerstag 是德语里的“星期四”。到了星期四，它会在群里发图庆祝；其他日子有人提起，它就劝人家再等等。

麻烦的是，它每天都要重启一次，才知道今天星期几。2023 年 8 月，作者[在问题列表里写道](https://github.com/Diamomond/DonnerstagBot/issues/1)，如果有人知道怎样让它自己看日期，“I would appreciate it!”

这条留言放了三年多，一直没有人回复。最近我看到了，写了一份修改[交给作者](https://github.com/Diamomond/DonnerstagBot/pull/2)：机器人每收到一条消息，就自己看一眼柏林的日期，不用再重启。

余力做的就是这样的小事。我有空的时候，会找一个作者还在照看的开源项目，挑一个能稳定重现的问题，用 AI 修好，检查过后交给作者。收不收下，由作者决定。

> **余力还没有正式开始，也没有在招募志愿者。** 目前只有我一个人，有空才做，所以会比较慢，请多包涵。

## 修过的一些问题

截至 2026 年 12 月 30 日，我向 23 个项目提交了 45 个修复，都还在等作者查看，还没有一个被合并。下面是其中六个，其余的都在[修复记录](FIXES.zh-CN.md)里。

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/frog.svg" alt="雪地上的一台光谱仪" width="100%">
<p><b><a href="https://github.com/ImperialCollegeLondon/FROG">FROG</a></b><br>
伦敦帝国理工学院用它控制光谱仪，测量冰雪这类地表怎样向太空散热。</p>
<p>升级一个依赖以后，测量脚本总是停在“移动中”。原来，新版本里“移动完成”的通知刚登记好，就被当成垃圾清理掉了。</p>
<p><a href="https://github.com/ImperialCollegeLondon/FROG/pull/998">看这份修改</a></p>
</td>
<td width="50%" valign="top">
<img src="assets/transport.svg" alt="傍晚的电车" width="100%">
<p><b><a href="https://github.com/georgejkaye/transport-tracker">transport-tracker</a></b><br>
一个用来记录自己坐过哪些公共交通的网站。</p>
<p>后台偶尔会整个停住，重启才能恢复。数据库的连接断了以后，程序还一直拿着旧的那条。修改后，每次用之前先看一眼，断了就重新连上。</p>
<p><a href="https://github.com/georgejkaye/transport-tracker/pull/371">看这份修改</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/dates.svg" alt="同一时刻，一边是 23 日的夜里，一边是 24 日的白天" width="100%">
<p><b><a href="https://github.com/MichaelGoodeaux/TypedDataHandler">TypedDataHandler</a></b><br>
处理日期、数字和邮箱地址的 TypeScript 小工具。</p>
<p>7 月 24 日，格式化之后成了 7 月 23 日。原因在时区：伦敦的零点，在美洲还是前一天的晚上。换一台时区不同的电脑，这个问题可能就不出现，所以很难查。</p>
<p><a href="https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36">看这份修改</a></p>
</td>
<td width="50%" valign="top">
<img src="assets/eggs.svg" alt="一个鸡蛋在走路，画成一格一格的动画" width="100%">
<p><b><a href="https://github.com/lifelandman/omUlette">omUlette</a></b><br>
把 Blender 里的模型和动画导出给 Panda3D 游戏引擎，文件格式就叫 egg。</p>
<p>有些动画明明勾选了，导出的文件里却没有。修改后，没有放进 NLA 轨道的动画也会一起导出。</p>
<p><a href="https://github.com/lifelandman/omUlette/pull/7">看这份修改</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/files.svg" alt="写着中文字的文件正飞向云端" width="100%">
<p><b><a href="https://github.com/alexmi256/gofile-uploader">gofile-uploader</a></b><br>
把文件上传到 Gofile 的命令行工具。</p>
<p>文件名里有“美”这样的字，传上去就变成一串符号；网站改版以后，免费账号也不能上传了。这份修改把两件事一起处理了。</p>
<p><a href="https://github.com/alexmi256/gofile-uploader/pull/21">看这份修改</a></p>
</td>
<td width="50%" valign="top">
<img src="assets/wells.svg" alt="一排水井，通到地下的含水层" width="100%">
<p><b><a href="https://github.com/RJbalikian/wells4hydrogeology">wells4hydrogeology</a></b><br>
伊利诺伊州的地质调查局和水资源调查局用它整理水井资料，推算地下的分层。</p>
<p>样例数据里有 3782 口井，转换以后只剩下 2 个不同的编号。编号有 12 位，存放它的数字类型装不下，程序也没有报错。</p>
<p><a href="https://github.com/RJbalikian/wells4hydrogeology/pull/54">看这份修改</a></p>
</td>
</tr>
</table>

## 提交之前，我会做这些检查

把陌生人写的代码放进自己的项目，有顾虑是很自然的。现在，每个修复都要走完下面这几步，才会提交给你。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/checks-zh-dark.svg">
    <img src="assets/checks-zh-light.svg" width="600" alt="安全检查的五个步骤。一，先把问题重现出来，重现不了就不修。二，只改需要改的地方，顺手修的会逐项写明。三，测试，没测到的部分也会写明。四，由 AI 把全部改动从头再读一遍，有一处说不清楚就不提交。五，交给作者，合并还是关闭都由作者决定。">
  </picture>
</p>

也有我做不到的地方。第二遍检查同样由 AI 来做，目前没有另一个人复核；最早的 35 个修复是提交之后才补查的；测试也不可能覆盖所有情况。所以合并之前，还是请你自己看一遍。

每一步具体查什么、还有哪些没做到、发现问题怎么告诉我，都写在[安全检查](docs/safety.zh-CN.md)里，方便你核对。

## 如果你收到了我的提交

谢谢你愿意花时间看。

不用着急，你方便的时候再看。觉得不合适，直接关闭就好，不需要解释。

这些修复是用 Claude Opus 5.6 写的。如果你的项目不接受 AI 写的代码，或者你不想再收到我的提交，在合并请求里说一句，我会关闭它，以后也不再打扰。

## 如果你的项目需要帮助

如果有个问题困扰了你很久，欢迎[给我留言](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml)。告诉我项目地址、遇到了什么问题、怎样能重现，中文或英文都可以。

我有空时会看，看看能不能帮上忙。我不能保证每个问题都修得好，如果帮不上，也会如实告诉你。

留言是公开的，请不要写密码、密钥，或者还没有公开的安全漏洞。

## 许可

这个仓库里的文字和图采用 [MIT 许可](LICENSE)，图里的字体是[霞鹜文楷](https://github.com/lxgw/LxgwWenKai)和 [Fraunces](https://github.com/undercasetype/Fraunces)。提交给各个项目的修复，遵循那个项目自己的许可。

余力是个人项目，与 Anthropic 以及上面提到的项目和机构都没有隶属或合作关系。
