# Fixes so far

[中文](FIXES.zh-CN.md) · [Back to the front page](README.md)

As of December 30, 2026, I have sent 45 fixes to 23 projects. All of them are still waiting for their maintainers, and none has been merged yet.

Each pull request explains how to reproduce the problem, how I tested the fix, and what I could not test.

| Project | What was fixed | Pull request |
| --- | --- | --- |
| [DavidPal/whitespace-format](https://github.com/DavidPal/whitespace-format) | On Windows, `--exclude` did not match paths with backslashes, so excluded files were still changed | [#75](https://github.com/DavidPal/whitespace-format/pull/75) |
|  | Crash on Windows when the output is redirected to a file | [#76](https://github.com/DavidPal/whitespace-format/pull/76) |
| [Diamomond/DonnerstagBot](https://github.com/Diamomond/DonnerstagBot) | The bot had to be restarted every day to notice the date had changed, plus three related problems | [#2](https://github.com/Diamomond/DonnerstagBot/pull/2) |
| [ImperialCollegeLondon/FROG](https://github.com/ImperialCollegeLondon/FROG) | Measure scripts stalled at the “Moving to...” step | [#998](https://github.com/ImperialCollegeLondon/FROG/pull/998) |
|  | The run button stayed disabled after a device failed to open once | [#999](https://github.com/ImperialCollegeLondon/FROG/pull/999) |
|  | Empty or malformed scripts raised an uncaught error instead of showing a message | [#1000](https://github.com/ImperialCollegeLondon/FROG/pull/1000) |
| [MichaelGoodeaux/TypedDataHandler](https://github.com/MichaelGoodeaux/TypedDataHandler) | `formatDate` was one day off in some time zones | [#36](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36) |
|  | The package on npm could not be imported | [#37](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/37) |
| [RJbalikian/wells4hydrogeology](https://github.com/RJbalikian/wells4hydrogeology) | The included data types could not hold 12-digit well numbers, so different wells ended up with the same number | [#54](https://github.com/RJbalikian/wells4hydrogeology/pull/54) |
|  | Passing in a dataframe failed, and a separate metadata table was ignored | [#55](https://github.com/RJbalikian/wells4hydrogeology/pull/55) |
| [alexmi256/gofile-uploader](https://github.com/alexmi256/gofile-uploader) | Uploads failed for free accounts, and non-ASCII file names were garbled | [#21](https://github.com/alexmi256/gofile-uploader/pull/21) |
| [dezeroku/homelab](https://github.com/dezeroku/homelab) | Setting up an encrypted disk had to be run twice | [#62](https://github.com/dezeroku/homelab/pull/62) |
| [fujidana/vscode-igorpro](https://github.com/fujidana/vscode-igorpro) | Function declarations spanning several lines were not recognized | [#93](https://github.com/fujidana/vscode-igorpro/pull/93) |
| [georgejkaye/transport-tracker](https://github.com/georgejkaye/transport-tracker) | After losing its database connection, the backend had to be restarted | [#371](https://github.com/georgejkaye/transport-tracker/pull/371) |
|  | Asking for another verification email failed with an error | [#372](https://github.com/georgejkaye/transport-tracker/pull/372) |
| [guard3/GreekBot](https://github.com/guard3/GreekBot) | The project did not compile with GCC 15 | [#12](https://github.com/guard3/GreekBot/pull/12) |
|  | The starboard count was one too high after the last reaction was removed | [#13](https://github.com/guard3/GreekBot/pull/13) |
|  | `/ban` did not notice when the target was the bot itself | [#14](https://github.com/guard3/GreekBot/pull/14) |
|  | Expired bans stayed in the database if the user had already been unbanned | [#15](https://github.com/guard3/GreekBot/pull/15) |
| [jupyterhub/docker-image-cleaner](https://github.com/jupyterhub/docker-image-cleaner) | The reported directory size was larger than the space actually used | [#193](https://github.com/jupyterhub/docker-image-cleaner/pull/193) |
|  | Nodes cordoned by an administrator were made schedulable again | [#194](https://github.com/jupyterhub/docker-image-cleaner/pull/194) |
| [lifelandman/omUlette](https://github.com/lifelandman/omUlette) | Some animations were not exported, plus several crashes during export | [#7](https://github.com/lifelandman/omUlette/pull/7) |
| [mrtryhard/qt-ts-tools](https://github.com/mrtryhard/qt-ts-tools) | Relative locations pointed to the wrong file or line after sorting, plus a crash in `sort` | [#366](https://github.com/mrtryhard/qt-ts-tools/pull/366) |
| [ndsev/zserio-cpp17](https://github.com/ndsev/zserio-cpp17) | Warnings were missed after an unbalanced square bracket in the log | [#157](https://github.com/ndsev/zserio-cpp17/pull/157) |
|  | The `OUTPUT_FILE` argument had no effect | [#158](https://github.com/ndsev/zserio-cpp17/pull/158) |
| [redstarbird/arrowpack](https://github.com/redstarbird/arrowpack) | Crash when the output directory does not exist | [#161](https://github.com/redstarbird/arrowpack/pull/161) |
| [rlwhitcomb/utilities](https://github.com/rlwhitcomb/utilities) | The first argument of `max`, `min` and similar functions was evaluated twice | [#862](https://github.com/rlwhitcomb/utilities/pull/862) |
| [rstcheck/rstcheck-core](https://github.com/rstcheck/rstcheck-core) | Link targets that were in use were reported as not referenced | [#127](https://github.com/rstcheck/rstcheck-core/pull/127) |
|  | Ignore comments in one file leaked into other files | [#128](https://github.com/rstcheck/rstcheck-core/pull/128) |
| [ryanmaguire/libtmpl](https://github.com/ryanmaguire/libtmpl) | Quadruple-precision arctan was less accurate than intended | [#42](https://github.com/ryanmaguire/libtmpl/pull/42) |
|  | Wrong results or a crash in cos for large negative inputs | [#43](https://github.com/ryanmaguire/libtmpl/pull/43) |
|  | Wrong sign in sinh for large negative inputs | [#44](https://github.com/ryanmaguire/libtmpl/pull/44) |
|  | `erfc` returned NaN for large negative inputs | [#45](https://github.com/ryanmaguire/libtmpl/pull/45) |
|  | Quadruple-precision floor and ceil were sometimes off by one | [#46](https://github.com/ryanmaguire/libtmpl/pull/46) |
| [serranocirrus/getActualClientRect](https://github.com/serranocirrus/getActualClientRect) | Measured positions were off when the page was scrolled to the bottom | [#10](https://github.com/serranocirrus/getActualClientRect/pull/10) |
| [sorairolake/lzip-go](https://github.com/sorairolake/lzip-go) | Compressing an empty file produced a corrupt file | [#180](https://github.com/sorairolake/lzip-go/pull/180) |
|  | Several cases where the original file was lost or an existing file was overwritten | [#181](https://github.com/sorairolake/lzip-go/pull/181) |
|  | Reading into an empty buffer never returned | [#182](https://github.com/sorairolake/lzip-go/pull/182) |
|  | The dictionary size in the header was wrong | [#183](https://github.com/sorairolake/lzip-go/pull/183) |
| [tzijnge/LotusRpc](https://github.com/tzijnge/LotusRpc) | Generated code did not compile when a parameter or return value had the same name as its function | [#328](https://github.com/tzijnge/LotusRpc/pull/328) |
| [xexyl/jparse](https://github.com/xexyl/jparse) | Valid strings ending in a backslash were rejected | [#80](https://github.com/xexyl/jparse/pull/80) |
|  | Invalid UTF-8 was accepted | [#81](https://github.com/xexyl/jparse/pull/81) |
|  | Malformed surrogate pairs were accepted | [#82](https://github.com/xexyl/jparse/pull/82) |
|  | The stored string length included the quotes | [#83](https://github.com/xexyl/jparse/pull/83) |
| [xseman/log4js-appender-cloudwatch](https://github.com/xseman/log4js-appender-cloudwatch) | A failed check at startup terminated the whole application | [#29](https://github.com/xseman/log4js-appender-cloudwatch/pull/29) |

## Please look twice at these

A few changes touch dependencies, build settings, or code that deletes files or formats disks. Those are the places where mistakes matter most, so I have listed them here. If one of these is yours, please give it a little extra attention before merging.

- [FROG #998](https://github.com/ImperialCollegeLondon/FROG/pull/998) upgrades the python-statemachine dependency from 2.3.6 to 3.2.3. I checked that the hashes in the lock file match PyPI. That version was only released on December 29, 2026, so you may prefer to wait a while.
- [gofile-uploader #21](https://github.com/alexmi256/gofile-uploader/pull/21) pins the test workflow to Ubuntu 24.04. For free accounts, folders and uploaded files are now looked up in the local history.
- [TypedDataHandler #37](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/37) changes the entry point paths in `package.json`.
- [zserio-cpp17 #157](https://github.com/ndsev/zserio-cpp17/pull/157) and [zserio-cpp17 #158](https://github.com/ndsev/zserio-cpp17/pull/158) change CMake scripts used for code checks.
- [GreekBot #13](https://github.com/guard3/GreekBot/pull/13) and [LotusRpc #328](https://github.com/tzijnge/LotusRpc/pull/328) register a new query and a new test in the CMake build files.
- [transport-tracker #371](https://github.com/georgejkaye/transport-tracker/pull/371) changes how the database connection is opened, and adds shorter network timeouts. The part that reads the password is unchanged.
- [wells4hydrogeology #55](https://github.com/RJbalikian/wells4hydrogeology/pull/55) merges metadata that is passed in as a dataframe. It used to be ignored, so some results will differ from before.
- [homelab #62](https://github.com/dezeroku/homelab/pull/62) changes a script that formats disks. The first run now continues all the way to formatting, so I added two checks: it stops if the partition was not created by this run, or if the wipe did not finish normally. It has only been tested in a virtual machine, not on a real disk, so please make a backup first.
- [jparse #80](https://github.com/xexyl/jparse/pull/80) regenerates `jparse.ref.c`. Generated files like this are hard to review by eye, so I suggest generating it again with your own copy of flex and comparing.
- [lzip-go #181](https://github.com/sorairolake/lzip-go/pull/181) changes when the original file is deleted. It now happens only after the new file has been written completely.

How I check each fix is described in [Safety checks](docs/safety.md).
