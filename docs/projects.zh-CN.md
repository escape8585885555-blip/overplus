# 项目清单

[English](projects.md) · [怎么找到这些项目](finding.zh-CN.md) · [回到首页](../README.zh-CN.md)

<p><img src="../assets/board.svg" width="100%" alt="村口的公告板上钉着一张张纸条，提灯的人站在旁边看"></p>

这是我手边的单子：哪些已经提交了，哪些还没动手，哪些缺条件做不了，哪些看过以后放下了。写在这里，后来的人就不用从头再查一遍。

下面写的是截至 2027 年 1 月 1 日 的情况，来自公开的 issue、代码和我自己的测试。除了已经提交的，其他项目的作者我都还没有联系过。如果这里有你的项目，你不想被列出来，[跟我说一声](https://github.com/escape8585885555-blip/overplus/issues/new?title=%E8%AF%B7%E4%BB%8E%E6%B8%85%E5%8D%95%E9%87%8C%E6%8B%BF%E6%8E%89%E8%BF%99%E4%B8%AA%E9%A1%B9%E7%9B%AE%EF%BC%9A)，我会拿掉。

[已经提交的](#已经提交的) · [还没动手的](#还没动手的) · [缺条件的](#缺条件的) · [看过以后放下的](#看过以后放下的)

## 已经提交的

69 个项目，108 份合并请求，其中 16 份已经被作者合并。每个项目的故事在[修复记录](../FIXES.zh-CN.md)里。

<details>
<summary><b>展开 69 个项目</b></summary>
<br>

| 项目 | 原来的问题 |
| --- | --- |
| [FROG](https://github.com/ImperialCollegeLondon/FROG) | 测量脚本停在“移动中” [#739](https://github.com/ImperialCollegeLondon/FROG/issues/739)<br><sub>合并请求 [#998](https://github.com/ImperialCollegeLondon/FROG/pull/998) · [#999](https://github.com/ImperialCollegeLondon/FROG/pull/999) · [#1000](https://github.com/ImperialCollegeLondon/FROG/pull/1000)</sub> |
| [wells4hydrogeology](https://github.com/RJbalikian/wells4hydrogeology) | 转换数据类型时好时坏 [#37](https://github.com/RJbalikian/wells4hydrogeology/issues/37)<br><sub>合并请求 [#54](https://github.com/RJbalikian/wells4hydrogeology/pull/54) · [#55](https://github.com/RJbalikian/wells4hydrogeology/pull/55)</sub> |
| [vscode-igorpro](https://github.com/fujidana/vscode-igorpro) | 函数参数分成几行写，扩展认不出来 [#64](https://github.com/fujidana/vscode-igorpro/issues/64)<br><sub>合并请求 [#93](https://github.com/fujidana/vscode-igorpro/pull/93)</sub> |
| [libtmpl](https://github.com/ryanmaguire/libtmpl) | 反正切函数在 ARM 机器上不够精确 [#30](https://github.com/ryanmaguire/libtmpl/issues/30)<br><sub>合并请求 [#42](https://github.com/ryanmaguire/libtmpl/pull/42) · [#43](https://github.com/ryanmaguire/libtmpl/pull/43) · [#44](https://github.com/ryanmaguire/libtmpl/pull/44) · [#45](https://github.com/ryanmaguire/libtmpl/pull/45) · [#46](https://github.com/ryanmaguire/libtmpl/pull/46)</sub> |
| [rswap](https://github.com/moritzshore/rswap) | 主文件名里有下划线时，模型跑不起来 [#44](https://github.com/moritzshore/rswap/issues/44)<br><sub>合并请求 [#56](https://github.com/moritzshore/rswap/pull/56)</sub> |
| [DonnerstagBot](https://github.com/Diamomond/DonnerstagBot) | 机器人每天要重启才知道今天星期几 [#1](https://github.com/Diamomond/DonnerstagBot/issues/1)<br><sub>合并请求 [#2](https://github.com/Diamomond/DonnerstagBot/pull/2)</sub> |
| [GreekBot](https://github.com/guard3/GreekBot) | 用 GCC 编译不过 [#2](https://github.com/guard3/GreekBot/issues/2)<br><sub>合并请求 [#12](https://github.com/guard3/GreekBot/pull/12) · [#13](https://github.com/guard3/GreekBot/pull/13) · [#14](https://github.com/guard3/GreekBot/pull/14) · [#15](https://github.com/guard3/GreekBot/pull/15)</sub> |
| [transport-tracker](https://github.com/georgejkaye/transport-tracker) | 后台偶尔卡住，好像是数据库连接断了 [#310](https://github.com/georgejkaye/transport-tracker/issues/310)<br><sub>合并请求 [#371](https://github.com/georgejkaye/transport-tracker/pull/371) · [#372](https://github.com/georgejkaye/transport-tracker/pull/372)</sub> |
| [gofile-uploader](https://github.com/alexmi256/gofile-uploader) | 中文、日文文件名传上去变成一串符号 [#17](https://github.com/alexmi256/gofile-uploader/issues/17)<br><sub>合并请求 [#21](https://github.com/alexmi256/gofile-uploader/pull/21)</sub> |
| [homelab](https://github.com/dezeroku/homelab) | 第一次运行会跳过硬盘设置 [#61](https://github.com/dezeroku/homelab/issues/61)<br><sub>合并请求 [#62](https://github.com/dezeroku/homelab/pull/62)</sub> |
| [bangumi-eprt](https://github.com/umajho/bangumi-eprt) | 日志写进文件有延迟 [代码注释](https://github.com/umajho/bangumi-eprt/blob/4d20dd76bf8fbfad348583444f1d89bdf1576ec1/app/main.ts#L39-L42)<br><sub>合并请求 [#22](https://github.com/umajho/bangumi-eprt/pull/22)</sub> |
| [novel-look-ts](https://github.com/ytx222/novel-look-ts) | 有一处类型推断不出来，暂时写成了 <code>never</code> [代码注释](https://github.com/ytx222/novel-look-ts/blob/914800310c1362c8e548e8f206ade5021ba96a0f/src/webView.ts#L333)<br><sub>合并请求 [#3](https://github.com/ytx222/novel-look-ts/pull/3)（已合并） · [#4](https://github.com/ytx222/novel-look-ts/pull/4)</sub> |
| [omUlette](https://github.com/lifelandman/omUlette) | 有些动画没有导出 [#6](https://github.com/lifelandman/omUlette/issues/6)<br><sub>合并请求 [#7](https://github.com/lifelandman/omUlette/pull/7)</sub> |
| [trains_tweaks](https://github.com/Partonetrain/trains_tweaks) | 清除生物的命令清不干净 [#6](https://github.com/Partonetrain/trains_tweaks/issues/6)<br><sub>合并请求 [#14](https://github.com/Partonetrain/trains_tweaks/pull/14)</sub> |
| [getActualClientRect](https://github.com/serranocirrus/getActualClientRect) | 页面滚到底部时，算出的位置有偏差 [#6](https://github.com/serranocirrus/getActualClientRect/issues/6)<br><sub>合并请求 [#10](https://github.com/serranocirrus/getActualClientRect/pull/10)</sub> |
| [arrowpack](https://github.com/redstarbird/arrowpack) | 输出目录不存在时崩溃 [#117](https://github.com/redstarbird/arrowpack/issues/117)<br><sub>合并请求 [#161](https://github.com/redstarbird/arrowpack/pull/161)</sub> |
| [LotusRpc](https://github.com/tzijnge/LotusRpc) | 参数和函数同名时，生成的代码编译不过 [#310](https://github.com/tzijnge/LotusRpc/issues/310)<br><sub>合并请求 [#328](https://github.com/tzijnge/LotusRpc/pull/328) · [#332](https://github.com/tzijnge/LotusRpc/pull/332) · [#333](https://github.com/tzijnge/LotusRpc/pull/333) · [#334](https://github.com/tzijnge/LotusRpc/pull/334)（已合并）</sub> |
| [docker-image-cleaner](https://github.com/jupyterhub/docker-image-cleaner) | 算出的目录大小偏大 [#123](https://github.com/jupyterhub/docker-image-cleaner/issues/123)<br><sub>合并请求 [#193](https://github.com/jupyterhub/docker-image-cleaner/pull/193) · [#194](https://github.com/jupyterhub/docker-image-cleaner/pull/194)</sub> |
| [jparse](https://github.com/xexyl/jparse) | 遇到不合法的 UTF-8 时没有报错 [#31](https://github.com/xexyl/jparse/issues/31)<br><sub>合并请求 [#80](https://github.com/xexyl/jparse/pull/80)（已合并） · [#81](https://github.com/xexyl/jparse/pull/81)（已合并） · [#82](https://github.com/xexyl/jparse/pull/82)（已合并） · [#83](https://github.com/xexyl/jparse/pull/83) · [#84](https://github.com/xexyl/jparse/pull/84) · [#85](https://github.com/xexyl/jparse/pull/85) · [#86](https://github.com/xexyl/jparse/pull/86)</sub> |
| [rstcheck-core](https://github.com/rstcheck/rstcheck-core) | 用到了的链接目标被误报为没用到 [#4](https://github.com/rstcheck/rstcheck-core/issues/4)<br><sub>合并请求 [#127](https://github.com/rstcheck/rstcheck-core/pull/127) · [#128](https://github.com/rstcheck/rstcheck-core/pull/128)</sub> |
| [whitespace-format](https://github.com/DavidPal/whitespace-format) | Windows 上排除规则不起作用 [#74](https://github.com/DavidPal/whitespace-format/issues/74)<br><sub>合并请求 [#75](https://github.com/DavidPal/whitespace-format/pull/75)（已合并） · [#76](https://github.com/DavidPal/whitespace-format/pull/76)（作者用自己的办法修好了） · [#86](https://github.com/DavidPal/whitespace-format/pull/86)（已合并）</sub> |
| [lzip-go](https://github.com/sorairolake/lzip-go) | 压缩空文件会得到损坏的文件，读代码时发现的<br><sub>合并请求 [#180](https://github.com/sorairolake/lzip-go/pull/180) · [#181](https://github.com/sorairolake/lzip-go/pull/181) · [#182](https://github.com/sorairolake/lzip-go/pull/182) · [#183](https://github.com/sorairolake/lzip-go/pull/183)</sub> |
| [zserio-cpp17](https://github.com/ndsev/zserio-cpp17) | 日志里有方括号时，检查会漏掉警告 [#109](https://github.com/ndsev/zserio-cpp17/issues/109)<br><sub>合并请求 [#157](https://github.com/ndsev/zserio-cpp17/pull/157) · [#158](https://github.com/ndsev/zserio-cpp17/pull/158)</sub> |
| [log4js-appender-cloudwatch](https://github.com/xseman/log4js-appender-cloudwatch) | 连不上 CloudWatch 时整个程序退出 [#11](https://github.com/xseman/log4js-appender-cloudwatch/issues/11)<br><sub>合并请求 [#29](https://github.com/xseman/log4js-appender-cloudwatch/pull/29)（已合并）</sub> |
| [utilities](https://github.com/rlwhitcomb/utilities) | <code>max</code>、<code>min</code> 的第一个参数被多算一次 [#648](https://github.com/rlwhitcomb/utilities/issues/648)<br><sub>合并请求 [#862](https://github.com/rlwhitcomb/utilities/pull/862)（已合并）</sub> |
| [qt-ts-tools](https://github.com/mrtryhard/qt-ts-tools) | 排序后行号对不上 [#340](https://github.com/mrtryhard/qt-ts-tools/issues/340)<br><sub>合并请求 [#366](https://github.com/mrtryhard/qt-ts-tools/pull/366)</sub> |
| [TypedDataHandler](https://github.com/MichaelGoodeaux/TypedDataHandler) | 日期总是差一天 [#9](https://github.com/MichaelGoodeaux/TypedDataHandler/issues/9)<br><sub>合并请求 [#36](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36) · [#37](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/37)</sub> |
| [prettierd](https://github.com/hyrious/prettierd) | 启动后连不上自己的后台程序 [#3](https://github.com/hyrious/prettierd/issues/3)<br><sub>合并请求 [#5](https://github.com/hyrious/prettierd/pull/5)（已合并） · [#6](https://github.com/hyrious/prettierd/pull/6)（已合并）</sub> |
| [config_wrangler](https://github.com/arcann/config_wrangler) | 几个配置来源里有一个读不出来，其他的也不读了 [#1](https://github.com/arcann/config_wrangler/issues/1)<br><sub>合并请求 [#8](https://github.com/arcann/config_wrangler/pull/8)</sub> |
| [black-holes.org](https://github.com/sxs-collaboration/www_black-holes_org) | 在手机上看 2013 年的一课相对论，动画有一截看不到<br><sub>合并请求 [#565](https://github.com/sxs-collaboration/www_black-holes_org/pull/565)</sub> |
| [ITH2Ome](https://github.com/Tai-Zhou/ITH2Ome) | 连点两次“加载更多”，会少一篇新闻，多一个按钮<br><sub>合并请求 [#13](https://github.com/Tai-Zhou/ITH2Ome/pull/13)（已合并）</sub> |
| [valkyrie-themes](https://github.com/R-a-dio/valkyrie-themes) | 员工页的 DJ 照片一排四张时，后两张会偏高<br><sub>合并请求 [#28](https://github.com/R-a-dio/valkyrie-themes/pull/28)</sub> |
| [celestine](https://github.com/cyanochroite/celestine) | 换行的设置和文件对不上，自带的四个测试在部分 Python 版本上跑不起来<br><sub>合并请求 [#25](https://github.com/cyanochroite/celestine/pull/25) · [#26](https://github.com/cyanochroite/celestine/pull/26)</sub> |
| [NUAA_ClassSchedule](https://github.com/miaotony/NUAA_ClassSchedule) | 连着上三节的课，导进日历会变成两条 [#11](https://github.com/miaotony/NUAA_ClassSchedule/issues/11)<br><sub>合并请求 [#49](https://github.com/miaotony/NUAA_ClassSchedule/pull/49)</sub> |
| [otter-web](https://github.com/astro-otter/otter-web) | 手机上看不到导航，提交论文的表单比屏幕宽 [#17](https://github.com/astro-otter/otter-web/issues/17)<br><sub>合并请求 [#56](https://github.com/astro-otter/otter-web/pull/56)</sub> |
| [board-score-hub](https://github.com/cophilot/board-score-hub) | 打印出来的日期不对，最后一格分数是空的 [#28](https://github.com/cophilot/board-score-hub/issues/28)<br><sub>合并请求 [#89](https://github.com/cophilot/board-score-hub/pull/89)</sub> |
| [cTune](https://github.com/An7ar35/ctune) | 界面只有英文，作者想加上切换语言 [#35](https://github.com/An7ar35/ctune/issues/35)<br><sub>合并请求 [#41](https://github.com/An7ar35/ctune/pull/41)</sub> |
| [nisardev](https://github.com/fastice/nisardev) | 去掉一部分 GPS 测点后，其余测点的误差标准对不上。读代码时发现的<br><sub>合并请求 [#3](https://github.com/fastice/nisardev/pull/3) · [#4](https://github.com/fastice/nisardev/pull/4)</sub> |
| [syno-photo-frame](https://github.com/Caleb9/syno-photo-frame) | 相册里的视频只显示一张封面，作者想等懂的人来加上播放 [#15](https://github.com/Caleb9/syno-photo-frame/issues/15)<br><sub>合并请求 [#44](https://github.com/Caleb9/syno-photo-frame/pull/44)</sub> |
| [t10-novel-reader](https://github.com/123wzx515/t10-novel-reader) | 读长篇小说时，调一次字号要等好几秒 [#5](https://github.com/123wzx515/t10-novel-reader/issues/5)<br><sub>合并请求 [#16](https://github.com/123wzx515/t10-novel-reader/pull/16)（已合并）</sub> |
| [bilichat-request](https://github.com/Well2333/bilichat-request) | 动态截图的字体设置不起作用 [#46](https://github.com/Well2333/bilichat-request/issues/46)<br><sub>合并请求 [#58](https://github.com/Well2333/bilichat-request/pull/58)</sub> |
| [FlashDB](https://github.com/armink/FlashDB) | 写满以后再打开“覆盖旧记录”，还是写不进去 [#451](https://github.com/armink/FlashDB/issues/451)<br><sub>合并请求 [#462](https://github.com/armink/FlashDB/pull/462)</sub> |
| [版匠 Banjiang](https://github.com/13111655587xl-jpg/banjiang) | 同色的图案叠在一起，去重时会擦出缺口，还有两处检查结果不准 [#1](https://github.com/13111655587xl-jpg/banjiang/issues/1) [#2](https://github.com/13111655587xl-jpg/banjiang/issues/2) [#3](https://github.com/13111655587xl-jpg/banjiang/issues/3)<br><sub>合并请求 [#5](https://github.com/13111655587xl-jpg/banjiang/pull/5)（已合并） · [#6](https://github.com/13111655587xl-jpg/banjiang/pull/6)（已合并）</sub> |
| [yolo-fast-label](https://github.com/cocoany/yolo-fast-label) | 不在 Windows 上时，选文件夹的窗口可能打不开 [#5](https://github.com/cocoany/yolo-fast-label/issues/5)<br><sub>合并请求 [#6](https://github.com/cocoany/yolo-fast-label/pull/6)</sub> |
| [datatypes](https://github.com/Jaymon/datatypes) | 让命令的结果直接显示在屏幕上时崩溃 [#73](https://github.com/Jaymon/datatypes/issues/73)，在 Python 3.13 上无法导入<br><sub>合并请求 [#151](https://github.com/Jaymon/datatypes/pull/151) · [#152](https://github.com/Jaymon/datatypes/pull/152)</sub> |
| [VividMark](https://github.com/scottli139/vividmark) | 缺一套打开、修改、保存的完整测试 [#3](https://github.com/scottli139/vividmark/issues/3)<br><sub>合并请求 [#15](https://github.com/scottli139/vividmark/pull/15)</sub> |
| [矩媒 MatrixMedia](https://github.com/hanliang97/MatrixMedia) | 发布记录里混进一行坏的，整个查询都会停下<br><sub>合并请求 [#237](https://github.com/hanliang97/MatrixMedia/pull/237)</sub> |
| [Locus Earth](https://github.com/ZhuNemo/locus-earth) | 手机上一直缩小，地球会从画面里消失 [#1](https://github.com/ZhuNemo/locus-earth/issues/1)<br><sub>合并请求 [#8](https://github.com/ZhuNemo/locus-earth/pull/8)</sub> |
| [OMS Platform](https://github.com/rickyxu83/OMS-Platform) | 填单时看一眼预览，回来以后没保存的内容就没了 [#128](https://github.com/rickyxu83/OMS-Platform/issues/128)<br><sub>合并请求 [#312](https://github.com/rickyxu83/OMS-Platform/pull/312)</sub> |
| [zot-tool](https://github.com/zzeitt/zot-tool) | 上传论文时，旁边的同名压缩包会被覆盖或删掉。试另一个问题时碰见的 [#11](https://github.com/zzeitt/zot-tool/issues/11)<br><sub>合并请求 [#42](https://github.com/zzeitt/zot-tool/pull/42)</sub> |
| [Chatuino](https://github.com/julez-dev/chatuino) | 一行字里放进 Sixel 图片以后，排不整齐 [#84](https://github.com/julez-dev/chatuino/issues/84)<br><sub>合并请求 [#137](https://github.com/julez-dev/chatuino/pull/137)</sub> |
| [Scintillua](https://github.com/orbitalquark/scintillua) | 缩进的代码被认成列表，套着的反引号会让颜色乱掉 [#93](https://github.com/orbitalquark/scintillua/issues/93) [#222](https://github.com/orbitalquark/scintillua/issues/222)<br><sub>合并请求 [#227](https://github.com/orbitalquark/scintillua/pull/227) · [#228](https://github.com/orbitalquark/scintillua/pull/228)</sub> |
| [typst-wordometer](https://github.com/Jollywatt/typst-wordometer) | 显示出来的词数变了，数出来的却没有变 [#2](https://github.com/Jollywatt/typst-wordometer/issues/2)<br><sub>合并请求 [#22](https://github.com/Jollywatt/typst-wordometer/pull/22)</sub> |
| [EPUB Master](https://github.com/virdemon/epub-master) | 删掉重复图片后，给读屏软件的图片说明被改成了编号。试用时碰见的<br><sub>合并请求 [#1](https://github.com/virdemon/epub-master/pull/1)</sub> |
| [ftExtra](https://github.com/atusy/ftExtra) | 文献按先后编号时，表格里的编号和正文对不上 [#40](https://github.com/atusy/ftExtra/issues/40)<br><sub>合并请求 [#122](https://github.com/atusy/ftExtra/pull/122)</sub> |
| [Keyb](https://github.com/ZevEisenberg/Keyb) | 新的编号要到下一次才用得上 [#22](https://github.com/ZevEisenberg/Keyb/issues/22)<br><sub>合并请求 [#62](https://github.com/ZevEisenberg/Keyb/pull/62)</sub> |
| [迷宫勇者](https://github.com/Yj1024-dot/-) | 希望有人指出代码里的错误。拿到钥匙再回到出口，门不见了；踩到陷阱，血量直接变成了伤害的数字<br><sub>合并请求 [#2](https://github.com/Yj1024-dot/-/pull/2)</sub> |
| [PonieScript](https://github.com/HoneyPony/poniescript) | 变量要用到后面一个类里的值时，推断不出类型 [#61](https://github.com/HoneyPony/poniescript/issues/61)<br><sub>合并请求 [#73](https://github.com/HoneyPony/poniescript/pull/73)</sub> |
| [posh](https://github.com/leod/posh) | 把一组数据放进另一组，就编译不过 [#195](https://github.com/leod/posh/issues/195)<br><sub>合并请求 [#205](https://github.com/leod/posh/pull/205)</sub> |
| [AMRVW.jl](https://github.com/jverzani/AMRVW.jl) | 换成精度更高的数以后，算出来的根是错的 [#7](https://github.com/jverzani/AMRVW.jl/issues/7)<br><sub>合并请求 [#39](https://github.com/jverzani/AMRVW.jl/pull/39)（已合并）</sub> |
| [screenshoter](https://github.com/mingalevme/screenshoter) | README 里说，跑得久了内存就稳不住。找到了一处没有关掉的浏览器空间<br><sub>合并请求 [#59](https://github.com/mingalevme/screenshoter/pull/59)</sub> |
| [Mutaml](https://github.com/jmid/mutaml) | 和 Dune 一起用时，再构建一次，改动的记录就没了 [#16](https://github.com/jmid/mutaml/issues/16)<br><sub>合并请求 [#55](https://github.com/jmid/mutaml/pull/55)</sub> |
| [QQBot 启动管理器](https://github.com/shuixuanle/QQBotLauncher) | 配置文件没读出来时再保存，示例会盖掉原来的机器人列表。试用时碰见的<br><sub>合并请求 [#1](https://github.com/shuixuanle/QQBotLauncher/pull/1) · [#2](https://github.com/shuixuanle/QQBotLauncher/pull/2) · [#3](https://github.com/shuixuanle/QQBotLauncher/pull/3)</sub> |
| [pycaputo](https://github.com/alexfikl/pycaputo) | 计算时每一步走得比要求的大。读代码时发现的<br><sub>合并请求 [#110](https://github.com/alexfikl/pycaputo/pull/110) · [#111](https://github.com/alexfikl/pycaputo/pull/111)</sub> |
| [LyricEcho](https://github.com/tianyahechu77/lyric-echo) | README 里说，一个人改太慢，欢迎一起完善。改着一首歌，写进了正在放的另一首<br><sub>合并请求 [#1](https://github.com/tianyahechu77/lyric-echo/pull/1)</sub> |
| [焚诀](https://github.com/DuangzZZ/FenJue) | README 里说，希望有人帮忙完善。还没有视频的动作空着一大块，提示没有显示<br><sub>合并请求 [#1](https://github.com/DuangzZZ/FenJue/pull/1)</sub> |
| [FFmpegLiteGUI](https://github.com/kli2013/FFmpegLiteGUI) | 小视频放慢到和大视频一样长时，最后有一两帧是黑的 [更新记录](https://github.com/kli2013/FFmpegLiteGUI#readme)<br><sub>合并请求 [#2](https://github.com/kli2013/FFmpegLiteGUI/pull/2)</sub> |
| [CLU](https://github.com/fish2000/CLU) | 在 Windows 上用不了，这次先修了查文件夹位置的一处 [#3](https://github.com/fish2000/CLU/issues/3)<br><sub>合并请求 [#30](https://github.com/fish2000/CLU/pull/30)</sub> |
| [lunar-python](https://github.com/6tail/lunar-python) | 希望能把算初一的参数修正得更准 [#35](https://github.com/6tail/lunar-python/pull/35)<br><sub>合并请求 [#47](https://github.com/6tail/lunar-python/pull/47)</sub> |

有些问题是测试时碰见的，有些是作者回信时提到的。一份合并请求有时会一起改几处，这里只算一份。

</details>

## 还没动手的

这几个看起来能在我这边验证。列在这里不等于一定会修，轮到哪个，还是先重现，重现不出来就放下。

| 项目 | 问题和进度 |
| --- | --- |
| [tm_data_types](https://github.com/tektronix/tm_data_types)<br><sub>读写测试仪器数据的 Python 库</sub> | 同时写多个文件时，最后一个没有生成 [#23](https://github.com/tektronix/tm_data_types/issues/23)<br><sub>还没有试</sub> |

## 缺条件的

<picture>
  <source media="(max-width: 767px)" srcset="../assets/shelf.svg" width="700">
  <source media="(max-width: 1200px)" srcset="../assets/shelf.svg" width="270">
  <img align="right" width="380" src="../assets/shelf.svg" alt="架子上放着开发板、显卡、旧电脑和一个玩偶，还有一个写着问号的箱子">
</picture>

这些问题要有特定的设备、软件或者数据才能验证，我用来测试的环境里没有，就停在了这里。

如果你手边正好有，又愿意试一试，可以把看到的现象写在那个 issue 里，作者能直接看到。也可以[告诉我](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml)。<br clear="all">

| 需要什么 | 项目和问题 |
| --- | --- |
| Arduino 开发板 | [morseR24](https://github.com/topquark22/morseR24) [#34](https://github.com/topquark22/morseR24/issues/34)<br>全新的存储芯片第一次运行后，有几个地址被改写 |
| NetBSD 系统 | [pkgchkxx](https://github.com/depressed-pho/pkgchkxx) [#14](https://github.com/depressed-pho/pkgchkxx/issues/14)<br>更新软件包时中途退出 |
| NVIDIA 显卡 | [nvcuda](https://github.com/SveSop/nvcuda) [#18](https://github.com/SveSop/nvcuda/issues/18)<br>支持 Wine 11 共享显卡资源的新方式 |
| Fiji（图像分析软件）的图形界面 | [FRETENATOR2](https://github.com/JimageJ/FRETENATOR2) [#1](https://github.com/JimageJ/FRETENATOR2/issues/1)<br>批处理脚本只有在脚本编辑器里才能运行 |
| Windows | [Exodus.jl](https://github.com/cmhamel/Exodus.jl) [#125](https://github.com/cmhamel/Exodus.jl/issues/125)<br>拆分网格会失败，没有提示 |
| 真实玩偶里的数据 | [Runes](https://github.com/NefariousTechSupport/Runes) [#34](https://github.com/NefariousTechSupport/Runes/issues/34)<br>有些玩偶的数据没有坏，却被提示已损坏 |
| 会出现这个现象的 Live2D 模型 | [wp-live2d](https://github.com/jiangweifang/wp-live2d) [#19](https://github.com/jiangweifang/wp-live2d/issues/19)<br>没有配合骨骼动作时，人物的手臂显得僵硬 |
| SAS 软件 | [sas-rtf-toolkit](https://github.com/wtwang1998/sas-rtf-toolkit) [代码注释](https://github.com/wtwang1998/sas-rtf-toolkit/blob/b36319fb260600f60e2adbb2786cbc624338344f/src/utf8/read_rtf.sas#L427)<br>解析 UTF-8 字符时，长度偶尔不对 |

## 看过以后放下的

| 项目 | 为什么放下 |
| --- | --- |
| [md4k](https://github.com/jsaelhof/md4k) [#148](https://github.com/jsaelhof/md4k/issues/148) | issue 里说的那段代码，现在的版本里已经没有了 |
| [PMMoTo](https://github.com/tmweigand/PMMoTo) [#78](https://github.com/tmweigand/PMMoTo/issues/78) | 用现在的版本重现不出来 |
| [wotplot](https://github.com/fedarko/wotplot) [#22](https://github.com/fedarko/wotplot/issues/22) | 重现不出来 |
| [wotplot](https://github.com/fedarko/wotplot) [#26](https://github.com/fedarko/wotplot/issues/26) | 看起来来自它用到的 matplotlib，作者已经附上了那边的 issue |
| [bma](https://github.com/bornhack/bma) [#166](https://github.com/bornhack/bma/issues/166) | 现在的代码看起来已经处理好了 |
| [z2kplus](https://github.com/kosak/z2kplus) [#54](https://github.com/kosak/z2kplus/issues/54) | 搜索的正确结果应该是什么，要由作者来定 |
| [flowy](https://github.com/flowy-code/flowy) [#15](https://github.com/flowy-code/flowy/issues/15) | 可能是设计上的选择，要由作者来定 |
| [stage-left](https://github.com/chris48s/stage-left) [#155](https://github.com/chris48s/stage-left/issues/155) | 报告的人已经写明了改法 |
| [lunar-python](https://github.com/6tail/lunar-python) [#17](https://github.com/6tail/lunar-python/issues/17) | 我交过[一份修改](https://github.com/6tail/lunar-python/pull/44)，又自己撤回了。2057 年那个初一落在半夜零点前后几十秒，天文台也写明历表上的这一天可能差一天，不能说是程序算错了。同样的改法，作者之前就[讨论过](https://github.com/6tail/lunar-python/pull/35)，是我提交前漏看了。后来照作者的想法另做了一份，见 [#47](https://github.com/6tail/lunar-python/pull/47) |

还有几个项目的作者已经在用 AI 工具了，我就没有往下看，把时间先留给别的项目。

---

这张单子会跟着修复记录一起更新。如果你也想找找看，方法写在[怎么找到这些项目](finding.zh-CN.md)里。
