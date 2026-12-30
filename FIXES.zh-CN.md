# 修复记录

[English](FIXES.md) · [回到首页](README.zh-CN.md)

截至 2026 年 12 月 30 日，我向 23 个项目提交了 45 个修复。它们都还在等作者查看，目前没有一个被合并。

每个修复怎样重现、怎样测试、还有什么没有测到，都写在对应的合并请求里。

| 项目 | 修了什么 | 合并请求 |
| --- | --- | --- |
| [DavidPal/whitespace-format](https://github.com/DavidPal/whitespace-format) | Windows 上 `--exclude` 认不出反斜杠路径，该跳过的文件也被改了 | [#75](https://github.com/DavidPal/whitespace-format/pull/75) |
|  | Windows 上把输出存到文件时程序崩溃 | [#76](https://github.com/DavidPal/whitespace-format/pull/76) |
| [Diamomond/DonnerstagBot](https://github.com/Diamomond/DonnerstagBot) | 机器人每天要重启才知道换了一天，另修三处相关问题 | [#2](https://github.com/Diamomond/DonnerstagBot/pull/2) |
| [ImperialCollegeLondon/FROG](https://github.com/ImperialCollegeLondon/FROG) | 测量脚本停在“移动中”这一步不再继续 | [#998](https://github.com/ImperialCollegeLondon/FROG/pull/998) |
|  | 设备有一次打开失败后，运行按钮一直不能点 | [#999](https://github.com/ImperialCollegeLondon/FROG/pull/999) |
|  | 打开空的或格式不对的脚本时程序出错，没有给出提示 | [#1000](https://github.com/ImperialCollegeLondon/FROG/pull/1000) |
| [MichaelGoodeaux/TypedDataHandler](https://github.com/MichaelGoodeaux/TypedDataHandler) | `formatDate` 在部分时区会差一天 | [#36](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36) |
|  | 从 npm 安装后无法导入 | [#37](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/37) |
| [RJbalikian/wells4hydrogeology](https://github.com/RJbalikian/wells4hydrogeology) | 自带的类型设置装不下 12 位的井编号，不同的井变成同一个编号 | [#54](https://github.com/RJbalikian/wells4hydrogeology/pull/54) |
|  | 直接传入表格数据时报错，单独的元数据表被忽略 | [#55](https://github.com/RJbalikian/wells4hydrogeology/pull/55) |
| [alexmi256/gofile-uploader](https://github.com/alexmi256/gofile-uploader) | 免费账号无法上传，非英文文件名变成乱码 | [#21](https://github.com/alexmi256/gofile-uploader/pull/21) |
| [dezeroku/homelab](https://github.com/dezeroku/homelab) | 加密硬盘的设置要运行两次才能做完 | [#62](https://github.com/dezeroku/homelab/pull/62) |
| [fujidana/vscode-igorpro](https://github.com/fujidana/vscode-igorpro) | 函数参数写成多行时无法识别 | [#93](https://github.com/fujidana/vscode-igorpro/pull/93) |
| [georgejkaye/transport-tracker](https://github.com/georgejkaye/transport-tracker) | 数据库连接断开后，后台要重启才能恢复 | [#371](https://github.com/georgejkaye/transport-tracker/pull/371) |
|  | 再次申请验证邮件时报错 | [#372](https://github.com/georgejkaye/transport-tracker/pull/372) |
| [guard3/GreekBot](https://github.com/guard3/GreekBot) | 用 GCC 15 无法编译 | [#12](https://github.com/guard3/GreekBot/pull/12) |
|  | 最后一个星标反应被移除后，计数多 1 | [#13](https://github.com/guard3/GreekBot/pull/13) |
|  | `/ban` 没有识别出目标是机器人自己 | [#14](https://github.com/guard3/GreekBot/pull/14) |
|  | 用户已被手动解封时，过期的封禁记录一直留着 | [#15](https://github.com/guard3/GreekBot/pull/15) |
| [jupyterhub/docker-image-cleaner](https://github.com/jupyterhub/docker-image-cleaner) | 算出的目录大小比实际占用的大 | [#193](https://github.com/jupyterhub/docker-image-cleaner/pull/193) |
|  | 管理员停用的节点会被程序重新启用 | [#194](https://github.com/jupyterhub/docker-image-cleaner/pull/194) |
| [lifelandman/omUlette](https://github.com/lifelandman/omUlette) | 部分动画没有导出，另修几处导出时的崩溃 | [#7](https://github.com/lifelandman/omUlette/pull/7) |
| [mrtryhard/qt-ts-tools](https://github.com/mrtryhard/qt-ts-tools) | 排序后，相对位置指向错误的文件或行号；另修排序时的崩溃 | [#366](https://github.com/mrtryhard/qt-ts-tools/pull/366) |
| [ndsev/zserio-cpp17](https://github.com/ndsev/zserio-cpp17) | 日志里有不成对的方括号时，后面的警告被漏掉 | [#157](https://github.com/ndsev/zserio-cpp17/pull/157) |
|  | `OUTPUT_FILE` 参数不起作用 | [#158](https://github.com/ndsev/zserio-cpp17/pull/158) |
| [redstarbird/arrowpack](https://github.com/redstarbird/arrowpack) | 输出目录不存在时崩溃 | [#161](https://github.com/redstarbird/arrowpack/pull/161) |
| [rlwhitcomb/utilities](https://github.com/rlwhitcomb/utilities) | `max`、`min` 等函数的第一个参数被计算两次 | [#862](https://github.com/rlwhitcomb/utilities/pull/862) |
| [rstcheck/rstcheck-core](https://github.com/rstcheck/rstcheck-core) | 已经用到的链接目标被误报为没有用到 | [#127](https://github.com/rstcheck/rstcheck-core/pull/127) |
|  | 一个文件里的忽略设置影响到其他文件 | [#128](https://github.com/rstcheck/rstcheck-core/pull/128) |
| [ryanmaguire/libtmpl](https://github.com/ryanmaguire/libtmpl) | 四精度反正切的结果不够精确 | [#42](https://github.com/ryanmaguire/libtmpl/pull/42) |
|  | 很大的负数求余弦时结果错误或崩溃 | [#43](https://github.com/ryanmaguire/libtmpl/pull/43) |
|  | 很大的负数求双曲正弦时正负号相反 | [#44](https://github.com/ryanmaguire/libtmpl/pull/44) |
|  | 很大的负数求 `erfc` 时得不到数值 | [#45](https://github.com/ryanmaguire/libtmpl/pull/45) |
|  | 四精度取整有时差 1 | [#46](https://github.com/ryanmaguire/libtmpl/pull/46) |
| [serranocirrus/getActualClientRect](https://github.com/serranocirrus/getActualClientRect) | 页面滚动到底部时，量出的位置有偏差 | [#10](https://github.com/serranocirrus/getActualClientRect/pull/10) |
| [sorairolake/lzip-go](https://github.com/sorairolake/lzip-go) | 压缩空文件会得到损坏的文件 | [#180](https://github.com/sorairolake/lzip-go/pull/180) |
|  | 几种情况下会丢失原文件或覆盖已有文件 | [#181](https://github.com/sorairolake/lzip-go/pull/181) |
|  | 用空缓冲区读取时卡死 | [#182](https://github.com/sorairolake/lzip-go/pull/182) |
|  | 文件头里记录的字典大小不对 | [#183](https://github.com/sorairolake/lzip-go/pull/183) |
| [tzijnge/LotusRpc](https://github.com/tzijnge/LotusRpc) | 参数或返回值与函数同名时，生成的代码无法编译 | [#328](https://github.com/tzijnge/LotusRpc/pull/328) |
| [xexyl/jparse](https://github.com/xexyl/jparse) | 以反斜杠结尾的合法字符串被拒绝 | [#80](https://github.com/xexyl/jparse/pull/80) |
|  | 接受了无效的 UTF-8 字符 | [#81](https://github.com/xexyl/jparse/pull/81) |
|  | 接受了格式错误的代理对 | [#82](https://github.com/xexyl/jparse/pull/82) |
|  | 字符串长度多算了引号 | [#83](https://github.com/xexyl/jparse/pull/83) |
| [xseman/log4js-appender-cloudwatch](https://github.com/xseman/log4js-appender-cloudwatch) | 启动时检查失败会让整个程序退出 | [#29](https://github.com/xseman/log4js-appender-cloudwatch/pull/29) |

## 请多留意的几处

有些改动碰到了依赖、构建设置，或者会删除文件、格式化硬盘的代码。这些地方更容易出问题，我单独列在这里，请作者合并前多看一眼。

- [FROG #998](https://github.com/ImperialCollegeLondon/FROG/pull/998)：把依赖 python-statemachine 从 2.3.6 升级到 3.2.3。我核对过，锁定文件里的校验值与 PyPI 一致。这个版本 2026 年 12 月 29 日才发布，如果想稳妥一些，可以先等一等。
- [gofile-uploader #21](https://github.com/alexmi256/gofile-uploader/pull/21)：把自动测试的系统固定为 Ubuntu 24.04；免费账号改为从本地记录里查找文件夹和已上传的文件。
- [TypedDataHandler #37](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/37)：改了 `package.json` 里的入口文件路径。
- [zserio-cpp17 #157](https://github.com/ndsev/zserio-cpp17/pull/157)、[zserio-cpp17 #158](https://github.com/ndsev/zserio-cpp17/pull/158)：改了用 CMake 写的代码检查脚本。
- [GreekBot #13](https://github.com/guard3/GreekBot/pull/13)、[LotusRpc #328](https://github.com/tzijnge/LotusRpc/pull/328)：在 CMake 构建文件里登记了新增的查询语句和测试。
- [transport-tracker #371](https://github.com/georgejkaye/transport-tracker/pull/371)：改了建立数据库连接的方式，并加上了较短的网络超时。没有改动读取密码的部分。
- [wells4hydrogeology #55](https://github.com/RJbalikian/wells4hydrogeology/pull/55)：元数据以表格形式传入时，以前会被忽略，现在会合并进来，所以有些结果会和以前不同。
- [homelab #62](https://github.com/dezeroku/homelab/pull/62)：这个脚本会格式化硬盘。修改后，第一次运行就会一路做到格式化，所以加了两处检查：分区不是这次新建的，或者擦除没有正常结束，就停下来。只在虚拟机里测过，没有在真实硬盘上试过，用之前请先备份。
- [jparse #80](https://github.com/xexyl/jparse/pull/80)：重新生成了 `jparse.ref.c`。这类生成的文件很难靠人读懂，建议用自己的 flex 再生成一次来比对。
- [lzip-go #181](https://github.com/sorairolake/lzip-go/pull/181)：调整了删除原文件的时机，确认新文件完整写好之后才删除。

怎样做的检查，见[安全检查](docs/safety.zh-CN.md)。
