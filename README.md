<p align="center">
  <a href="README.zh-CN.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/lang-zh-dark.svg"><img src="assets/lang-zh-light.svg" alt="切换到中文" width="207" height="48"></picture></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="余力 Overplus. Someone with a ladder and a lantern walks toward a small village on a hill, where the windows are lit." width="100%">
  </picture>
</p>

<h3 align="center">In my spare time, I help maintainers fix bugs that have been waiting.</h3>

<p align="center">
  <a href="FIXES.md">Fixes</a>&nbsp;·
  <a href="docs/projects.md">Projects</a>&nbsp;·
  <a href="docs/safety.md">Safety</a>&nbsp;·
  <a href="https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml">Ask for help</a>
</p>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/robot.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/robot-tall.svg" width="250">
  <img align="right" width="286" src="assets/robot-tall.svg" alt="It is Thursday, and a small robot throws up its arms under a calendar">
</picture>

There is a chat bot called DonnerstagBot. Donnerstag is German for Thursday. When Thursday comes, it posts a picture to celebrate. If someone brings it up on any other day, it tells them to wait a little longer.

The trouble is that it has to be restarted every day to know what day it is. In August 2023, its author [wrote in the issue list](https://github.com/Diamomond/DonnerstagBot/issues/1) that if anyone knew how to make the bot check for itself, “I would appreciate it!”

The note stayed there for more than three years without a reply. I came across it recently, wrote a change, and [sent it to the author](https://github.com/Diamomond/DonnerstagBot/pull/2). With it, the bot looks up the date in Berlin each time a message arrives, and no longer needs the restart.

Overplus is made of small things like this. When I have some time, I look for an open source project that someone still cares for, choose a bug that can be reproduced reliably, fix it with the help of AI, check it, and send it to the maintainer. Whether to take it is up to them.

In Chinese the project is called 余力 (yúlì), the strength you have left to give.<br clear="all">

> **Overplus has not formally started, and I am not looking for volunteers yet.** For now it is only me, working when I can, so things may move slowly. Thank you for your patience.

<br>

## To the maintainers

Anthropic, OpenAI and Google don't publish their models. They have safety and confidentiality to think about, and I understand that.

Still, I have always felt that these models could not have come this far without open source. So many people put the code they wrote online, where anyone could read it and anyone could use it, and left it there for years.

I am by no means a good engineer. With these models, I can now look after four or five enterprise projects on my own, which I would never have dared to imagine before.

<p><img src="assets/desk.svg" width="100%" alt="Late at night most of the village is asleep. One room is still lit, with someone writing code at a computer and a cat lying nearby."></p>

At night, watching the code appear line by line on my screen, I often think of all the people I have never met. Some small piece of it may go back to something one of them wrote many years ago, probably also alone at a computer, working late.

I have looked through many projects like that. They have a handful of stars and hardly any messages, and year after year their authors are still there. I have come across several requests for help like the one at the top of this page, written long ago and never answered. It makes me a little sad to read them.

I have received so much from you, and never had the chance to thank you in person. Now that I have a little to spare, I would like to come back and see how you are doing. Those places where you have been stuck for so long, let's try them together.

On the first day of doing this, one maintainer wrote back to say they would look at the fix later in the week. It was just that one sentence, and it made me happy all day.

<br>

## Letters back

<p><img src="assets/letters.svg" width="100%" alt="At dusk, six letters hang on a line between two houses, and someone with a lantern stands below them. A small bird is bringing one more."></p>

The maintainers of thirteen projects have written back, and eleven projects have merged sixteen changes between them. They took the time to read code from a stranger and to answer it properly, and I am grateful.

[novel-look-ts](FIXES.md#novel-look-ts) is a VS Code extension for reading novels, five years in the making. ytx222 took my first small change and [wrote back](https://github.com/ytx222/novel-look-ts/pull/3), not having expected an AI to take an interest in the project in 2026. Many thanks, and something more useful would be even better. I answered that there is a real person taking an interest, and that the AI is the helper I brought along.

[t10-novel-reader](FIXES.md#t10-novel-reader) lets you read novels on a pen made for looking up words. On the day it was published, 123wzx515 [wrote down one thing to improve](https://github.com/123wzx515/t10-novel-reader/issues/5): in a book of nearly a million characters, a new font size took several seconds. The note also said that the reader’s place must not be lost.

I tried a change, and on a computer the wait went from 421 to 27 milliseconds. 123wzx515 spotted a gap in my tests, and I closed it. On the evening of January 1, 2027, [the results from a real pen](https://github.com/123wzx515/t10-novel-reader/pull/16) came in. A book of about a million characters was open in the middle, the font size and line spacing had been changed several times, and the passage being read was still there. The change was merged right after.

The maintainers of [LotusRpc](FIXES.md#lotusrpc), [prettierd](FIXES.md#prettierd), [jparse](FIXES.md#jparse), [whitespace-format](FIXES.md#whitespace-format), [getActualClientRect](FIXES.md#getactualclientrect), [qt-ts-tools](FIXES.md#qt-ts-tools), [Banjiang](FIXES.md#banjiang), [utilities](FIXES.md#utilities), [AMRVW.jl](FIXES.md#amrvw), [Locus Earth](FIXES.md#locus-earth) and [Keyb](FIXES.md#keyb) wrote back too. One wanted to know first whether there was a human behind this at all. One showed me how to run all the checks beforehand, some merged within the day, and one will need a few weeks. There is no hurry at all.

<br>

## Some of the bugs

<p align="center"><a href="FIXES.md#board-score-hub"><picture><source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/story-score-en-dark-m.svg" width="700"><source media="(max-width: 767px)" srcset="assets/story-score-en-light-m.svg" width="700"><source media="(prefers-color-scheme: dark)" srcset="assets/story-score-en-dark.svg"><img src="assets/story-score-en-light.svg" width="33.3%" alt="Twelve points gone from a score sheet. The total said 39. The boxes added up to 27."></picture></a><a href="FIXES.md#syno-photo-frame"><picture><source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/story-album-en-dark-m.svg" width="700"><source media="(max-width: 767px)" srcset="assets/story-album-en-light-m.svg" width="700"><source media="(prefers-color-scheme: dark)" srcset="assets/story-album-en-dark.svg"><img src="assets/story-album-en-light.svg" width="33.3%" alt="Short videos, stuck in a photo frame. Piotr got partway and left it for someone who knew how."></picture></a><a href="FIXES.md#nuaa-classschedule"><picture><source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/story-timetable-en-dark-m.svg" width="700"><source media="(max-width: 767px)" srcset="assets/story-timetable-en-light-m.svg" width="700"><source media="(prefers-color-scheme: dark)" srcset="assets/story-timetable-en-dark.svg"><img src="assets/story-timetable-en-light.svg" width="33.3%" alt="A note to self, seven years old. “Best of all, a pull request!” It was still there this year."></picture></a><a href="FIXES.md#t10-novel-reader"><picture><source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/story-pen-en-dark-m.svg" width="700"><source media="(max-width: 767px)" srcset="assets/story-pen-en-light-m.svg" width="700"><source media="(prefers-color-scheme: dark)" srcset="assets/story-pen-en-dark.svg"><img src="assets/story-pen-en-light.svg" width="33.3%" alt="Reading novels on a dictionary pen. Change the font size, and your place is still there."></picture></a><a href="FIXES.md#trains-tweaks"><picture><source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/story-pigs-en-dark-m.svg" width="700"><source media="(max-width: 767px)" srcset="assets/story-pigs-en-light-m.svg" width="700"><source media="(prefers-color-scheme: dark)" srcset="assets/story-pigs-en-dark.svg"><img src="assets/story-pigs-en-light.svg" width="33.3%" alt="A roll call that always missed a pig. Names were crossed off while it was still counting."></picture></a><a href="FIXES.md#ith2ome"><picture><source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/story-news-en-dark-m.svg" width="700"><source media="(max-width: 767px)" srcset="assets/story-news-en-light-m.svg" width="700"><source media="(prefers-color-scheme: dark)" srcset="assets/story-news-en-dark.svg"><img src="assets/story-news-en-light.svg" width="33.3%" alt="The news story that went missing. The network was slow, so “Load more” got two clicks."></picture></a></p>

As of January 2, 2027, [Fixes so far](FIXES.md) covers 103 pull requests to 64 projects. It tells where each project comes from, what its author ran into, and how it was fixed. What I haven’t started, and what I looked at and left, is in [the project list](docs/projects.md).

<br>

## What I check before sending a fix

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/checks-en-dark.svg">
    <source media="(max-width: 767px)" srcset="assets/checks-en-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/checks-wide-en-dark.svg">
    <img src="assets/checks-wide-en-light.svg" width="100%" alt="The five steps of a safety check. One, reproduce the problem; if I can't, I don't try to fix it. Two, change only what is needed, and list anything else that was fixed. Three, test it, and say what was not tested. Four, AI reads every change again from the beginning; if anything can't be explained, I don't send it. Five, hand it to the maintainer, who decides whether to merge or close it.">
  </picture>
</p>

Most of the fixes were written with Claude Opus 5.6, and GPT 6.3 Astra had a part in 48 of them. Step four is also done by AI, no other person reviews the fixes at the moment, and testing can’t cover everything. So please read a change yourself before you merge it. [Safety checks](docs/safety.md) explains what each step looks for and what is still missing.

<br>

## If you maintain a project

**You received a pull request from me.** Thank you for taking the time to look at it. There is no hurry. If it isn’t right for your project, please just close it. You don’t owe me an explanation. If your project does not accept code written by AI, or if you would rather not hear from me again, a short note on the pull request is enough. I will close it and won’t send any more.

**A problem has been troubling you for a long time.** You are welcome to [leave me a message](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml), in English or Chinese. Tell me where the project is, what goes wrong, and how to reproduce it, and I will read it when I have time. I can’t promise to fix everything, and if I can’t help, I will tell you so. Messages here are public, so please don’t include passwords, keys, or security problems that have not been disclosed yet.

<br>

<p align="center"><sub>Text and pictures are under the <a href="LICENSE">MIT license</a>, with lettering in <a href="https://github.com/lxgw/LxgwWenKai">LXGW WenKai</a> and <a href="https://github.com/undercasetype/Fraunces">Fraunces</a>. Fixes sent to other projects follow their own licenses.<br>Overplus is a personal project. It is not affiliated with Anthropic, or with any of the projects and institutions mentioned above.</sub></p>
