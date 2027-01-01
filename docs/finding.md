# How I find these projects

[中文](finding.zh-CN.md) · [The project list](projects.md) · [Back to the front page](../README.md)

<p><img src="../assets/search.svg" width="100%" alt="At night, someone with a lantern looks down into a valley where question marks rise from a few lit windows"></p>

The projects on the list were found one at a time. This page describes how I went about it, in case you would like to look too. For the first two steps, a browser is enough.

## What I look for

- Few stars, usually under thirty, and hardly anyone coming by to help.
- Two or three years of work or more, with commits from the author in the last three months.
- A problem that has been open for a long time, ideally one where the author says they don't know the cause.
- A problem that can be reproduced every time, and a way to check the fix.

## Step 1: search for the words people use

When authors run into something they can't explain, they often open an issue in their own project, write “no idea why”, and leave it there. Searching for those words is how I find them. Each phrase below opens the results on GitHub.

**English** [no idea why](https://github.com/search?type=issues&q=%22no+idea+why%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [not sure why](https://github.com/search?type=issues&q=%22not+sure+why%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [for some reason](https://github.com/search?type=issues&q=%22for+some+reason%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [out of ideas](https://github.com/search?type=issues&q=%22out+of+ideas%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [I would appreciate it](https://github.com/search?type=issues&q=%22I+would+appreciate+it%22+is%3Aissue+is%3Aopen+archived%3Afalse)

**Chinese** [不知道为什么](https://github.com/search?type=issues&q=%22%E4%B8%8D%E7%9F%A5%E9%81%93%E4%B8%BA%E4%BB%80%E4%B9%88%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [不知道原因](https://github.com/search?type=issues&q=%22%E4%B8%8D%E7%9F%A5%E9%81%93%E5%8E%9F%E5%9B%A0%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [原因不明](https://github.com/search?type=issues&q=%22%E5%8E%9F%E5%9B%A0%E4%B8%8D%E6%98%8E%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [没找到原因](https://github.com/search?type=issues&q=%22%E6%B2%A1%E6%89%BE%E5%88%B0%E5%8E%9F%E5%9B%A0%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [暂时没办法](https://github.com/search?type=issues&q=%22%E6%9A%82%E6%97%B6%E6%B2%A1%E5%8A%9E%E6%B3%95%22+is%3Aissue+is%3Aopen+archived%3Afalse) · [求助](https://github.com/search?type=issues&q=%22%E6%B1%82%E5%8A%A9%22+is%3Aissue+is%3Aopen+archived%3Afalse)

There will be a lot of results. To narrow them down:

- Add a language and a year, such as [Python projects in 2024](https://github.com/search?type=issues&q=%22no+idea+why%22+language%3Apython+created%3A2024-01-01..2024-12-31+is%3Aissue+is%3Aopen+archived%3Afalse). GitHub shows at most a thousand results per search, so smaller searches show more of what is there.
- Check whether the issue was opened by the author of the project.
- Authors who write in Chinese often mention a difficulty in code comments or the README instead. For those, [search the code](https://github.com/search?type=code&q=%22%E4%B8%8D%E7%9F%A5%E9%81%93%E4%B8%BA%E4%BB%80%E4%B9%88%22+language%3ATypeScript). You need to be signed in.

It also works the other way round: list [small projects that are still being updated](https://github.com/search?type=repositories&s=updated&q=language%3Apython+stars%3A1..30+pushed%3A%3E2026-10-01+created%3A%3C2024-01-01+archived%3Afalse), then go through their issues one project at a time. It misses less, but it is slow. I went through a few thousand that way and only a handful fit. Searching for the words has found more.

<details>
<summary><b>From the command line: only issues opened by the owner</b></summary>
<br>

This needs [gh](https://cli.github.com), the GitHub command line tool, signed in to your account.

```sh
gh api -X GET search/issues -f per_page=100 \
  -f q='"no idea why" is:issue is:open archived:false language:python created:2024-01-01..2024-12-31' \
  --jq '.items[] | select(.author_association == "OWNER") | .html_url'
```

For projects that belong to an organization, replace `OWNER` with `MEMBER` and search again.

</details>

## Step 2: see whether the author is still around

- Open the commit history and look for commits by the author in the last three months. Bots such as dependabot and renovate, and scheduled jobs, don't count.
- See whether the author has replied to issues recently, or merged changes from other people.
- Search the pull requests for the issue number, in case someone is already working on it. Read the closed ones too. The author may already have explained why a certain fix won’t do.
- Read the contributing guide. If a project does not accept code written by AI, I don't send any.

If the author has stopped working on a project, I leave it in peace.

<details>
<summary><b>From the command line: count the author's recent commits</b></summary>
<br>

Replace `OWNER/PROJECT` with the project, and the date with one three months back.

```sh
gh api -X GET search/commits \
  -f q='repo:OWNER/PROJECT author:OWNER author-date:>2026-10-01' --jq .total_count
```

</details>

## Step 3: reproduce the problem

<picture>
  <source media="(max-width: 767px)" srcset="../assets/jar.svg" width="700">
  <source media="(max-width: 1200px)" srcset="../assets/jar.svg" width="270">
  <img align="right" width="380" src="../assets/jar.svg" alt="A small bug in a glass jar, with a magnifying glass and a notebook beside it">
</picture>

- Read the whole issue and its comments first. What the author has tried and ruled out is often written there.
- Run the code somewhere isolated, such as a virtual machine, a container or a cloud environment, without your own files, passwords, wallets or browser logins in it.
- Write the smallest example you can and run it several times, to see whether the result is always the same.
- Note the system, the versions and the exact commands, so that someone else can get the same result.
- Compare it with what the author described. If you can't tell whether it is the same problem, say so.<br clear="all">

## When I leave a problem

- It needs a device, program, account or data that I don't have.
- I have tried several times and cannot reproduce it.
- Only the author can decide what the right result is.
- The cause is in other software that the project depends on.
- Someone is already working on it, or the author has fixed it.

These go on [the list](projects.md#looked-at-and-left) as well, with the reason.

## When you find one

<picture>
  <source media="(max-width: 767px)" srcset="../assets/mail.svg" width="700">
  <source media="(max-width: 1200px)" srcset="../assets/mail.svg" width="270">
  <img align="left" width="380" src="../assets/mail.svg" alt="A letter in the mailbox outside a house">
</picture>

If you would like to fix it yourself, there is [a handoff with prompts](handoff.md) for your AI.

You can also [leave me a message](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml) with a link to the project, a link to the issue, and the steps to reproduce it. If you could not reproduce it, you can still write. Just mention it. Overplus has not formally started and I read messages in my spare time, so a reply may take a while.

If what you find is a security problem, for example a way to see other people's passwords or data, please don't describe it in public, and don't put it in a message to me either. If the project accepts private reports on its Security page, tell the author there. If not, try to reach the author privately first.<br clear="all">

<details>
<summary><b>Where I have looked so far</b></summary>
<br>

As of December 30, 2026, so that nobody has to repeat it:

- Searching for these phrases in projects of all languages gave about 5,500 issues opened by the authors themselves.
- I went through about 3,500 small personal projects that are still being updated, written in Python, C, C++ and JavaScript. 99 of their issues contained words like these, and fewer than ten fit what I look for.
- About 40 phrases in Chinese gave about 1,600 issues opened by the authors, mostly in projects that are no longer updated. I also read the documentation and code comments of 797 small Chinese projects that are, and kept a few.
- TypeScript and Rust are only partly covered, other languages are incomplete, and I have not searched Gitee.

</details>
