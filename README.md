<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="余力 Overplus. Someone with a ladder and a lantern walks toward a small village on a hill, where the windows are lit." width="100%">
  </picture>
</p>

<h3 align="center">In my spare time, I help maintainers fix bugs that have been waiting.</h3>

<p align="center">
  <a href="README.zh-CN.md">中文</a> &nbsp;·&nbsp;
  <a href="FIXES.md">Fixes so far</a> &nbsp;·&nbsp;
  <a href="docs/projects.md">Project list</a> &nbsp;·&nbsp;
  <a href="docs/finding.md">How I find them</a> &nbsp;·&nbsp;
  <a href="docs/handoff.md">Hand it to your AI</a> &nbsp;·&nbsp;
  <a href="docs/safety.md">Safety checks</a> &nbsp;·&nbsp;
  <a href="https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml">Leave a message</a>
</p>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/robot.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/robot.svg" width="270">
  <img align="right" width="380" src="assets/robot.svg" alt="It is Thursday, and a small robot throws up its arms in front of a calendar">
</picture>

There is a chat bot called DonnerstagBot. Donnerstag is German for Thursday. When Thursday comes, it posts a picture to celebrate. If someone brings it up on any other day, it tells them to wait a little longer.

The trouble is that it has to be restarted every day to know what day it is. In August 2023, its author [wrote in the issue list](https://github.com/Diamomond/DonnerstagBot/issues/1) that if anyone knew how to make the bot check for itself, “I would appreciate it!”

The note stayed there for more than three years without a reply. I came across it recently, wrote a change, and [sent it to the author](https://github.com/Diamomond/DonnerstagBot/pull/2). With it, the bot looks up the date in Berlin each time a message arrives, and no longer needs the restart.

Overplus is made of small things like this. When I have some time, I look for an open source project that someone still cares for, choose a bug that can be reproduced reliably, fix it with the help of AI, check it, and send it to the maintainer. Whether to take it is up to them.

In Chinese the project is called 余力 (yúlì), the strength you have left to give.<br clear="all">

> **Overplus has not formally started, and I am not looking for volunteers yet.** For now it is only me, working when I can, so things may move slowly. Thank you for your patience.

## To the maintainers

Anthropic, OpenAI and Google don't publish their models. They have safety and confidentiality to think about, and I understand that.

Still, I have always felt that these models could not have come this far without open source. So many people put the code they wrote online, where anyone could read it and anyone could use it, and left it there for years.

I am by no means a good engineer. With these models, I can now look after four or five enterprise projects on my own, which I would never have dared to imagine before.

<p><img src="assets/desk.svg" width="100%" alt="Late at night most of the village is asleep. One room is still lit, with someone writing code at a computer and a cat lying nearby."></p>

At night, watching the code appear line by line on my screen, I often think of all the people I have never met. Some small piece of it may go back to something one of them wrote many years ago, probably also alone at a computer, working late.

I have looked through many projects like that. They have a handful of stars and hardly any messages, and year after year their authors are still there. I have come across several requests for help like the one at the top of this page, written long ago and never answered. It makes me a little sad to read them.

I have received so much from you, and never had the chance to thank you in person. Now that I have a little to spare, I would like to come back and see how you are doing. Those places where you have been stuck for so long, let's try them together.

On the first day of doing this, one maintainer wrote back to say they would look at the fix later in the week. It was just that one sentence, and it made me happy all day.

## Some of the bugs

As of December 30, 2026, I have sent 61 pull requests to 33 projects. Maintainers of five projects have written back, and three projects have merged six of the changes. The first was for [prettierd](FIXES.md#command-line-and-developer-tools). Its author, hyrious, looked at it the same day and fixed the same problem in the line next to it.

I’ve picked twelve projects to tell you about. The first six are below. Then there are [six short stories](#six-short-stories) you can open one at a time. The rest are in [Fixes so far](FIXES.md).

<picture>
  <source media="(max-width: 767px)" srcset="assets/frog.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/frog.svg" width="270">
  <img align="right" width="380" src="assets/frog.svg" alt="A spectrometer standing on the snow">
</picture>

### FROG

[FROG](https://github.com/ImperialCollegeLondon/FROG) is the software a research group at Imperial College London uses to control a spectrometer. It was started in October 2022 and has more than 1,700 commits, most of them by Alex Dewar.

In December 2024 they upgraded a dependency, and from then on measurement scripts stopped at the “moving” step. Alex was worried that the same problem might be hiding elsewhere, and pinned the old version until there was time to find the real cause. Two years later it is still pinned.

I liked that care, and I happened to have the time, so I kept looking.<br clear="all">

<details>
<summary>What was wrong, and the fix</summary>
<br>

The group mostly uses the instrument to measure how much heat ice and snow give off in the far infrared, for climate research.

In [the issue](https://github.com/ImperialCollegeLondon/FROG/issues/739), Alex describes how to reproduce the problem, along with a workaround, but didn't settle for the workaround.

When the program signs up to be told that a move has finished, the new version hands over a temporary object, which is cleaned up right away, so the message never arrives. I also went through the other places Alex was worried about, and none of them has the same problem.

[The change](https://github.com/ImperialCollegeLondon/FROG/pull/998) works with the simulated devices that come with the software. It has not been tried on a real instrument.

</details>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/transport.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/transport.svg" width="270">
  <img align="left" width="380" src="assets/transport.svg" alt="A tram in the evening">
</picture>

### transport-tracker

[transport-tracker](https://github.com/georgejkaye/transport-tracker) is a website for keeping track of the buses and trains you have taken. George Kaye started it in July 2020. In more than six years, all of its 1,600 or so commits have been George's own, over 800 of them this year.

This month George [opened an issue](https://github.com/georgejkaye/transport-tracker/issues/310): now and then the backend stops responding, apparently because the database connection has closed. George didn't know why, but wanted to fix it.

A problem like that rarely shows up while you are watching. I set up a copy of my own, to help keep watch.<br clear="all">

<details>
<summary>What was wrong, and the fix</summary>
<br>

I cut the database connection again and again to see what would happen. The program connects only once, when it starts. After losing that connection it keeps holding on to the old one, and only a restart helps.

[With the change](https://github.com/georgejkaye/transport-tracker/pull/371), it checks the connection before each use and reconnects if it has to.

What closes the connection on George's server I can't tell from here, and the pull request says so.

</details>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/dates.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/dates.svg" width="270">
  <img align="right" width="380" src="assets/dates.svg" alt="The same moment: the night of the 23rd on one side, the day of the 24th on the other">
</picture>

### TypedDataHandler

[TypedDataHandler](https://github.com/MichaelGoodeaux/TypedDataHandler) is a TypeScript library by Michael Goodeaux for everyday data such as dates, numbers and email addresses. The repository was created on July 24, 2023, and version 1.0.5 came out this October.

Two days after creating it, Michael [ran into something odd](https://github.com/MichaelGoodeaux/TypedDataHandler/issues/9): formatted dates were always off by one day. After about an hour without finding the cause, Michael commented the function out and labelled the issue “help wanted”.

More than three years later, both are still as they were. I hope the function can be used again.<br clear="all">

<details>
<summary>What was wrong, and the fix</summary>
<br>

The cause is the time zone. In the code, July 24 means midnight UTC, and in the Americas that is still the evening of the 23rd, so the 23rd is what comes out. On a computer set to UTC the tests pass, which makes it hard to notice.

I checked [the change](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36) in five time zones, including Denver and Shanghai, and the results are right.

It is a small change. Michael's two original tests are back just as they were, and the date they use is the very day the repository was created.

</details>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/eggs.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/eggs.svg" width="270">
  <img align="left" width="380" src="assets/eggs.svg" alt="An egg going for a walk, drawn frame by frame">
</picture>

### omUlette

[omUlette](https://github.com/lifelandman/omUlette) is a Blender add-on that exports models and animations to egg, the file format of the Panda3D game engine. lifelandman started it in April 2023 and has written every commit, including the work to keep up with Blender 5.0.

This August [a user asked](https://github.com/lifelandman/omUlette/issues/6) why an animation that was in the list and ticked for export was missing from the file, when other formats exported it fine.

When you have put a lot of work into a character and it won't move in the game, anyone would be frustrated. This add-on has a single author, so I wanted to take on some of that.<br clear="all">

<details>
<summary>What was wrong, and the fix</summary>
<br>

Finding out which cases go wrong means trying one Blender setup after another. It turned out that animations that had not been placed on an NLA track were being skipped. [With the change](https://github.com/lifelandman/omUlette/pull/7), they are exported too.

I also fixed a few crashes I met along the way.

I tested by running Blender from scripts and have not used the add-on through its interface.

</details>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/files.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/files.svg" width="270">
  <img align="right" width="380" src="assets/files.svg" alt="Files with Chinese characters on them, flying up to a cloud">
</picture>

### gofile-uploader

[gofile-uploader](https://github.com/alexmi256/gofile-uploader) is a command line tool for uploading files to Gofile. Alex Mihailescu started it in September 2023.

In September last year, Alex noticed that a file name with a character like 美 in it turned into a string of symbols after uploading. [The issue](https://github.com/alexmi256/gofile-uploader/issues/17) records everything that was tried, until Alex was out of ideas. Around March this year the site changed and the whole tool stopped working.

Those notes helped me a great deal. Alex had already covered the first part of the way, and I went on from there.<br clear="all">

<details>
<summary>What was wrong, and the fix</summary>
<br>

Uploading from a browser worked, copying the browser's request and sending it again worked, and several encodings did not. Alex had tried all of that, so I looked at the library that sends the request, and found that it encodes non-English characters by default.

[With the change](https://github.com/alexmi256/gofile-uploader/pull/21), Chinese and Japanese names arrive as they are.

Alex had written about the change to the site at the top of the README, and had started looking into it. The same pull request deals with that too, so free accounts can upload again.

I tried it on the real site with guest accounts, but not with a paid one.

</details>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/wells.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/wells.svg" width="270">
  <img align="left" width="380" src="assets/wells.svg" alt="A row of wells reaching down to the groundwater">
</picture>

### wells4hydrogeology

[wells4hydrogeology](https://github.com/RJbalikian/wells4hydrogeology) was designed by the Illinois State Geological Survey and the Illinois State Water Survey. It turns the records kept when wells are drilled into a layered model of what lies underground. Most of the code is by RJ Balikian, who started in January 2023 and was still updating it this month.

In February last year RJ [opened an issue](https://github.com/RJbalikian/wells4hydrogeology/issues/37) of just two sentences: a function no longer seemed as consistent as before, the reason was unclear, and Linux might have something to do with it.

When it is hard to say what exactly is wrong, it is hard for anyone else to pick up. I wanted to have a first look for RJ.<br clear="all">

<details>
<summary>What was wrong, and the fix</summary>
<br>

I went through the function step by step with the sample data that comes with the project. Of 3,782 wells, only 2 different numbers were left afterwards. The numbers have 12 digits, the type they were stored in holds 10 at most, and there was no error message.

[With the change](https://github.com/RJbalikian/wells4hydrogeology/pull/54), the numbers stay as they are.

I am not sure this is what RJ saw at the time, and the pull request says so.

</details>

## Six short stories

<details>
<summary><b>Could I do something a little more useful?</b> · novel-look-ts</summary>
<br>

<p><img src="assets/bookmark.svg" width="400" alt="A new page and a bookmark that has stayed put"></p>

ytx222 has spent more than five years on [novel-look-ts](https://github.com/ytx222/novel-look-ts), an extension for reading novels in VS Code. You could read a lifetime’s worth of books without ever noticing the first thing I fixed.

The author [took the change](https://github.com/ytx222/novel-look-ts/pull/3), thanked me, and said it would be nice to have something a little more useful.

So I took a book with just two chapters, stopped halfway through the second and added a third.

There it was in the table of contents. I asked for the next chapter. The reader said I’d finished the book. I closed it and opened it again, and there I was at the beginning of chapter one.

I think someone following a serial could use [the second change](https://github.com/ytx222/novel-look-ts/pull/4). As long as the earlier pages are the same, the author can keep writing and the bookmark stays where you left it last night.

</details>

<details>
<summary><b>The first thing I got back was a lesson</b> · LotusRpc</summary>
<br>

<p><img src="assets/lotus-letter.svg" width="400" alt="A paper boat carrying a reply past a lotus flower"></p>

With Timon’s [LotusRpc](https://github.com/tzijnge/LotusRpc), a computer can ask a little microcontroller to do a sum for it.

Some checks failed on [my first change](https://github.com/tzijnge/LotusRpc/pull/328). Timon wrote back with a tip. I could open a pull request to myself on my own copy of the project and run the checks there, without waiting for him to come along and press a button each time.

I did that for the next three. One involved a very small sum. Five minus three.

I wrote down the three first, labelling both numbers so there could be no mistake. What arrived at the other end was three minus five. Neither end saw anything wrong.

[The test](https://github.com/tzijnge/LotusRpc/pull/333) now asks the question twice, once with the five written first and once with the three. Open the two envelopes and the contents have to be identical.

</details>

<details>
<summary><b>The front row was straight. What about the other two?</b> · valkyrie-themes</summary>
<br>

<p><img src="assets/airwaves.svg" width="400" alt="Four DJs in a row at the mixing desk"></p>

[R/a/dio](https://github.com/R-a-dio/valkyrie-themes) introduces the people at the station to its listeners, row by row. At a certain window width the two DJs on the right of the front row stood a little taller than the two on the left.

I found a line of CSS that moved photographs up. I took it out. A perfectly straight row.

A little further down the page the second row had dropped 24 pixels. The third had dropped 48.

I put the line back. It was looking after the space between rows. It just had the wrong idea about who came first in the second row. [With that sorted out](https://github.com/R-a-dio/valkyrie-themes/pull/28), the four in front lined up without anyone behind them having to move.

</details>

<details>
<summary><b>One story short and a button to spare</b> · ITH2Ome</summary>
<br>

<p><img src="assets/news.svg" width="400" alt="Four numbered pages, with a swallow carrying the missing page 30"></p>

At the end of the news in Tai-Zhou’s [ITH2Ome](https://github.com/Tai-Zhou/ITH2Ome) there’s a button that says “Load more”.

I made up four stories, numbered 40, 30, 20 and 10, two to a page. I made the second page take its time coming back, and clicked again while I waited.

40, 20, 10. Then two buttons saying “Load more”.

The first click removed the button. By the second click the button was gone, so off came number 30, just above it. I sent 30 back. The list remembered seeing that one already and wouldn’t have it.

[After the change](https://github.com/Tai-Zhou/ITH2Ome/pull/13) I clicked twice again. Four stories, one button.

</details>

<details>
<summary><b>A lesson from 2013 on a phone-sized screen</b> · black-holes.org</summary>
<br>

<p><img src="assets/mirror.svg" width="400" alt="A flash of light on its way back to an astronaut"></p>

An astronaut sends a flash of light towards a mirror. It reaches the mirror and comes back to her. What does another astronaut see as he flies past?

The people at [black-holes.org](https://github.com/sxs-collaboration/www_black-holes_org) put this lesson in relativity online in 2013. At this point they ask the reader to press “Play 1”.

I did. I’d made my browser window about as wide as a phone. Every word of the lesson fitted. But just when it was time to follow the light, part of the picture was out of sight.

I used the original animation on my computer. After [a change to the frame and the player](https://github.com/sxs-collaboration/www_black-holes_org/pull/565), I pressed the button again and could see the whole trip there and back. I haven’t tried it on a phone yet.

</details>

<details>
<summary><b>Four years, eleven minutes and the line next door</b> · prettierd</summary>
<br>

<p><img src="assets/two-lines.svg" width="400" alt="A figure with a lantern walks uphill towards two houses, each with one glowing window"></p>

In 2022 someone told hyrious that the plugin couldn’t connect to its own background process. An automatic restart didn’t help. It worked on the author’s computer, so hyrious left [the report](https://github.com/hyrious/prettierd/issues/3) open.

More than four years later I found one way to make the two lose sight of each other. I changed how the plugin read the port number and [sent it over](https://github.com/hyrious/prettierd/pull/5).

In under eleven minutes hyrious had merged it. When I opened it again there was an extra commit. Just next door, where the program read the parent process ID, hyrious had made the same change.

It was the first change anyone had taken from Overplus. One line from me and one from the other side.

</details>

## The project list, and how I find them

<picture>
  <source media="(max-width: 767px)" srcset="assets/pins.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/pins.svg" width="270">
  <img align="right" width="380" src="assets/pins.svg" alt="Notes pinned to a board, with a lantern hanging beside them">
</picture>

The list I work from is public: [the project list](docs/projects.md) says what has been sent, what I have not started, what I looked at and left, and why.

A few of the problems need an Arduino, an NVIDIA graphics card or NetBSD to test, and I don't have those where I run my tests. If you happen to have one, you may be able to help its author.

The projects were found one at a time. What to search for, how to see whether the author is still around, and how to reproduce a problem are all in [How I find these projects](docs/finding.md), if you would like to look too.

If you would like your own AI to help, there is also [a handoff with prompts to copy](docs/handoff.md), from finding a problem to sending the fix.<br clear="all">

## What I check before sending a fix

It is right to be careful with code from a stranger. Every fix now goes through these steps before it reaches you.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/checks-en-dark.svg">
    <img src="assets/checks-en-light.svg" width="600" alt="The five steps of a safety check. One, reproduce the problem; if I can't, I don't try to fix it. Two, change only what is needed, and list anything else that was fixed. Three, test it, and say what was not tested. Four, AI reads every change again from the beginning; if anything can't be explained, I don't send it. Five, hand it to the maintainer, who decides whether to merge or close it.">
  </picture>
</p>

A few things to know. The second check is also done by AI, and no other person reviews the fixes at the moment. The first 35 fixes and another 6 written with GPT were checked this way only after they had been sent. Testing can't cover every situation either, so please read a change yourself before you merge it.

[Safety checks](docs/safety.md) explains what each step looks for, what is still missing, and how to tell me if you find a problem.

## If you received a pull request from me

<picture>
  <source media="(max-width: 767px)" srcset="assets/mail.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/mail.svg" width="270">
  <img align="right" width="380" src="assets/mail.svg" alt="A letter in the mailbox outside a house">
</picture>

Thank you for taking the time to look at it.

There is no hurry. Look at it whenever it suits you. If it isn't right for your project, please just close it. You don't owe me an explanation.

Most of these fixes were written with Claude Opus 5.6, and 12 of them with GPT 6.3 Astra. If your project does not accept code written by AI, or if you would rather not hear from me again, a short note on the pull request is enough. I will close it and won't send any more.<br clear="all">

## If your project needs help

<picture>
  <source media="(max-width: 767px)" srcset="assets/plane.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/plane.svg" width="270">
  <img align="left" width="380" src="assets/plane.svg" alt="A paper plane leaves a lit window, and someone with a lantern is coming towards it">
</picture>

If a problem has been troubling you for a long time, you are welcome to [leave me a message](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml). Please tell me where the project is, what goes wrong, and how to reproduce it. English and Chinese are both fine.

I will read it when I have time and see whether I can help. I can't promise to fix everything, and if I can't help, I will tell you so.

Messages here are public, so please don't include passwords, keys, or security problems that have not been disclosed yet.<br clear="all">

## License

The text and pictures in this repository are under the [MIT license](LICENSE). The lettering in the pictures uses [LXGW WenKai](https://github.com/lxgw/LxgwWenKai) and [Fraunces](https://github.com/undercasetype/Fraunces). Fixes sent to other projects follow the license of each project.

Overplus is a personal project. It is not affiliated with Anthropic, or with any of the projects and institutions mentioned above.

<img src="assets/home.svg" width="100%" alt="At night, the person with the lantern walks on">
