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
  <a href="docs/safety.md">Safety checks</a> &nbsp;·&nbsp;
  <a href="https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml">Leave a message</a>
</p>

<br>

There is a chat bot called DonnerstagBot. Donnerstag is German for Thursday. When Thursday comes, it posts a picture to celebrate. If someone brings it up on any other day, it tells them to wait a little longer.

The trouble is that it has to be restarted every day to know what day it is. In August 2023, its author [wrote in the issue list](https://github.com/Diamomond/DonnerstagBot/issues/1) that if anyone knew how to make the bot check for itself, “I would appreciate it!”

The note stayed there for more than three years without a reply. I came across it recently, wrote a change, and [sent it to the author](https://github.com/Diamomond/DonnerstagBot/pull/2). With it, the bot looks up the date in Berlin each time a message arrives, and no longer needs the restart.

Overplus is made of small things like this. When I have some time, I look for an open source project that someone still cares for, choose a bug that can be reproduced reliably, fix it with the help of AI, check it, and send it to the maintainer. Whether to take it is up to them.

In Chinese the project is called 余力 (yúlì), the strength you have left to give.

> **Overplus has not formally started, and I am not looking for volunteers yet.** For now it is only me, working when I can, so things may move slowly. Thank you for your patience.

## To the maintainers

Anthropic, OpenAI and Google don't publish their models. They have safety and confidentiality to think about, and I understand that. Still, I have always felt that these models could not have come this far without open source. So many people put the code they wrote online, where anyone could read it and anyone could use it, and left it there for years.

I am by no means a good engineer. With these models, I can now look after four or five enterprise projects on my own, which I would never have dared to imagine before. At night, watching the code appear line by line on my screen, I often think of all the people I have never met. Some small piece of it may go back to something one of them wrote many years ago, probably also alone at a computer, working late.

I have looked through many projects like that. They have a handful of stars and hardly any messages, and year after year their authors are still there. I have come across several requests for help like the one at the top of this page, written long ago and never answered. It makes me a little sad to read them.

I have received so much from you, and never had the chance to thank you in person. Now that I have a little to spare, I would like to come back and see how you are doing. Those places where you have been stuck for so long, let's try them together.

On the first day of doing this, one maintainer wrote back to say they would look at the fix later in the week. It was just that one sentence, and it made me happy all day.

## Some of the bugs

As of December 30, 2026, I have sent 46 fixes to 24 projects. All of them are still waiting for their maintainers, and none has been merged yet. Here is a little more about six of the projects. The rest are in [Fixes so far](FIXES.md).

### FROG

<img align="right" width="42%" src="assets/frog.svg" alt="A spectrometer standing on the snow">[FROG](https://github.com/ImperialCollegeLondon/FROG) is the software a research group at Imperial College London uses to control a spectrometer. They mostly measure how much heat ice and snow give off in the far infrared, for use in climate research. It was started in October 2022 and has more than 1,700 commits, most of them by Alex Dewar.

In December 2024 they upgraded a dependency, and from then on measurement scripts stopped at the “moving” step. Alex [opened an issue](https://github.com/ImperialCollegeLondon/FROG/issues/739) describing how to reproduce it, along with a workaround. But Alex didn't settle for the workaround, worried that the same problem might be hiding elsewhere, and pinned the old version until there was time to find the real cause. Two years later it is still pinned.

I liked that care, and I happened to have the time, so I kept looking. When the program signs up to be told that a move has finished, the new version hands over a temporary object, which is cleaned up right away, so the message never arrives. I also went through the other places Alex was worried about, and none of them has the same problem. [The change](https://github.com/ImperialCollegeLondon/FROG/pull/998) works with the simulated devices that come with the software. It has not been tried on a real instrument.<br clear="all">

### transport-tracker

<img align="right" width="42%" src="assets/transport.svg" alt="A tram in the evening">[transport-tracker](https://github.com/georgejkaye/transport-tracker) is a website for keeping track of the buses and trains you have taken. George Kaye started it in July 2020. In more than six years, all of its 1,600 or so commits have been George's own, and this year has been the busiest, with over 800.

This month George [opened an issue](https://github.com/georgejkaye/transport-tracker/issues/310): now and then the backend stops responding, apparently because the database connection has closed. George didn't know why it happens, but wanted to fix it anyway.

A problem that only shows up now and then rarely does so while you are watching. I set up a copy of my own and cut the database connection again and again to see what would happen. The program connects only once, when it starts. After losing that connection it keeps holding on to the old one, and only a restart helps. [With the change](https://github.com/georgejkaye/transport-tracker/pull/371), it checks the connection before each use and reconnects if it has to. What closes the connection on George's server I can't tell from here, and the pull request says so.<br clear="all">

### TypedDataHandler

<img align="right" width="42%" src="assets/dates.svg" alt="The same moment: the night of the 23rd on one side, the day of the 24th on the other">[TypedDataHandler](https://github.com/MichaelGoodeaux/TypedDataHandler) is a TypeScript library by Michael Goodeaux for everyday data such as dates, numbers and email addresses. The repository was created on July 24, 2023, and version 1.0.5 came out this October.

Two days after creating it, Michael [ran into something odd](https://github.com/MichaelGoodeaux/TypedDataHandler/issues/9): formatted dates were always off by one day. After about an hour without finding the cause, Michael commented the function out and labelled the issue “help wanted”. More than three years later the label is still there, and so is the commented-out function.

The cause is the time zone. In the code, July 24 means midnight UTC, and in the Americas that is still the evening of the 23rd, so the 23rd is what comes out. On a computer set to UTC the tests pass, which makes it hard to notice. I checked [the change](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36) in five time zones, including Denver and Shanghai, and the results are right. Michael's two original tests are back just as they were. The date they use is the very day the repository was created. It is a small change, and I hope this function can be put back to use after three years.<br clear="all">

### omUlette

<img align="right" width="42%" src="assets/eggs.svg" alt="An egg going for a walk, drawn frame by frame">[omUlette](https://github.com/lifelandman/omUlette) is a Blender add-on that exports models and animations to egg, the file format of the Panda3D game engine. lifelandman started it in April 2023 and has written every commit, including the work to keep up with Blender 5.0.

This August [a user asked](https://github.com/lifelandman/omUlette/issues/6) why an animation that was in the list and ticked for export was missing from the file, when other formats exported it fine.

When you have put a lot of work into a character and it won't move in the game, anyone would be frustrated. Finding out which cases go wrong means trying one Blender setup after another, and this add-on has a single author, so I wanted to take on some of that. Animations that had not been placed on an NLA track were being skipped. [With the change](https://github.com/lifelandman/omUlette/pull/7), they are exported too. I also fixed a few crashes I met along the way. I tested by running Blender from scripts and have not used the add-on through its interface.<br clear="all">

### gofile-uploader

<img align="right" width="42%" src="assets/files.svg" alt="Files with Chinese characters on them, flying up to a cloud">[gofile-uploader](https://github.com/alexmi256/gofile-uploader) is a command line tool for uploading files to Gofile. Alex Mihailescu started it in September 2023.

In September last year, Alex noticed that a file name with a character like 美 in it turned into a string of symbols after uploading. [The issue](https://github.com/alexmi256/gofile-uploader/issues/17) records everything that was tried: uploading from a browser worked, copying the browser's request and sending it again worked, several encodings did not, and in the end Alex was out of ideas. Around March this year the site changed and the whole tool stopped working. Alex said so at the top of the README, and had started looking into it.

Those notes helped me a great deal. Alex had already covered the first part of the way, so I went on to the library that sends the request, and found that it encodes non-English characters by default. [With the change](https://github.com/alexmi256/gofile-uploader/pull/21), Chinese and Japanese names arrive as they are. It also deals with the change to the site, so free accounts can upload again. I tried it on the real site with guest accounts, but not with a paid one.<br clear="all">

### wells4hydrogeology

<img align="right" width="42%" src="assets/wells.svg" alt="A row of wells reaching down to the groundwater">[wells4hydrogeology](https://github.com/RJbalikian/wells4hydrogeology) was designed by the Illinois State Geological Survey and the Illinois State Water Survey. It turns the records kept when wells are drilled into a layered model of what lies underground. Most of the code is by RJ Balikian, who started in January 2023 and was still updating it this month.

In February last year RJ [opened an issue](https://github.com/RJbalikian/wells4hydrogeology/issues/37) of just two sentences: a function no longer seemed as consistent as before, the reason was unclear, and Linux might have something to do with it.

When it is hard to say what exactly is wrong, it is hard for anyone else to pick up, and such things tend to stay open. I wanted to have a first look for RJ, so I went through the function step by step with the sample data that comes with the project. Of 3,782 wells, only 2 different numbers were left afterwards. The numbers have 12 digits, the type they were stored in holds 10 at most, and there was no error message. [With the change](https://github.com/RJbalikian/wells4hydrogeology/pull/54), the numbers stay as they are. I am not sure this is what RJ saw at the time, and the pull request says so.<br clear="all">

## What I check before sending a fix

It is right to be careful with code from a stranger. Every fix now goes through these steps before it reaches you.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/checks-en-dark.svg">
    <img src="assets/checks-en-light.svg" width="600" alt="The five steps of a safety check. One, reproduce the problem; if I can't, I don't try to fix it. Two, change only what is needed, and list anything else that was fixed. Three, test it, and say what was not tested. Four, AI reads every change again from the beginning; if anything can't be explained, I don't send it. Five, hand it to the maintainer, who decides whether to merge or close it.">
  </picture>
</p>

A few things to know. The second check is also done by AI, and no other person reviews the fixes at the moment. The first 35 fixes were checked this way only after they had been sent. Testing can't cover every situation either, so please read a change yourself before you merge it.

[Safety checks](docs/safety.md) explains what each step looks for, what is still missing, and how to tell me if you find a problem.

## If you received a pull request from me

Thank you for taking the time to look at it.

There is no hurry. Look at it whenever it suits you. If it isn't right for your project, please just close it. You don't owe me an explanation.

These fixes were written with Claude Opus 5.6. If your project does not accept code written by AI, or if you would rather not hear from me again, a short note on the pull request is enough. I will close it and won't send any more.

## If your project needs help

If a problem has been troubling you for a long time, you are welcome to [leave me a message](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml). Please tell me where the project is, what goes wrong, and how to reproduce it. English and Chinese are both fine.

I will read it when I have time and see whether I can help. I can't promise to fix everything, and if I can't help, I will tell you so.

Messages here are public, so please don't include passwords, keys, or security problems that have not been disclosed yet.

## License

The text and pictures in this repository are under the [MIT license](LICENSE). The lettering in the pictures uses [LXGW WenKai](https://github.com/lxgw/LxgwWenKai) and [Fraunces](https://github.com/undercasetype/Fraunces). Fixes sent to other projects follow the license of each project.

Overplus is a personal project. It is not affiliated with Anthropic, or with any of the projects and institutions mentioned above.
