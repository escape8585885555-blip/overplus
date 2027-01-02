# The project list

[中文](projects.zh-CN.md) · [How I find these projects](finding.md) · [Back to the front page](../README.md)

<p><img src="../assets/board.svg" width="100%" alt="A notice board at the edge of a village with notes pinned to it, and someone with a lantern reading them"></p>

This is the list I work from: what has been sent, what I have not started, what I cannot test, and what I looked at and left. It is here so that the next person does not have to start from nothing.

Everything below is as of January 1, 2027, and comes from public issues, public code and my own tests. Apart from the projects I have sent fixes to, I have not contacted any of the authors. If your project is here and you would rather it was not, [let me know](https://github.com/escape8585885555-blip/overplus/issues/new?title=Please+take+this+project+off+the+list%3A+) and I will take it off.

[Sent](#sent) · [Not started](#not-started) · [Things I cannot test](#things-i-cannot-test) · [Looked at and left](#looked-at-and-left)

## Sent

108 pull requests in 69 projects, 16 merged so far. The story of each project is in [Fixes so far](../FIXES.md).

<details>
<summary><b>Show the 69 projects</b></summary>
<br>

| Project | The problem |
| --- | --- |
| [FROG](https://github.com/ImperialCollegeLondon/FROG) | Measure scripts stop at the moving step [#739](https://github.com/ImperialCollegeLondon/FROG/issues/739)<br><sub>Pull requests [#998](https://github.com/ImperialCollegeLondon/FROG/pull/998) · [#999](https://github.com/ImperialCollegeLondon/FROG/pull/999) · [#1000](https://github.com/ImperialCollegeLondon/FROG/pull/1000)</sub> |
| [wells4hydrogeology](https://github.com/RJbalikian/wells4hydrogeology) | Converting data types works only some of the time [#37](https://github.com/RJbalikian/wells4hydrogeology/issues/37)<br><sub>Pull requests [#54](https://github.com/RJbalikian/wells4hydrogeology/pull/54) · [#55](https://github.com/RJbalikian/wells4hydrogeology/pull/55)</sub> |
| [vscode-igorpro](https://github.com/fujidana/vscode-igorpro) | Function parameters spread over several lines are not recognized [#64](https://github.com/fujidana/vscode-igorpro/issues/64)<br><sub>Pull request [#93](https://github.com/fujidana/vscode-igorpro/pull/93)</sub> |
| [libtmpl](https://github.com/ryanmaguire/libtmpl) | The arctangent function is less accurate on ARM [#30](https://github.com/ryanmaguire/libtmpl/issues/30)<br><sub>Pull requests [#42](https://github.com/ryanmaguire/libtmpl/pull/42) · [#43](https://github.com/ryanmaguire/libtmpl/pull/43) · [#44](https://github.com/ryanmaguire/libtmpl/pull/44) · [#45](https://github.com/ryanmaguire/libtmpl/pull/45) · [#46](https://github.com/ryanmaguire/libtmpl/pull/46)</sub> |
| [rswap](https://github.com/moritzshore/rswap) | The model does not run when the main file name has an underscore [#44](https://github.com/moritzshore/rswap/issues/44)<br><sub>Pull request [#56](https://github.com/moritzshore/rswap/pull/56)</sub> |
| [DonnerstagBot](https://github.com/Diamomond/DonnerstagBot) | The bot has to be restarted every day to know what day it is [#1](https://github.com/Diamomond/DonnerstagBot/issues/1)<br><sub>Pull request [#2](https://github.com/Diamomond/DonnerstagBot/pull/2)</sub> |
| [GreekBot](https://github.com/guard3/GreekBot) | Does not compile with GCC [#2](https://github.com/guard3/GreekBot/issues/2)<br><sub>Pull requests [#12](https://github.com/guard3/GreekBot/pull/12) · [#13](https://github.com/guard3/GreekBot/pull/13) · [#14](https://github.com/guard3/GreekBot/pull/14) · [#15](https://github.com/guard3/GreekBot/pull/15)</sub> |
| [transport-tracker](https://github.com/georgejkaye/transport-tracker) | The backend sometimes hangs, probably after losing its database connection [#310](https://github.com/georgejkaye/transport-tracker/issues/310)<br><sub>Pull requests [#371](https://github.com/georgejkaye/transport-tracker/pull/371) · [#372](https://github.com/georgejkaye/transport-tracker/pull/372)</sub> |
| [gofile-uploader](https://github.com/alexmi256/gofile-uploader) | Chinese and Japanese file names turn into symbols when uploaded [#17](https://github.com/alexmi256/gofile-uploader/issues/17)<br><sub>Pull request [#21](https://github.com/alexmi256/gofile-uploader/pull/21)</sub> |
| [homelab](https://github.com/dezeroku/homelab) | Disk setup is skipped on the first run [#61](https://github.com/dezeroku/homelab/issues/61)<br><sub>Pull request [#62](https://github.com/dezeroku/homelab/pull/62)</sub> |
| [bangumi-eprt](https://github.com/umajho/bangumi-eprt) | Log entries reach the file late [code comment](https://github.com/umajho/bangumi-eprt/blob/4d20dd76bf8fbfad348583444f1d89bdf1576ec1/app/main.ts#L39-L42)<br><sub>Pull request [#22](https://github.com/umajho/bangumi-eprt/pull/22)</sub> |
| [novel-look-ts](https://github.com/ytx222/novel-look-ts) | One type cannot be inferred and is set to <code>never</code> for now [code comment](https://github.com/ytx222/novel-look-ts/blob/914800310c1362c8e548e8f206ade5021ba96a0f/src/webView.ts#L333)<br><sub>Pull requests [#3](https://github.com/ytx222/novel-look-ts/pull/3) (merged) · [#4](https://github.com/ytx222/novel-look-ts/pull/4)</sub> |
| [omUlette](https://github.com/lifelandman/omUlette) | Some animations are missing from the export [#6](https://github.com/lifelandman/omUlette/issues/6)<br><sub>Pull request [#7](https://github.com/lifelandman/omUlette/pull/7)</sub> |
| [trains_tweaks](https://github.com/Partonetrain/trains_tweaks) | The command that clears entities leaves some behind [#6](https://github.com/Partonetrain/trains_tweaks/issues/6)<br><sub>Pull request [#14](https://github.com/Partonetrain/trains_tweaks/pull/14)</sub> |
| [getActualClientRect](https://github.com/serranocirrus/getActualClientRect) | Positions are slightly off when the page is scrolled to the bottom [#6](https://github.com/serranocirrus/getActualClientRect/issues/6)<br><sub>Pull request [#10](https://github.com/serranocirrus/getActualClientRect/pull/10)</sub> |
| [arrowpack](https://github.com/redstarbird/arrowpack) | Crashes when the output directory does not exist [#117](https://github.com/redstarbird/arrowpack/issues/117)<br><sub>Pull request [#161](https://github.com/redstarbird/arrowpack/pull/161)</sub> |
| [LotusRpc](https://github.com/tzijnge/LotusRpc) | Generated code does not compile when a parameter has the same name as its function [#310](https://github.com/tzijnge/LotusRpc/issues/310)<br><sub>Pull requests [#328](https://github.com/tzijnge/LotusRpc/pull/328) · [#332](https://github.com/tzijnge/LotusRpc/pull/332) · [#333](https://github.com/tzijnge/LotusRpc/pull/333) · [#334](https://github.com/tzijnge/LotusRpc/pull/334) (merged)</sub> |
| [docker-image-cleaner](https://github.com/jupyterhub/docker-image-cleaner) | Directory sizes come out too large [#123](https://github.com/jupyterhub/docker-image-cleaner/issues/123)<br><sub>Pull requests [#193](https://github.com/jupyterhub/docker-image-cleaner/pull/193) · [#194](https://github.com/jupyterhub/docker-image-cleaner/pull/194)</sub> |
| [jparse](https://github.com/xexyl/jparse) | Invalid UTF-8 is accepted without an error [#31](https://github.com/xexyl/jparse/issues/31)<br><sub>Pull requests [#80](https://github.com/xexyl/jparse/pull/80) (merged) · [#81](https://github.com/xexyl/jparse/pull/81) (merged) · [#82](https://github.com/xexyl/jparse/pull/82) (merged) · [#83](https://github.com/xexyl/jparse/pull/83) · [#84](https://github.com/xexyl/jparse/pull/84) · [#85](https://github.com/xexyl/jparse/pull/85) · [#86](https://github.com/xexyl/jparse/pull/86)</sub> |
| [rstcheck-core](https://github.com/rstcheck/rstcheck-core) | Link targets that are used get reported as unused [#4](https://github.com/rstcheck/rstcheck-core/issues/4)<br><sub>Pull requests [#127](https://github.com/rstcheck/rstcheck-core/pull/127) · [#128](https://github.com/rstcheck/rstcheck-core/pull/128)</sub> |
| [whitespace-format](https://github.com/DavidPal/whitespace-format) | Exclude rules do not work on Windows [#74](https://github.com/DavidPal/whitespace-format/issues/74)<br><sub>Pull requests [#75](https://github.com/DavidPal/whitespace-format/pull/75) (merged) · [#76](https://github.com/DavidPal/whitespace-format/pull/76) (closed, fixed by the author) · [#86](https://github.com/DavidPal/whitespace-format/pull/86) (merged)</sub> |
| [lzip-go](https://github.com/sorairolake/lzip-go) | Compressing an empty file gives a damaged file. Found while reading the code<br><sub>Pull requests [#180](https://github.com/sorairolake/lzip-go/pull/180) · [#181](https://github.com/sorairolake/lzip-go/pull/181) · [#182](https://github.com/sorairolake/lzip-go/pull/182) · [#183](https://github.com/sorairolake/lzip-go/pull/183)</sub> |
| [zserio-cpp17](https://github.com/ndsev/zserio-cpp17) | Warnings are missed when the log contains a square bracket [#109](https://github.com/ndsev/zserio-cpp17/issues/109)<br><sub>Pull requests [#157](https://github.com/ndsev/zserio-cpp17/pull/157) · [#158](https://github.com/ndsev/zserio-cpp17/pull/158)</sub> |
| [log4js-appender-cloudwatch](https://github.com/xseman/log4js-appender-cloudwatch) | The whole program exits when CloudWatch cannot be reached [#11](https://github.com/xseman/log4js-appender-cloudwatch/issues/11)<br><sub>Pull request [#29](https://github.com/xseman/log4js-appender-cloudwatch/pull/29) (merged)</sub> |
| [utilities](https://github.com/rlwhitcomb/utilities) | The first argument of <code>max</code> and <code>min</code> is evaluated twice [#648](https://github.com/rlwhitcomb/utilities/issues/648)<br><sub>Pull request [#862](https://github.com/rlwhitcomb/utilities/pull/862) (merged)</sub> |
| [qt-ts-tools](https://github.com/mrtryhard/qt-ts-tools) | Line numbers no longer match after sorting [#340](https://github.com/mrtryhard/qt-ts-tools/issues/340)<br><sub>Pull request [#366](https://github.com/mrtryhard/qt-ts-tools/pull/366)</sub> |
| [TypedDataHandler](https://github.com/MichaelGoodeaux/TypedDataHandler) | Dates are always one day off [#9](https://github.com/MichaelGoodeaux/TypedDataHandler/issues/9)<br><sub>Pull requests [#36](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36) · [#37](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/37)</sub> |
| [prettierd](https://github.com/hyrious/prettierd) | The plugin cannot connect to its own background process [#3](https://github.com/hyrious/prettierd/issues/3)<br><sub>Pull requests [#5](https://github.com/hyrious/prettierd/pull/5) (merged) · [#6](https://github.com/hyrious/prettierd/pull/6) (merged)</sub> |
| [config_wrangler](https://github.com/arcann/config_wrangler) | If one configuration source fails to load, the others are not used either [#1](https://github.com/arcann/config_wrangler/issues/1)<br><sub>Pull request [#8](https://github.com/arcann/config_wrangler/pull/8)</sub> |
| [black-holes.org](https://github.com/sxs-collaboration/www_black-holes_org) | Part of the animation in a relativity lesson from 2013 cannot be seen on a phone<br><sub>Pull request [#565](https://github.com/sxs-collaboration/www_black-holes_org/pull/565)</sub> |
| [ITH2Ome](https://github.com/Tai-Zhou/ITH2Ome) | Clicking “Load more” twice loses a story and leaves two buttons<br><sub>Pull request [#13](https://github.com/Tai-Zhou/ITH2Ome/pull/13) (merged)</sub> |
| [valkyrie-themes](https://github.com/R-a-dio/valkyrie-themes) | When four DJ photos fit in a row, the last two sit too high<br><sub>Pull request [#28](https://github.com/R-a-dio/valkyrie-themes/pull/28)</sub> |
| [celestine](https://github.com/cyanochroite/celestine) | The line ending settings don’t match the files, and the four tests don’t run on some versions of Python<br><sub>Pull requests [#25](https://github.com/cyanochroite/celestine/pull/25) · [#26](https://github.com/cyanochroite/celestine/pull/26)</sub> |
| [NUAA_ClassSchedule](https://github.com/miaotony/NUAA_ClassSchedule) | Three periods in a row become two calendar events [#11](https://github.com/miaotony/NUAA_ClassSchedule/issues/11)<br><sub>Pull request [#49](https://github.com/miaotony/NUAA_ClassSchedule/pull/49)</sub> |
| [otter-web](https://github.com/astro-otter/otter-web) | On a phone the navigation is cut off and the paper form is wider than the screen [#17](https://github.com/astro-otter/otter-web/issues/17)<br><sub>Pull request [#56](https://github.com/astro-otter/otter-web/pull/56)</sub> |
| [board-score-hub](https://github.com/cophilot/board-score-hub) | Printed score sheets have the wrong date and a blank last score [#28](https://github.com/cophilot/board-score-hub/issues/28)<br><sub>Pull request [#89](https://github.com/cophilot/board-score-hub/pull/89)</sub> |
| [cTune](https://github.com/An7ar35/ctune) | The interface is only in English, and the author would like to add other languages [#35](https://github.com/An7ar35/ctune/issues/35)<br><sub>Pull request [#41](https://github.com/An7ar35/ctune/pull/41)</sub> |
| [nisardev](https://github.com/fastice/nisardev) | When some GPS points are left out, the others are judged by the wrong error limit. Found while reading the code<br><sub>Pull requests [#3](https://github.com/fastice/nisardev/pull/3) · [#4](https://github.com/fastice/nisardev/pull/4)</sub> |
| [syno-photo-frame](https://github.com/Caleb9/syno-photo-frame) | Videos in the album only show a still picture, and the author hoped someone could add playback [#15](https://github.com/Caleb9/syno-photo-frame/issues/15)<br><sub>Pull request [#44](https://github.com/Caleb9/syno-photo-frame/pull/44)</sub> |
| [t10-novel-reader](https://github.com/123wzx515/t10-novel-reader) | In a long novel, changing the font size takes several seconds [#5](https://github.com/123wzx515/t10-novel-reader/issues/5)<br><sub>Pull request [#16](https://github.com/123wzx515/t10-novel-reader/pull/16) (merged)</sub> |
| [bilichat-request](https://github.com/Well2333/bilichat-request) | The font setting for screenshots of posts has no effect [#46](https://github.com/Well2333/bilichat-request/issues/46)<br><sub>Pull request [#58](https://github.com/Well2333/bilichat-request/pull/58)</sub> |
| [FlashDB](https://github.com/armink/FlashDB) | Once the log is full, allowing it to write over old records has no effect [#451](https://github.com/armink/FlashDB/issues/451)<br><sub>Pull request [#462](https://github.com/armink/FlashDB/pull/462)</sub> |
| [Banjiang](https://github.com/13111655587xl-jpg/banjiang) | Removing duplicates leaves a hole where two shapes of the same color overlap, and two other checks give wrong results [#1](https://github.com/13111655587xl-jpg/banjiang/issues/1) [#2](https://github.com/13111655587xl-jpg/banjiang/issues/2) [#3](https://github.com/13111655587xl-jpg/banjiang/issues/3)<br><sub>Pull requests [#5](https://github.com/13111655587xl-jpg/banjiang/pull/5) (merged) · [#6](https://github.com/13111655587xl-jpg/banjiang/pull/6) (merged)</sub> |
| [yolo-fast-label](https://github.com/cocoany/yolo-fast-label) | Outside Windows, the window for choosing a folder may not open [#5](https://github.com/cocoany/yolo-fast-label/issues/5)<br><sub>Pull request [#6](https://github.com/cocoany/yolo-fast-label/pull/6)</sub> |
| [datatypes](https://github.com/Jaymon/datatypes) | Crash when a command’s output goes straight to the screen [#73](https://github.com/Jaymon/datatypes/issues/73), and the library could not be imported on Python 3.13<br><sub>Pull requests [#151](https://github.com/Jaymon/datatypes/pull/151) · [#152](https://github.com/Jaymon/datatypes/pull/152)</sub> |
| [VividMark](https://github.com/scottli139/vividmark) | Tests for opening, editing and saving a file were missing [#3](https://github.com/scottli139/vividmark/issues/3)<br><sub>Pull request [#15](https://github.com/scottli139/vividmark/pull/15)</sub> |
| [MatrixMedia](https://github.com/hanliang97/MatrixMedia) | One bad row in the publishing history stopped the whole search<br><sub>Pull request [#237](https://github.com/hanliang97/MatrixMedia/pull/237)</sub> |
| [Locus Earth](https://github.com/ZhuNemo/locus-earth) | On a phone, the globe vanishes when you keep zooming out [#1](https://github.com/ZhuNemo/locus-earth/issues/1)<br><sub>Pull request [#8](https://github.com/ZhuNemo/locus-earth/pull/8)</sub> |
| [OMS Platform](https://github.com/rickyxu83/OMS-Platform) | Unsaved changes in a form are lost after a look at the preview [#128](https://github.com/rickyxu83/OMS-Platform/issues/128)<br><sub>Pull request [#312](https://github.com/rickyxu83/OMS-Platform/pull/312)</sub> |
| [zot-tool](https://github.com/zzeitt/zot-tool) | Uploading a paper overwrites or deletes a zip file with the same name next to it. Found while trying another problem [#11](https://github.com/zzeitt/zot-tool/issues/11)<br><sub>Pull request [#42](https://github.com/zzeitt/zot-tool/pull/42)</sub> |
| [Chatuino](https://github.com/julez-dev/chatuino) | A line with a Sixel picture in it does not come out right [#84](https://github.com/julez-dev/chatuino/issues/84)<br><sub>Pull request [#137](https://github.com/julez-dev/chatuino/pull/137)</sub> |
| [Scintillua](https://github.com/orbitalquark/scintillua) | Indented code is taken for a list, and nested backticks upset the colors [#93](https://github.com/orbitalquark/scintillua/issues/93) [#222](https://github.com/orbitalquark/scintillua/issues/222)<br><sub>Pull requests [#227](https://github.com/orbitalquark/scintillua/pull/227) · [#228](https://github.com/orbitalquark/scintillua/pull/228)</sub> |
| [typst-wordometer](https://github.com/Jollywatt/typst-wordometer) | The count does not follow when a rule changes how many words are shown [#2](https://github.com/Jollywatt/typst-wordometer/issues/2)<br><sub>Pull request [#22](https://github.com/Jollywatt/typst-wordometer/pull/22)</sub> |
| [EPUB Master](https://github.com/virdemon/epub-master) | After repeated pictures are removed, picture descriptions for screen readers turn into numbers. Found while trying it out<br><sub>Pull request [#1](https://github.com/virdemon/epub-master/pull/1)</sub> |
| [ftExtra](https://github.com/atusy/ftExtra) | Numbered references in tables do not match the ones in the text [#40](https://github.com/atusy/ftExtra/issues/40)<br><sub>Pull request [#122](https://github.com/atusy/ftExtra/pull/122)</sub> |
| [Keyb](https://github.com/ZevEisenberg/Keyb) | A new build number is only used by the next build [#22](https://github.com/ZevEisenberg/Keyb/issues/22)<br><sub>Pull request [#62](https://github.com/ZevEisenberg/Keyb/pull/62)</sub> |
| [Maze Hero (迷宫勇者)](https://github.com/Yj1024-dot/-) | The author asked for mistakes in the code to be pointed out. The door is gone when you come back with the key, and a trap sets the health to its damage<br><sub>Pull request [#2](https://github.com/Yj1024-dot/-/pull/2)</sub> |
| [PonieScript](https://github.com/HoneyPony/poniescript) | The type of a variable cannot be worked out when it uses a value from a class further down [#61](https://github.com/HoneyPony/poniescript/issues/61)<br><sub>Pull request [#73](https://github.com/HoneyPony/poniescript/pull/73)</sub> |
| [posh](https://github.com/leod/posh) | Code with one group of inputs inside another does not compile [#195](https://github.com/leod/posh/issues/195)<br><sub>Pull request [#205](https://github.com/leod/posh/pull/205)</sub> |
| [AMRVW.jl](https://github.com/jverzani/AMRVW.jl) | With higher-precision numbers, the roots come out wrong [#7](https://github.com/jverzani/AMRVW.jl/issues/7)<br><sub>Pull request [#39](https://github.com/jverzani/AMRVW.jl/pull/39) (merged)</sub> |
| [screenshoter](https://github.com/mingalevme/screenshoter) | The README says that memory use isn’t stable over long runs. Found one place where browser space was never closed<br><sub>Pull request [#59](https://github.com/mingalevme/screenshoter/pull/59)</sub> |
| [Mutaml](https://github.com/jmid/mutaml) | With Dune, the list of changes is lost the next time you build [#16](https://github.com/jmid/mutaml/issues/16)<br><sub>Pull request [#55](https://github.com/jmid/mutaml/pull/55)</sub> |
| [QQBotLauncher](https://github.com/shuixuanle/QQBotLauncher) | If the configuration can’t be read, saving writes the example over your own list of bots. Came up while trying it out<br><sub>Pull requests [#1](https://github.com/shuixuanle/QQBotLauncher/pull/1) · [#2](https://github.com/shuixuanle/QQBotLauncher/pull/2) · [#3](https://github.com/shuixuanle/QQBotLauncher/pull/3)</sub> |
| [pycaputo](https://github.com/alexfikl/pycaputo) | Calculations take bigger steps than requested. Found while reading the code<br><sub>Pull requests [#110](https://github.com/alexfikl/pycaputo/pull/110) · [#111](https://github.com/alexfikl/pycaputo/pull/111)</sub> |
| [LyricEcho](https://github.com/tianyahechu77/lyric-echo) | The README says that one person is too slow and help is welcome. Edits to one song went to another that was playing<br><sub>Pull request [#1](https://github.com/tianyahechu77/lyric-echo/pull/1)</sub> |
| [FenJue (焚诀)](https://github.com/DuangzZZ/FenJue) | The README asks for help improving it. Exercises without a video left a large blank area and no note<br><sub>Pull request [#1](https://github.com/DuangzZZ/FenJue/pull/1)</sub> |
| [FFmpegLiteGUI](https://github.com/kli2013/FFmpegLiteGUI) | The last frame or two are black when a small video is slowed to the length of the larger one [update notes](https://github.com/kli2013/FFmpegLiteGUI#readme)<br><sub>Pull request [#2](https://github.com/kli2013/FFmpegLiteGUI/pull/2)</sub> |
| [CLU](https://github.com/fish2000/CLU) | Doesn’t work on Windows. This fixes one piece, looking up folders [#3](https://github.com/fish2000/CLU/issues/3)<br><sub>Pull request [#30](https://github.com/fish2000/CLU/pull/30)</sub> |
| [lunar-python](https://github.com/6tail/lunar-python) | The author hoped for more accurate parameters for the new moon [#35](https://github.com/6tail/lunar-python/pull/35)<br><sub>Pull request [#47](https://github.com/6tail/lunar-python/pull/47)</sub> |

Some problems turned up in testing, others in a reply from a maintainer. A pull request counts once, even when it fixes several things.

</details>

## Not started

These look like something I can test here. Being on the list is not a promise. Whichever comes next, I reproduce it first, and leave it if I cannot.

| Project | The problem and how far I got |
| --- | --- |
| [tm_data_types](https://github.com/tektronix/tm_data_types)<br><sub>A Python library for test and measurement data</sub> | When several files are written in parallel, the last one is missing [#23](https://github.com/tektronix/tm_data_types/issues/23)<br><sub>Not tried yet</sub> |

## Things I cannot test

<picture>
  <source media="(max-width: 767px)" srcset="../assets/shelf.svg" width="700">
  <source media="(max-width: 1200px)" srcset="../assets/shelf.svg" width="270">
  <img align="right" width="380" src="../assets/shelf.svg" alt="A shelf with a development board, a graphics card, an old computer and a figure, and a box with a question mark">
</picture>

These need a particular device, program or set of data that is missing where I run my tests, so this is as far as I got.

If you happen to have it and would like to try, you can describe what you see in the issue itself, where the author will find it. You can also [tell me](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml).<br clear="all">

| What it takes | Project and problem |
| --- | --- |
| An Arduino board | [morseR24](https://github.com/topquark22/morseR24) [#34](https://github.com/topquark22/morseR24/issues/34)<br>On a fresh memory chip, a few addresses are changed after the first run |
| NetBSD | [pkgchkxx](https://github.com/depressed-pho/pkgchkxx) [#14](https://github.com/depressed-pho/pkgchkxx/issues/14)<br>Stops halfway while updating packages |
| An NVIDIA graphics card | [nvcuda](https://github.com/SveSop/nvcuda) [#18](https://github.com/SveSop/nvcuda/issues/18)<br>Support for the new way Wine 11 shares GPU resources |
| Fiji, the image analysis program, with its graphical interface | [FRETENATOR2](https://github.com/JimageJ/FRETENATOR2) [#1](https://github.com/JimageJ/FRETENATOR2/issues/1)<br>The batch script only runs from the script editor |
| Windows | [Exodus.jl](https://github.com/cmhamel/Exodus.jl) [#125](https://github.com/cmhamel/Exodus.jl/issues/125)<br>Splitting a mesh fails without a message |
| Data from a real figure | [Runes](https://github.com/NefariousTechSupport/Runes) [#34](https://github.com/NefariousTechSupport/Runes/issues/34)<br>Some figures are reported as corrupt when they are not |
| A Live2D model that shows it | [wp-live2d](https://github.com/jiangweifang/wp-live2d) [#19](https://github.com/jiangweifang/wp-live2d/issues/19)<br>Arms look stiff when there is no matching bone motion |
| SAS | [sas-rtf-toolkit](https://github.com/wtwang1998/sas-rtf-toolkit) [code comment](https://github.com/wtwang1998/sas-rtf-toolkit/blob/b36319fb260600f60e2adbb2786cbc624338344f/src/utf8/read_rtf.sas#L427)<br>Lengths are sometimes wrong when parsing UTF-8 characters |

## Looked at and left

| Project | Why I left it |
| --- | --- |
| [md4k](https://github.com/jsaelhof/md4k) [#148](https://github.com/jsaelhof/md4k/issues/148) | The code described in the issue is no longer in the current version |
| [PMMoTo](https://github.com/tmweigand/PMMoTo) [#78](https://github.com/tmweigand/PMMoTo/issues/78) | I could not reproduce it with the current version |
| [wotplot](https://github.com/fedarko/wotplot) [#22](https://github.com/fedarko/wotplot/issues/22) | I could not reproduce it |
| [wotplot](https://github.com/fedarko/wotplot) [#26](https://github.com/fedarko/wotplot/issues/26) | It seems to come from matplotlib, and the author has already linked the issue there |
| [bma](https://github.com/bornhack/bma) [#166](https://github.com/bornhack/bma/issues/166) | The current code seems to handle it already |
| [z2kplus](https://github.com/kosak/z2kplus) [#54](https://github.com/kosak/z2kplus/issues/54) | What the search should return is for the author to decide |
| [flowy](https://github.com/flowy-code/flowy) [#15](https://github.com/flowy-code/flowy/issues/15) | It may be a design choice, which is for the authors to decide |
| [stage-left](https://github.com/chris48s/stage-left) [#155](https://github.com/chris48s/stage-left/issues/155) | The person who reported it has already described the fix |
| [lunar-python](https://github.com/6tail/lunar-python) [#17](https://github.com/6tail/lunar-python/issues/17) | I sent [a change](https://github.com/6tail/lunar-python/pull/44) and then withdrew it. The lunar month in question, in 2057, begins within seconds of midnight, and the observatory itself says that its calendar may be off by a day there, so the program can’t be called wrong. The author had already [discussed the same change](https://github.com/6tail/lunar-python/pull/35), and I had missed that. I later sent another one that follows the author’s idea, [#47](https://github.com/6tail/lunar-python/pull/47) |

In a few other projects the authors already work with AI tools, so I did not look further and kept the time for others.

---

This list is updated together with the fixes. If you would like to look for projects too, the way I do it is described in [How I find these projects](finding.md).
