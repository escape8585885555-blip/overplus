# 怎么找到这些项目

[English](finding.md) · [项目清单](projects.zh-CN.md) · [回到首页](../README.zh-CN.md)

<p><img src="../assets/search.svg" width="100%" alt="夜里，提灯的人站在坡上往山谷里看，几扇亮着的窗户上冒出问号"></p>

清单里的项目是一个一个翻出来的。用过的办法都写在这里，你想找找看的话，可以照着做。前两步只要有浏览器就行。

## 找什么样的项目

- 星很少，大多不到三十颗，平时没什么人来帮忙。
- 写了两三年以上，作者本人最近三个月还提交过代码。
- 有一个问题放了很久，最好作者自己说过不知道原因。
- 问题能稳定重现，修好以后也有办法验证。

## 第一步，搜求助的话

作者遇到想不通的事，常常会给自己的项目开一个 issue，写一句“不知道为什么”，然后就一直放在那里。搜这些话，就能找到他们。点下面的词，会直接打开 GitHub 的搜索结果。

**中文** [不知道为什么](https://github.com/search?type=issues&q=%22%E4%B8%8D%E7%9F%A5%E9%81%93%E4%B8%BA%E4%BB%80%E4%B9%88%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [不知道原因](https://github.com/search?type=issues&q=%22%E4%B8%8D%E7%9F%A5%E9%81%93%E5%8E%9F%E5%9B%A0%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [原因不明](https://github.com/search?type=issues&q=%22%E5%8E%9F%E5%9B%A0%E4%B8%8D%E6%98%8E%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [没找到原因](https://github.com/search?type=issues&q=%22%E6%B2%A1%E6%89%BE%E5%88%B0%E5%8E%9F%E5%9B%A0%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [暂时没办法](https://github.com/search?type=issues&q=%22%E6%9A%82%E6%97%B6%E6%B2%A1%E5%8A%9E%E6%B3%95%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [求助](https://github.com/search?type=issues&q=%22%E6%B1%82%E5%8A%A9%22+is%3Aissue+is%3Aopen+archived%3Afalse)

**英文** [no idea why](https://github.com/search?type=issues&q=%22no+idea+why%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [not sure why](https://github.com/search?type=issues&q=%22not+sure+why%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [for some reason](https://github.com/search?type=issues&q=%22for+some+reason%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [out of ideas](https://github.com/search?type=issues&q=%22out+of+ideas%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [I would appreciate it](https://github.com/search?type=issues&q=%22I+would+appreciate+it%22+is%3Aissue+is%3Aopen+archived%3Afalse)

搜出来会很多，可以这样缩小范围：

- 加上语言和年份，比如[只看 2024 年的 Python 项目](https://github.com/search?type=issues&q=%22no+idea+why%22+language%3Apython+created%3A2024-01-01..2024-12-31+is%3Aissue+is%3Aopen+archived%3Afalse)。GitHub 一次最多给出一千条，分开搜才看得全。
- 先看开 issue 的人是不是作者自己。
- 中文作者更常把难处写在代码注释和说明文档里，可以改成[搜代码](https://github.com/search?type=code&q=%22%E4%B8%8D%E7%9F%A5%E9%81%93%E4%B8%BA%E4%BB%80%E4%B9%88%22+language%3ATypeScript)，要先登录 GitHub。

也可以反过来，先列出[还在更新的小项目](https://github.com/search?type=repositories&s=updated&q=language%3Apython+stars%3A1..30+pushed%3A%3E2026-10-01+created%3A%3C2024-01-01+archived%3Afalse)，再一个一个看它们的 issue。这样漏得少，但很慢。我逐个看了几千个，最后合适的只有几个，搜求助的话反而找到得更多。

<details>
<summary><b>用命令行，只留下作者自己开的 issue</b></summary>
<br>

要先装好 GitHub 的命令行工具 [gh](https://cli.github.com) 并登录。

```sh
gh api -X GET search/issues -f per_page=100 \
  -f q='"no idea why" is:issue is:open archived:false language:python created:2024-01-01..2024-12-31' \
  --jq '.items[] | select(.author_association == "OWNER") | .html_url'
```

组织名下的项目，把 `OWNER` 换成 `MEMBER` 再搜一次。

</details>

## 第二步，看作者还在不在

- 打开提交记录，看作者本人最近三个月有没有提交。dependabot、renovate 这类机器人和定时任务的提交不算。
- 看看作者最近有没有回复 issue，有没有合并过别人的提交。
- 用 issue 的编号搜一下合并请求，看是不是已经有人在修。已经关闭的也要读，作者可能早就说过为什么不用这个办法。
- 读一遍贡献说明。写明不接受 AI 代码的项目，我不提交。

作者已经停下来的项目，就不去打扰了。

<details>
<summary><b>用命令行，数一数作者最近的提交</b></summary>
<br>

把 `OWNER/PROJECT` 换成项目地址，日期换成三个月前。

```sh
gh api -X GET search/commits \
  -f q='repo:OWNER/PROJECT author:OWNER author-date:>2026-10-01' --jq .total_count
```

</details>

## 第三步，把问题重现出来

<picture>
  <source media="(max-width: 767px)" srcset="../assets/jar.svg" width="700">
  <source media="(max-width: 1200px)" srcset="../assets/jar.svg" width="270">
  <img align="right" width="380" src="../assets/jar.svg" alt="小虫待在玻璃罐里，旁边放着放大镜和写着记录的本子">
</picture>

- 先把 issue 和下面的留言读完。作者试过什么、排除了什么，往往都写在里面。
- 在隔离的环境里运行，比如虚拟机、容器或者云端环境，里面不要放自己的文件、密码、钱包和浏览器登录。
- 写一个尽量小的例子，多跑几次，看是不是每次都一样。
- 记下系统、软件版本和完整的命令，让别人照着也能跑出来。
- 对照作者写的现象，看是不是同一个问题。拿不准就照实写拿不准。<br clear="all">

## 什么时候放下

- 需要手边没有的设备、软件、账号或者数据。
- 试过几次，都重现不出来。
- 正确的结果应该是什么，只有作者能决定。
- 原因在它依赖的别的软件里。
- 已经有人在修，或者作者自己修好了。

放下的也记在[清单](projects.zh-CN.md#看过以后放下的)里，写上原因。

## 找到以后

<picture>
  <source media="(max-width: 767px)" srcset="../assets/mail.svg" width="700">
  <source media="(max-width: 1200px)" srcset="../assets/mail.svg" width="270">
  <img align="left" width="380" src="../assets/mail.svg" alt="家门口的信箱里放着一封信">
</picture>

想自己修的话，可以把[交接说明和提示词](handoff.zh-CN.md)交给你的 AI。

也可以[给我留言](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml)，写上项目地址、issue 链接和重现的步骤。没有重现出来的也可以写，注明一下就好。余力还没有正式开始，我有空才看，回复可能会慢。

如果发现的是安全问题，比如能看到别人的密码或者资料，请不要公开写出来，也不要写在给我的留言里。那个项目的 Security 页面如果开了私密报告，就在那里告诉作者，没有开的话，先想办法私下联系上作者。<br clear="all">

<details>
<summary><b>我搜过哪些地方</b></summary>
<br>

截至 2026 年 12 月 30 日，写在这里免得重复：

- 用求助的话搜各种语言的项目，作者自己开的 issue 找到约 5,500 条。
- 逐个查了约 3,500 个还在更新的个人小项目，用 Python、C、C++ 和 JavaScript 写的。里面有 99 条 issue 带着求助的话，符合要求的只有个位数。
- 用约 40 种中文说法搜，作者自己开的约 1,600 条，大多数项目已经不再更新。又看了 797 个还在更新的中文小项目的说明文档和代码注释，留下了几个。
- TypeScript 和 Rust 只搜了一部分，其他语言没有查全，Gitee 还没有搜。

</details>
